<script setup lang="ts">
import { computed } from 'vue'
import { useRoute } from 'vue-router'
import { useColorMode } from '@vueuse/core'
import { useDashboard } from '../composables/useDashboard'

const route = useRoute()
const { isSearchOpen, links } = useDashboard()
const colorMode = useColorMode()

const groups = computed(() => [{
  id: 'links',
  label: 'Go to',
  items: links.flat()
}, {
  id: 'code',
  label: 'Code',
  items: [{
    id: 'source',
    label: 'View page source',
    icon: 'simple-icons:github',
    to: `https://github.com/nuxt-ui-templates/dashboard-vue/blob/main/src/pages${route.path === '/' ? '/index' : route.path}.vue`,
    target: '_blank'
  }]
}, {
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
