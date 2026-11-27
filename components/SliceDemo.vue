<script setup lang="ts">
import { ref } from 'vue'
const sl = [
  { k: 'eMBB', c: '#b36bff', v: '100 Mbit/s', l: 'user-experienced rate (20 Gbit/s peak)', ex: '4K/8K video · AR/VR · FWA', m: [100, 40, 30] },
  { k: 'URLLC', c: '#ffb547', v: '1 ms', l: 'radio latency · 99.999% reliability', ex: 'Factory automation · V2X · smart grid', m: [35, 100, 30] },
  { k: 'mMTC', c: '#3be0a3', v: '1,000,000', l: 'devices per km²', ex: 'Smart cities · metering · logistics IoT', m: [20, 40, 100] },
]
const names = ['Throughput', 'Low latency', 'Device density']
const sel = ref(-1)
</script>

<template>
  <div class="sd">
    <div class="frame">
      <h3>Shared physical infrastructure</h3>
      <p class="small muted">5G NR radio · Transport (SDN) · Cloud-native 5GC</p>
      <div class="slices">
        <button v-for="(s, i) in sl" :key="s.k" :class="{ on: sel === i }" :style="{ '--c': s.c }" @click="sel = i">
          <span>Slice {{ i + 1 }}</span><b>{{ s.k }}</b>
        </button>
      </div>
      <p class="hint">Each slice has an S-NSSAI and is selected by the NSSF.</p>
    </div>
    <Transition name="f" mode="out-in">
      <div v-if="sel < 0" key="p" class="ph"><ph-cursor-click-duotone /> Click a slice to see its targets</div>
      <div v-else :key="sel" class="card det" :style="{ borderColor: sl[sel].c }">
        <div class="big" :style="{ color: sl[sel].c }">{{ sl[sel].v }}</div>
        <div class="lbl">{{ sl[sel].l }}</div>
        <div v-for="(n, i) in names" :key="n" class="m">
          <span>{{ n }}</span>
          <div class="trk" style="height: 10px"><div class="fil" :style="{ width: sl[sel].m[i] + '%', background: sl[sel].c }" /></div>
        </div>
        <p class="ex">{{ sl[sel].ex }}</p>
      </div>
    </Transition>
  </div>
</template>

<style scoped>
.sd { display: grid; grid-template-columns: 1fr 1fr; gap: 1rem; }
.frame h3 { margin: 0; color: #b36bff; font-size: 0.95rem; }
.slices { display: flex; flex-direction: column; gap: 0.5rem; margin: 0.6rem 0; }
button { display: flex; justify-content: space-between; align-items: center; padding: 0.55rem 0.9rem; border-radius: 10px; cursor: pointer;
  color: #f3ecff; background: rgba(255, 255, 255, 0.05); border: 1px solid var(--c); transition: all 0.3s; }
button.on { background: var(--c); color: #1a0b2e; transform: translateX(8px); box-shadow: 0 0 18px color-mix(in srgb, var(--c) 45%, transparent); }
button span { font-size: 0.72rem; opacity: 0.8; }
.big { font-size: 2.4rem; font-weight: 800; line-height: 1; } .lbl { font-size: 0.78rem; color: #a99bc4; margin-bottom: 0.5rem; }
.m { display: flex; align-items: center; gap: 0.6rem; margin: 0.45rem 0; font-size: 0.76rem; } .m span { width: 6.5rem; color: #a99bc4; }
.ex { margin-top: 0.6rem !important; font-weight: 600; }
</style>