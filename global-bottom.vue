<script setup lang="ts">
import { computed } from 'vue'
import { useNav } from '@slidev/client'

const { currentPage, total } = useNav()
const ratio = computed(() => (total.value > 0 ? currentPage.value / total.value : 0))
</script>

<template>
  <div v-if="currentPage > 1" class="gb">
    <b class="fg">5G</b>
    <span>CSE364 · Survey on 5G</span>
    <div class="track"><i class="fill" :style="{ transform: `scaleX(${ratio})` }" /></div>
    <span>{{ currentPage }} / {{ total }}</span>
  </div>
</template>

<style scoped>
.gb { position: absolute; left: 0; right: 0; bottom: 0; display: flex; align-items: center; gap: 0.8rem;
  padding: 0.4rem 2.4rem; font-size: 0.62rem; color: #a99bc4; letter-spacing: 0.06em; }
.fg { color: #ffb547; font-size: 0.72rem; }
.track { flex: 1; height: 2px; background: rgba(255, 255, 255, 0.1); border-radius: 2px; overflow: hidden; }
.fill { display: block; width: 100%; height: 100%; border-radius: 2px; transform-origin: left;
  transition: transform 0.3s ease; will-change: transform;
  background: linear-gradient(90deg, transparent, #b36bff 45%, #ff4d94); }
</style>