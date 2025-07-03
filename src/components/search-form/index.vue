<template>
  <t-card size="small" class="search-box">
    <t-collapse v-model="activeNames" :bordered="false" >
      <t-collapse-panel value="search" header="搜索">
        <t-form
          ref="form"
          :data="formData"
          label-width="80px"
          label-align="top"
          layout="inline"
        >
          <t-form-item label="用户名" name="username" >
            <t-input
              v-model="formData.username"
              placeholder="请输入用户名"
              clearable
            />
          </t-form-item>

          <t-form-item label="状态" name="status">
            <t-select
              v-model="formData.status"
              placeholder="请选择状态"
              clearable
            >
              <t-option label="全部" value="" />
              <t-option label="启用" value="active" />
              <t-option label="禁用" value="inactive" />
            </t-select>
          </t-form-item>

          <t-form-item label="商品名" name="productName">
            <t-input
              v-model="formData.productName"
              placeholder="请输入商品名"
              clearable
            />
          </t-form-item>

          <t-form-item label="&nbsp;">
            <t-space>
              <t-button theme="primary" @click="handleSearch">
                <template #icon>
                  <t-icon name="search" size="14px" />
                </template>
                搜索
              </t-button>
              <t-button theme="default" @click="handleReset">
                <template #icon>
                  <t-icon name="refresh" size="14px" />
                </template>
                重置
              </t-button>
            </t-space>
          </t-form-item>
        </t-form>
      </t-collapse-panel>
    </t-collapse>
  </t-card>
</template>

<script setup lang="ts">
import { ref, reactive } from 'vue'

// 定义组件名称
defineOptions({
  name: 'SearchForm'
})

// 定义 emits
const emit = defineEmits<{
  search: [formData: any]
  reset: []
}>()

// 响应式数据
const activeNames = ref(['search']) // 默认展开搜索面板
const form = ref()

// 表单数据
const formData = reactive({
  username: '',
  status: '',
  productName: ''
})

// 搜索处理
const handleSearch = () => {
  emit('search', { ...formData })
}

// 重置处理
const handleReset = () => {
  form.value?.reset()
  Object.keys(formData).forEach(key => {
    (formData as any)[key] = ''
  })
  emit('reset')
}
</script>

<style lang="less" scoped>
  .search-box {
    margin-bottom: var(--td-comp-margin-l);
  }

  :deep(.t-collapse) {
    border: none;
  }

  :deep(.t-collapse-panel) {
    background: #ffffff;
  }

  :deep(.t-collapse-panel__header) {
    padding-left: 0;
    background: #ffffff;
    border: none;
  }

  :deep(.t-collapse-panel__content) {
    padding-left: 0;
    background: #ffffff;
  }

  :deep(.t-collapse-panel__body) {
    border: none;
  }

  :deep(.t-collapse-panel__wrapper .t-collapse-panel__content) {
    padding-top: 0;
  }
</style>
