<script setup lang="ts">
import { onBeforeUnmount, ref } from 'vue'

defineProps<{
  /** Shown on the button, e.g. "Deploy" or "Deploy teaz_pro_study". */
  label: string
  project: string
  disabled: boolean
}>()

const emit = defineEmits<{ deploy: [] }>()

/* Like stop/restart in ContainerRow: a second click confirms. A deploy rebuilds and recreates the app's containers. */
const CONFIRM_MS = 4000
const confirming = ref(false)
let confirmTimer: ReturnType<typeof setTimeout> | undefined

function click() {
  if (confirming.value) {
    reset()
    emit('deploy')
    return
  }
  confirming.value = true
  clearTimeout(confirmTimer)
  confirmTimer = setTimeout(reset, CONFIRM_MS)
}

function reset() {
  confirming.value = false
  clearTimeout(confirmTimer)
}

onBeforeUnmount(() => clearTimeout(confirmTimer))
</script>

<template>
  <button
    type="button"
    class="btn"
    :class="{ 'btn--primary': confirming }"
    :disabled="disabled"
    :title="`git pull --ff-only && docker compose up -d --build for ${project}`"
    @click="click"
  >
    {{ confirming ? `Confirm ${label.toLowerCase()}` : label }}
  </button>
</template>

