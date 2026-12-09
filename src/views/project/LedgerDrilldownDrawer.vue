<script setup lang="ts">
/**
 * 业财钩稽「点回单据」下钻抽屉（最小方案，零后端改动）。
 *
 * 场景（挑刺原题）：一份合同分两次发货、只开部分发票、客户先付一笔款、后来又退货——
 * 要能从项目详情的四个钩稽数一键点回构成它的单据清单，再点单据打开原件。
 *
 * 四个口径与数据源（全部复用现成接口，后端无需改动）：
 *  - 剩余待发 = 合同额 - 净发货 → shipmentPage 按 projectNo 拉该合同发货单
 *  - 未开票   = 净发货 - 累计开票 → receivablePage 按 projectId 筛 uninvoicedAmount>0
 *  - 未收款   = 有效应收 - 累计已收 → receivablePage 按 projectId 筛 unreceivedAmount>0
 *  - 已收未核销 = 收款单未核销余额 → differencePool 的 receipts（id 即收款单 id）
 *
 * 红字单（docDirection=RED）在应收侧下钻中排除——红字是退货冲减，不是「还欠着」的余额。
 * 详情弹窗只读复用，避免在核对链路时误触发业务动作。
 */
import { computed, ref, watch } from 'vue'
import ElMessage from 'element-plus/es/components/message/index.mjs'
import { shipmentPage } from '@/api/shipment'
import { receivablePage } from '@/api/receivable'
import { differencePool } from '@/api/writeoff'
import type { ReceivableVO } from '@/types/receivable'
import ShipmentDetailDialog from '@/views/shipment/ShipmentDetailDialog.vue'
import ReceivableDetailDialog from '@/views/receivable/ReceivableDetailDialog.vue'
import ReceiptDetailDialog from '@/views/receipt/ReceiptDetailDialog.vue'
import { formatMoney } from '@/utils/format'

export type LedgerMetric = 'unshipped' | 'uninvoiced' | 'unreceived' | 'unmatchedReceipt'

const props = defineProps<{
  projectId: number
  projectNo: string | null
  metric: LedgerMetric | null
}>()
const visible = defineModel<boolean>('visible', { required: true })

const loading = ref(false)
const rows = ref<Record<string, any>[]>([])

const META: Record<LedgerMetric, { title: string; tip: string; empty: string }> = {
  unshipped: {
    title: '剩余待发 · 发货单',
    tip: '口径：合同金额 − 净发货。下列为该合同的发货单，点行可核对批次与金额。',
    empty: '该合同暂无发货单',
  },
  uninvoiced: {
    title: '未开票 · 应收单',
    tip: '口径：净发货 − 累计开票净额。下列应收单仍有未开票余额，点行看原件。',
    empty: '没有未开票的应收单',
  },
  unreceived: {
    title: '未收款 · 应收单',
    tip: '口径：有效应收 − 累计已收。下列应收单仍有未收余额，点行看核销明细。',
    empty: '没有未收款的应收单',
  },
  unmatchedReceipt: {
    title: '已收未核销 · 收款单',
    tip: '钱已到账但尚未匹配到应收单的收款，点行看这笔收款及核销分配。',
    empty: '没有未核销的收款单',
  },
}

const meta = computed(() => (props.metric ? META[props.metric] : null))

interface Row {
  id: number
  no: string
  date: string
  amount: number
  balance: number
  status: string
}
const isReceivable = (r: ReceivableVO) => r.docDirection !== 'RED'
const date10 = (v: string | null | undefined) => (v ? String(v).slice(0, 10) : '—')

const load = async () => {
  if (!visible.value || !props.metric) return
  loading.value = true
  rows.value = []
  try {
    if (props.metric === 'unshipped') {
      // 发货单接口只支持 projectNo 模糊匹配；单号唯一，命中即本项目
      if (!props.projectNo) return
      const page = await shipmentPage(1, 200, { projectNo: props.projectNo })
      rows.value = page.records.map((s) => ({
        id: s.id,
        no: s.batchNo || `#${s.id}`,
        date: date10(s.shipmentDate || s.createdAt),
        amount: Number(s.shipmentAmount) || 0,
        balance: Number(s.shipmentAmount) || 0,
        status: s.shipmentStatusName || s.approvalStatusName || '—',
      }))
    } else if (props.metric === 'uninvoiced' || props.metric === 'unreceived') {
      const page = await receivablePage(1, 200, { projectId: props.projectId })
      const field = props.metric === 'uninvoiced' ? 'uninvoicedAmount' : 'unreceivedAmount'
      rows.value = page.records
        .filter(isReceivable)
        .filter((r) => Number((r as any)[field]) > 0)
        .map((r) => ({
          id: r.id,
          no: r.receivableNo || `#${r.id}`,
          date: date10(r.receivableDate),
          amount: Number(r.receivableAmount) || 0,
          balance: Number((r as any)[field]) || 0,
          status: r.statusName || '—',
        }))
    } else if (props.metric === 'unmatchedReceipt') {
      const pools = await differencePool(props.projectId)
      const pool = pools.find((p) => p.projectId === props.projectId) || pools[0]
      rows.value = (pool?.receipts || []).map((r) => ({
        id: r.id,
        no: r.no || `#${r.id}`,
        date: date10(r.docDate),
        amount: Number(r.amount) || 0,
        balance: Number(r.unmatchedAmount) || 0,
        status: '未核销',
      }))
    }
  } catch (e: any) {
    ElMessage.error(e?.message || '加载单据清单失败')
  } finally {
    loading.value = false
  }
}

