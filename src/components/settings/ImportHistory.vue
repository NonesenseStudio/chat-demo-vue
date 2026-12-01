<script setup lang="ts">
import styles from './Settings.module.css'
import { computed, ref } from 'vue'
import { useTranslate } from '@/i18n'
import { IconLoadingOutline16, IconUploadOutline14 } from '@/components/base/icons'
import Button from '@/components/base/Button.vue'
import SettingCell from './SettingCell.vue'
import type { HistoryImport } from './useSettingsForms'

const props = defineProps<{
  historyImport: HistoryImport
  disabled: boolean
}>()

const t = useTranslate()
const inputRef = ref<HTMLInputElement | null>(null)
const progress = computed(() => props.historyImport.progress)

/** 导入 = 覆盖：用选中文件替换本地全部会话与附件。 */
const onFileChange = (event: Event) => {
  const input = event.currentTarget as HTMLInputElement
  const file = input.files?.[0]
  input.value = ''
  if (file) {
    props.historyImport.select(file)
  }
}
</script>

<template>
  <SettingCell
    :class-name="progress ? styles.importing : undefined"
    :label="t('historyImport')"
    :description="t('historyImportDescription')"
    :status="historyImport.status"
  >
    <Button
      variant="outlined"
      size="m"
      :class="[styles.cellButton, styles.uploadButton]"
      :aria-busy="historyImport.busy"
      :aria-label="historyImport.busy ? t('historyImport') : undefined"
      :disabled="disabled"
      @click="inputRef?.click()"
    >
      <IconLoadingOutline16 v-if="progress" />
      <template v-else>
        <IconUploadOutline14 />
        {{ t('upload') }}
      </template>
    </Button>
    <input
      ref="inputRef"
      type="file"
      accept=".zip,application/zip,application/x-zip-compressed"
      hidden
      @change="onFileChange"
    />
    <div v-if="progress?.total" :class="styles.importProgress">
      <div
        :class="styles.importTrack"
        role="progressbar"
        :aria-label="t('historyImport')"
        :aria-valuemin="0"
        :aria-valuemax="progress.total"
        :aria-valuenow="progress.processed"
      >
        <span :style="{ width: `${(progress.processed / progress.total) * 100}%` }" />
      </div>
      <span>{{ progress.processed }} / {{ progress.total }}</span>
    </div>
  </SettingCell>
</template>
