<script setup lang="ts">
import { ref, computed } from 'vue'

const actors = [{ n: 'UE', x: 70 }, { n: 'AMF', x: 200 }, { n: 'AUSF', x: 330 }, { n: 'UDM', x: 460 }]
const msgs = [
  { f: 0, t: 1, l: 'Registration + SUCI', d: false, c: 'The UE sends its concealed identifier (SUCI), never the plain SUPI.' },
  { f: 1, t: 2, l: 'Authenticate', d: false, c: 'The AMF asks the AUSF to authenticate the subscriber.' },
  { f: 2, t: 3, l: 'Request credentials', d: false, c: 'The AUSF queries the UDM, which stores the subscriber credentials.' },
  { f: 3, t: 2, l: 'SUPI + auth vector', d: true, c: 'The UDM reveals the SUPI from the SUCI and returns an authentication vector.' },
  { f: 2, t: 1, l: 'Challenge', d: true, c: 'The AUSF passes the challenge back to the AMF.' },
  { f: 1, t: 0, l: '5G-AKA challenge', d: true, c: 'The AMF forwards the 5G-AKA challenge to the UE.' },
  { f: 0, t: 1, l: 'Response', d: true, c: 'The UE answers: both sides are now authenticated (mutual authentication).' },
]
const step = ref(-1)
const y = (i: number) => 70 + i * 28
const xs = (m: { f: number; t: number }) => {
  const a = actors[m.f].x, b = actors[m.t].x
  return b > a ? [a + 5, b - 5] : [a - 5, b + 5]
}
const mid = (m: { f: number; t: number }) => (actors[m.f].x + actors[m.t].x) / 2
const cap = computed(() => (step.value >= 0 ? msgs[step.value].c : ''))
</script>

<template>
  <div class="wrap">
    <div class="frame">
      <svg viewBox="0 0 530 264" class="svg">
        <defs>
          <marker id="sq-v" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto">
            <path d="M0 0L10 5L0 10z" fill="#b36bff" /></marker>
          <marker id="sq-g" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto">
            <path d="M0 0L10 5L0 10z" fill="#ffb547" /></marker>
        </defs>
        <g v-for="a in actors" :key="a.n">
          <line :x1="a.x" y1="38" :x2="a.x" y2="258" class="ll" />
          <rect :x="a.x - 38" y="6" width="76" height="30" rx="9" class="ac" />
          <text :x="a.x" y="25" class="an">{{ a.n }}</text>
        </g>
        <g v-for="(m, i) in msgs" :key="i" class="m" :class="{ on: i <= step, cur: i === step }">
          <line :x1="xs(m)[0]" :y1="y(i)" :x2="xs(m)[1]" :y2="y(i)" class="ar" :class="{ ds: m.d }"
            :marker-end="i === step ? 'url(#sq-g)' : 'url(#sq-v)'" />
          <text :x="mid(m)" :y="y(i) - 7" class="lb">{{ m.l }}</text>
        </g>
      </svg>
    </div>
    <div class="side">
      <div v-if="step < 0" class="ph"><ph-cursor-click-duotone /> Click “Start” to walk through the authentication</div>
      <div v-else class="card">
        <h3>Message {{ step + 1 }} of {{ msgs.length }}</h3>
        <p>{{ cap }}</p>
      </div>
      <div class="ctl">
        <button class="chip on" :disabled="step >= msgs.length - 1" @click="step++">{{ step < 0 ? 'Start ›' : 'Next ›' }}</button>
        <button class="chip" :disabled="step < 0" @click="step = -1">Reset</button>
      </div>
    </div>
  </div>
</template>

<style scoped>
.wrap { display: grid; grid-template-columns: 1.3fr 1fr; gap: 1rem; align-items: start; }
.frame { padding: 0.6rem 0.85rem; }
.svg { width: 100%; max-height: 230px; display: block; }
.ll { stroke: rgba(190, 150, 255, 0.3); stroke-dasharray: 4 4; }
.ac { fill: #2a1646; stroke: #b36bff; stroke-width: 1.5; }
.an { fill: #fff; font-size: 12px; font-weight: 700; text-anchor: middle; }
.m { opacity: 0; transition: opacity 0.2s ease; } .m.on { opacity: 1; }
.ar { stroke: #b36bff; stroke-width: 2; } .ar.ds { stroke-dasharray: 6 4; }
.lb { fill: #cbb8ee; font-size: 10px; text-anchor: middle; }
.m.cur .ar { stroke: #ffb547; stroke-width: 2.6; } .m.cur .lb { fill: #ffb547; font-weight: 700; }
.side { display: flex; flex-direction: column; gap: 0.8rem; }
.card p { font-size: 0.88rem; }
.ctl { display: flex; gap: 0.5rem; }
.chip:disabled { opacity: 0.35; cursor: default; }
</style>