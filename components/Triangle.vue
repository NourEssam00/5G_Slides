<script setup lang="ts">
import { ref } from 'vue'
const items = [
  { k: 'eMBB', x: 200, y: 40, c: '#b36bff', t: 'Enhanced Mobile Broadband',
    d: 'Human-centric, high-bandwidth: 4K/8K video, AR/VR/XR, cloud gaming, FWA.', kpi: '20 Gbit/s peak · 100 Mbit/s user rate' },
  { k: 'URLLC', x: 340, y: 240, c: '#ffb547', t: 'Ultra-Reliable Low-Latency',
    d: 'Mission-critical: industrial robotics, V2X, smart-grid protection, remote surgery.', kpi: '1 ms latency · 99.999% reliability' },
  { k: 'mMTC', x: 60, y: 240, c: '#3be0a3', t: 'Massive Machine-Type Comm.',
    d: 'Dense, low-cost, low-power IoT: smart meters, city sensors, asset trackers.', kpi: '1,000,000 devices per km²' },
]
const sel = ref(-1)
</script>

<template>
  <div class="tri">
    <div class="frame fr">
      <svg viewBox="0 0 400 290" class="svg">
        <polygon points="200,40 340,240 60,240" class="poly" />
        <text x="200" y="165" text-anchor="middle" class="mid">5G / IMT-2020</text>
        <text x="200" y="183" text-anchor="middle" class="mid2">one unified platform</text>
        <g v-for="(it, i) in items" :key="it.k" class="node" @click="sel = i">
          <circle :cx="it.x" :cy="it.y" :r="sel === i ? 30 : 24" :fill="it.c" :stroke="sel === i ? '#fff' : 'none'" stroke-width="2.5" />
          <text :x="it.x" :y="it.y + 4" text-anchor="middle" class="lbl">{{ it.k }}</text>
        </g>
      </svg>
    </div>
    <Transition name="f" mode="out-in">
      <div v-if="sel < 0" key="p" class="ph det"><ph-cursor-click-duotone /> Click a corner of the triangle to explore</div>
      <div v-else :key="sel" class="card det" :style="{ borderColor: items[sel].c }">
        <h3 :style="{ color: items[sel].c }">{{ items[sel].t }}</h3>
        <p>{{ items[sel].d }}</p>
        <p class="kpi">{{ items[sel].kpi }}</p>
      </div>
    </Transition>
  </div>
</template>

<style scoped>
.tri { display: flex; align-items: center; gap: 1.2rem; } .fr { width: 50%; } .svg { width: 100%; display: block; }
.poly { fill: rgba(179, 107, 255, 0.08); stroke: rgba(255, 77, 148, 0.55); stroke-width: 1.5; stroke-dasharray: 6 5; }
.mid { fill: #fff; font-size: 14px; font-weight: 700; } .mid2 { fill: #a99bc4; font-size: 10px; }
.node { cursor: pointer; } .node circle { transition: all 0.3s; }
.lbl { fill: #1a0b2e; font-size: 11px; font-weight: 800; pointer-events: none; }
.det { flex: 1; } .kpi { color: #ffb547; margin-top: 0.4rem !important; font-weight: 600; }
</style>