<script setup lang="ts">
import { ref } from 'vue'
const bands = [
  { id: 'Low-band', c: '#3be0a3', range: 'Below 1 GHz', ex: '600 · 700 · 800 MHz', use: 'Rural and wide-area coverage', note: 'FDD, e.g. n28 (700 MHz)', m: [95, 25, 90, 25] },
  { id: 'Mid-band', c: '#b36bff', range: '1 – 7.125 GHz (FR1)', ex: '2.3 · 2.6 · 3.5 · 6 GHz', use: 'Cities and fixed wireless access', note: 'TDD, e.g. n41 / n77 / n78', m: [60, 70, 55, 70] },
  { id: 'High-band (mmWave)', c: '#ffb547', range: '24.25 – 71 GHz (FR2)', ex: '26 · 28 · 39 GHz', use: 'Stadiums, hotspots, factories', note: 'Cell radius ≈ 100–300 m', m: [15, 98, 15, 98] },
]
const names = ['Coverage', 'Speed', 'Penetration', 'Capacity']
const sel = ref(-1)
</script>

<template>
  <div>
    <div class="tabs">
      <button v-for="(b, i) in bands" :key="b.id" :class="{ on: sel === i }" :style="{ '--c': b.c }" @click="sel = i">{{ b.id }}</button>
    </div>
    <Transition name="f" mode="out-in">
      <div v-if="sel < 0" key="p" class="ph"><ph-cursor-click-duotone /> Click a band to compare its coverage and capacity</div>
      <div v-else :key="sel" class="grid">
        <div class="card">
          <div v-for="(n, i) in names" :key="n" class="m">
            <span>{{ n }}</span>
            <div class="trk"><div class="fil" :style="{ width: bands[sel].m[i] + '%', background: bands[sel].c }" /></div>
          </div>
        </div>
        <div class="card info" :style="{ borderColor: bands[sel].c }">
          <p class="k">Frequencies</p><p class="v">{{ bands[sel].range }}</p>
          <p class="k">Typical bands</p><p class="v">{{ bands[sel].ex }}</p>
          <p class="k">Best use</p><p class="v">{{ bands[sel].use }}</p>
          <p class="k">Note</p><p class="v">{{ bands[sel].note }}</p>
        </div>
      </div>
    </Transition>
  </div>
</template>

<style scoped>
.tabs { display: flex; gap: 0.5rem; margin-bottom: 0.9rem; }
button { flex: 1; padding: 0.5rem; border-radius: 12px; cursor: pointer; font-weight: 700; font-size: 0.85rem; color: #f3ecff;
  background: rgba(255, 255, 255, 0.055); border: 1px solid rgba(190, 150, 255, 0.25); transition: all 0.3s; }
button.on { background: var(--c); color: #1a0b2e; box-shadow: 0 0 20px color-mix(in srgb, var(--c) 50%, transparent); }
.grid { display: grid; grid-template-columns: 1fr 1fr; gap: 0.9rem; }
.m { display: flex; align-items: center; gap: 0.6rem; margin: 0.65rem 0; font-size: 0.8rem; } .m span { width: 5.5rem; color: #a99bc4; }
.info .k { font-size: 0.66rem !important; color: #a99bc4; text-transform: uppercase; letter-spacing: 0.1em; margin-top: 0.4rem !important; }
.info .v { font-size: 0.9rem !important; font-weight: 600; }
</style>