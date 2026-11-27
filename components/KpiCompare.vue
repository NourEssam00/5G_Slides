<script setup lang="ts">
import { ref } from 'vue'
const k = [
  { n: 'Peak data rate', a: '1 Gbit/s', b: '20 Gbit/s', pa: 5, pb: 100, x: '20×' },
  { n: 'User rate', a: '10 Mbit/s', b: '100 Mbit/s', pa: 10, pb: 100, x: '10×' },
  { n: 'Latency', a: '10 ms', b: '1 ms', pa: 100, pb: 10, x: '10× lower' },
  { n: 'Connection density', a: '10⁵ /km²', b: '10⁶ /km²', pa: 10, pb: 100, x: '10×' },
  { n: 'Spectral efficiency', a: '15 bit/s/Hz', b: '30 bit/s/Hz', pa: 50, pb: 100, x: '2×' },
  { n: 'Mobility', a: '350 km/h', b: '500 km/h', pa: 70, pb: 100, x: '1.4×' },
]
const sel = ref(-1)
</script>

<template>
  <div>
    <div class="chips">
      <button v-for="(it, i) in k" :key="it.n" class="chip" :class="{ on: sel === i }" @click="sel = i">{{ it.n }}</button>
    </div>
    <div v-if="sel < 0" class="ph"><ph-cursor-click-duotone /> Click a metric to compare 4G with 5G</div>
    <div v-else class="frame panel">
      <div class="row"><span class="g">4G</span>
        <div class="trk"><div class="fil four" :style="{ width: k[sel].pa + '%' }" /></div><b>{{ k[sel].a }}</b></div>
      <div class="row"><span class="g five">5G</span>
        <div class="trk"><div class="fil" :style="{ width: k[sel].pb + '%' }" /></div><b class="gold">{{ k[sel].b }}</b></div>
      <div class="x">{{ k[sel].x }}</div>
    </div>
    <p class="small muted" style="margin-top:.6rem">IMT-2020 targets (ITU-R M.2410) vs IMT-Advanced (4G). Theoretical minimums under ideal conditions.</p>
  </div>
</template>

<style scoped>
.panel { position: relative; padding: 1.1rem 1.2rem; }
.row { display: flex; align-items: center; gap: 0.8rem; margin: 0.9rem 0; }
.g { width: 2rem; font-weight: 800; color: #a99bc4; } .g.five { color: #ff4d94; }
.trk { height: 22px; border-radius: 11px; } .fil { border-radius: 11px; } .fil.four { background: #6d5a8f; }
b { width: 6.5rem; font-size: 0.85rem; }
.x { position: absolute; right: 1rem; top: 0.5rem; font-size: 1.5rem; font-weight: 800; color: #ffb547; }
</style>