watch([visible, () => props.metric, () => props.projectId], () => {
  if (visible.value) load()
})

/* ---------- 点行打开单据原件（只读详情弹窗，各自独立挂载） ---------- */
const detailVisible = ref(false)
const detailType = ref<LedgerMetric | null>(null)
const detailId = ref<number | null>(null)
const openRow = (row: Row) => {
  detailType.value = props.metric
  detailId.value = row.id
  detailVisible.value = true
}

const balanceLabel = computed(() => {
  switch (props.metric) {
    case 'unshipped': return '发货金额'
    case 'uninvoiced': return '未开票余额'
    case 'unreceived': return '未收余额'
    case 'unmatchedReceipt': return '未核销余额'
    default: return '余额'
  }
})
const sumBalance = computed(() => rows.value.reduce((s, r) => s + (Number(r.balance) || 0), 0))
</script>

<template>
  <el-drawer
    v-model="visible"
    :title="meta?.title || '单据清单'"
    size="860px"
    direction="rtl"
    destroy-on-close
  >
    <div v-loading="loading" class="drill-body">
      <el-alert v-if="meta" :title="meta.tip" type="info" :closable="false" show-icon class="drill-tip" />
      <div class="drill-sum">
        <span>共 <b>{{ rows.length }}</b> 张单据</span>
        <span>{{ balanceLabel }}合计：<b class="sum-amount">{{ formatMoney(sumBalance) }}</b></span>
      </div>
      <el-table :data="rows" border stripe size="small" @row-click="openRow" class="drill-table">
        <el-table-column label="单据编号" prop="no" min-width="180" show-overflow-tooltip />
        <el-table-column label="单据日期" prop="date" width="120" align="center" />
        <el-table-column label="单据金额" min-width="140" align="right">
          <template #default="{ row }">{{ formatMoney(row.amount) }}</template>
        </el-table-column>
        <el-table-column :label="balanceLabel" min-width="140" align="right">
          <template #default="{ row }">
            <strong class="balance-amount">{{ formatMoney(row.balance) }}</strong>
          </template>
        </el-table-column>
        <el-table-column label="状态" prop="status" width="120" align="center" />
        <el-table-column label="操作" width="90" align="center" fixed="right">
          <template #default>
            <el-button link type="primary">查看原件</el-button>
          </template>
        </el-table-column>
        <template #empty><el-empty :description="meta?.empty || '暂无单据'" :image-size="60" /></template>
      </el-table>
      <p class="drill-hint">提示：点击任意一行即可打开该单据详情（只读），核对金额与关联关系。</p>
    </div>
  </el-drawer>

  <ShipmentDetailDialog
    v-if="detailType === 'unshipped'"
    v-model:visible="detailVisible"
    :shipment-id="detailId"
    readonly
  />
  <ReceivableDetailDialog
    v-if="detailType === 'uninvoiced' || detailType === 'unreceived'"
    v-model:visible="detailVisible"
    :receivable-id="detailId"
  />
  <ReceiptDetailDialog
    v-if="detailType === 'unmatchedReceipt'"
    v-model:visible="detailVisible"
    :receipt-id="detailId"
    readonly
  />
</template>

<style scoped>
.drill-body {
  padding-right: 4px;
}
.drill-tip {
  margin-bottom: 12px;
}
.drill-sum {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 10px;
  font-size: 13px;
  color: var(--el-text-color-regular);
}
.drill-sum b {
  color: var(--el-text-color-primary);
}
.sum-amount,
.balance-amount {
  color: var(--el-color-primary);
  font-variant-numeric: tabular-nums;
}
.drill-table {
  cursor: pointer;
}
.drill-hint {
  margin-top: 12px;
  font-size: 12px;
  color: var(--el-text-color-secondary);
}
</style>
