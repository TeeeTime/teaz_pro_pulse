<script setup lang="ts">
import { ref, watch } from 'vue'
import { ACCOUNT_URL, SegmentedControl, TopBar, avatarUrl, useTheme } from '@teeetime/teaz-pro-ui'
import type { SegmentedOption, TopBarMenuItem } from '@teeetime/teaz-pro-ui'
import ContainersView from '@/views/ContainersView.vue'
import PerformanceView from '@/views/PerformanceView.vue'
import { useAuth } from '@/auth'

// Applies the persisted/system theme to <html data-theme> on first render.
useTheme()

const auth = useAuth()

function onMenuSelect(item: TopBarMenuItem) {
  if (item.label === 'Sign out') auth.logout()
  else if (item.label === 'Account') window.location.href = ACCOUNT_URL
}

type View = 'containers' | 'performance'
const VIEWS: SegmentedOption<View>[] = [
  { value: 'containers', label: 'Containers' },
  { value: 'performance', label: 'Performance' },
]

// The view lives in the URL (?view=performance), so a reload or a link keeps it. Each view polls only while shown.
const requested = new URLSearchParams(window.location.search).get('view')
const view = ref<View>(VIEWS.some((v) => v.value === requested) ? (requested as View) : 'containers')

watch(view, () => {
  const url = new URL(window.location.href)
  if (view.value === 'containers') url.searchParams.delete('view')
  else url.searchParams.set('view', view.value)
  window.history.replaceState(null, '', url)
})
</script>

<template>
  <TopBar
    app-name="Pulse"
    home-url="https://portal.teaz.pro"
    :user-name="auth.user.value?.name"
    :avatar-url="avatarUrl(auth.user.value?.id, 64)"
    @select="onMenuSelect"
  />

  <nav class="views" aria-label="View">
    <SegmentedControl v-model="view" label="View" :options="VIEWS" />
  </nav>

  <ContainersView v-if="view === 'containers'" />
  <PerformanceView v-else />
</template>

<style scoped>
.views {
  container-type: inline-size;
  max-width: 1200px;
  margin: 0 auto;
  padding: 24px 24px 0;
}


@container (max-width: 420px) {
  .views {
    padding: 16px 12px 0;
  }
}
</style>
