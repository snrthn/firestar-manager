<script setup lang="ts">
/**
 * 通用「导入」入口按钮 + 内嵌 ImportDrawer。
 * 各业务页只需一行：<ImportButton import-key="project_opening" label="导入期初项目" />
 * 导入成功后 emit imported，页面可据此刷新列表。
 */
import { computed, onMounted, ref, watch } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { Upload } from '@element-plus/icons-vue'
import ImportDrawer from './ImportDrawer.vue'

const props = withDefaults(defineProps<{
  /** 固定导入类型（对应后端 Handler key + 权限码 import:{key}） */
  importKey: string
  /** 按钮文案 */
  label?: string
  /** 导入类型展示名（抽屉标题/类型标签用；不传则取 label 去掉「导入」前缀） */
  name?: string
  /** 权限码（默认用 import:{key}） */
  perm?: string
}>(), {
  label: '导入',
  name: undefined,
  perm: undefined
})

const emit = defineEmits<{
  (e: 'imported'): void
}>()

const visible = ref(false)
const effectivePerm = props.perm || `import:${props.importKey}`
/** 类型展示名：优先 name，其次 label 去掉「导入」前缀（如「导入期初用户」→「期初用户」） */
const typeName = computed(() => props.name || props.label.replace(/^导入/, ''))

/** 通知「查看详情」跳来：URL 带 ?importDrawer={key} 时自动打开本按钮的抽屉并落历史 Tab。
 *  7 个业务页共用本组件，因此这里统一处理，页面零改动。消费后 replace 掉 query，
 *  避免关抽屉后刷新又弹出来。 */
const route = useRoute()
const router = useRouter()
const fromNotify = ref(false)
onMounted(() => {
  if (route.query.importDrawer !== props.importKey) return
  fromNotify.value = true
  visible.value = true
  const query = { ...route.query }
  delete query.importDrawer
  router.replace({ path: route.path, query })
})
// 关抽屉后复位，避免下次手动点导入按钮还停在历史 Tab
watch(visible, (v) => {
  if (!v) fromNotify.value = false
})
</script>

<template>
  <el-button type="warning" :icon="Upload" v-has-perm="effectivePerm" @click="visible = true">{{ label }}</el-button>
  <ImportDrawer
    v-model:visible="visible"
    :fixed-key="importKey"
    :fixed-name="typeName"
    :initial-tab="fromNotify ? 'history' : 'create'"
    @imported="emit('imported')"
  />
</template>
