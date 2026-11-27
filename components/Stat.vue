<script setup lang="ts">
import { ref, computed, watch } from 'vue'
import { useIsSlideActive, useNav } from '@slidev/client'

const props = defineProps<{ to: number; label: string; at: number; suffix?: string; decimals?: number }>()
const val = ref(0)
const active = useIsSlideActive()
const { clicks } = useNav()
const show = computed(() => active.value && clicks.value >= props.at)
let raf = 0

watch(show, (s) => {
  cancelAnimationFrame(raf)
  if (!s) { val.value = 0; return }
  const t0 = performance.now()
  const step = (t: number) => {
    const p = Math.min((t - t0) / 1500, 1)
    val.value = props.to * (1 - Math.pow(1 - p, 3))
    if (p < 1) raf = requestAnimationFrame(step)
  }
  raf = requestAnimationFrame(step)
}, { immediate: true })
</script>

<template>
  <div class="stat card">
    <div class="v">{{ val.toFixed(decimals ?? 0) }}<small>{{ suffix }}</small></div>
    <div class="l">{{ label }}</div>
  </div>
</template>

<style scoped>
.stat { text-align: center; padding: 1rem 0.6rem; }
.v { font-size: 2.4rem; font-weight: 800; line-height: 1; background: var(--grad);
  -webkit-background-clip: text; background-clip: text; -webkit-text-fill-color: transparent; }
.v small { font-size: 1.1rem; margin-left: 0.15rem; }
.l { margin-top: 0.4rem; font-size: 0.78rem; color: #a99bc4; }
</style>