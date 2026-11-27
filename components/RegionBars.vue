<script setup lang="ts">
import { useIsSlideActive } from '@slidev/client'
const on = useIsSlideActive()
const rows: [string, number][] = [['North America', 79], ['North East Asia', 60], ['Western Europe', 54], ['GCC Countries', 53], ['Global Average', 33]]
</script>

<template>
  <div class="frame">
    <p class="small muted">Share of mobile subscriptions on 5G (late 2025 – mid 2026)</p>
    <div v-for="(r, i) in rows" :key="r[0]" class="r">
      <span class="n">{{ r[0] }}</span>
      <div class="trk"><div class="fil" :class="{ g: i === 4 }" :style="{ width: on ? r[1] + '%' : '0%', transitionDelay: i * 150 + 'ms' }" /></div>
      <b>{{ r[1] }}%</b>
    </div>
  </div>
</template>

<style scoped>
.r { display: flex; align-items: center; gap: 0.6rem; margin: 0.65rem 0; font-size: 0.8rem; }
.n { width: 7.5rem; } b { width: 2.6rem; text-align: right; color: #ff4d94; }
.fil.g { background: linear-gradient(90deg, #ffb547, #ff4d94); }
</style>