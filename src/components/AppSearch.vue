<script setup lang="ts">
import { computed } from 'vue'
import { useColorMode } from '@vueuse/core'
import { useDashboard } from '../composables/useDashboard'
import type { CommandPaletteGroup } from '@nuxt/ui'

const props = defineProps<{
  groups: CommandPaletteGroup[]
}>()

const { isSearchOpen } = useDashboard()
const colorMode = useColorMode()

const groups = computed(() => [...props.groups, {
  id: 'theme',
  label: 'Theme',
  items: [
    { label: 'System', value: 'auto', icon: 'i-lucide-monitor' },
    { label: 'Light', value: 'light', icon: 'i-lucide-sun' },
    { label: 'Dark', value: 'dark', icon: 'i-lucide-moon' }
  ].map(item => ({
    ...item,
    active: colorMode.store.value === item.value,
    onSelect: () => {
      colorMode.store.value = item.value as 'auto' | 'light' | 'dark'
    }
  }))
}])
</script>

<template>
  <UModal v-model:open="isSearchOpen" title="Search" :ui="{ content: 'sm:max-w-3xl h-full sm:h-112' }">
    <template #content>
      <UCommandPalette
        :groups="groups"
        close
        @update:model-value="isSearchOpen = false"
        @update:open="isSearchOpen = $event"
      />
    </template>
  </UModal>
</template>
