<template>
  <t-config-provider :global-config="getComponentsLocale">
    <router-view :key="locale" :class="[mode]" />
  </t-config-provider>
</template>
<script setup lang="ts">
import { computed } from 'vue';

import { useLocale } from '@/locales/useLocale';
import { useSettingStore } from '@/store';

const store = useSettingStore();

const mode = computed(() => {
  return store.displayMode;
});

const { getComponentsLocale, locale } = useLocale();
</script>
<style lang="less" scoped>
#nprogress .bar {
  background: var(--td-brand-color) !important;
}

:deep(.t-table) {
  border: 1px solid var(--td-component-border);
  border-radius: 6px;
  overflow: hidden;

  .t-table__header {
    th {
      background-color: var(--td-gray-color-1);
      font-weight: 600;
      font-size: 14px;
      color: #333;
    }
  }
}

:deep(.t-table--bordered .t-table__content) {
  border: none;
  border-bottom: 1px solid var(--td-component-border);
}
</style>
