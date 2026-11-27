<script setup lang="ts">
import { ref } from 'vue'
const mode = ref<'' | 'NSA' | 'SA'>('')
const facts = {
  NSA: [['Core', 'EPC (4G)'], ['Control plane', 'Through LTE eNB anchor'], ['Slicing', 'Not native'], ['Cost / speed', 'Lower, fast launch']],
  SA: [['Core', '5G Core (service-based)'], ['Control plane', 'gNB ↔ AMF (N2)'], ['Slicing', 'Supported'], ['Cost / speed', 'Higher, new core']],
}
</script>

<template>
  <div>
    <div class="chips">
      <button class="chip" :class="{ on: mode === 'NSA' }" @click="mode = 'NSA'">NSA · Option 3x</button>
      <button class="chip" :class="{ on: mode === 'SA' }" @click="mode = 'SA'">SA · Option 2</button>
    </div>
    <Transition name="f" mode="out-in">
      <div v-if="!mode" key="p" class="ph"><ph-cursor-click-duotone /> Click NSA or SA to see the architecture</div>
      <div v-else :key="mode" class="body">
        <div class="frame fr">
          <svg v-if="mode === 'NSA'" viewBox="0 0 520 210" class="svg">
            <line x1="90" y1="105" x2="190" y2="50" class="ln" /><text x="110" y="60" class="t">LTE</text>
            <line x1="90" y1="105" x2="190" y2="160" class="ln nr" /><text x="105" y="150" class="t g">NR</text>
            <line x1="300" y1="50" x2="410" y2="100" class="ln" /><line x1="300" y1="160" x2="410" y2="112" class="ln" />
            <line x1="245" y1="72" x2="245" y2="138" class="ln dash" /><text x="252" y="108" class="t">X2</text>
            <rect x="20" y="85" width="70" height="40" rx="10" class="nd" /><text x="55" y="109" class="lb">UE</text>
            <rect x="190" y="30" width="110" height="42" rx="10" class="nd" /><text x="245" y="49" class="lb">LTE eNB</text><text x="245" y="64" class="s">master</text>
            <rect x="190" y="138" width="110" height="42" rx="10" class="nd nrb" /><text x="245" y="157" class="lb">5G gNB</text><text x="245" y="172" class="s">secondary</text>
            <rect x="410" y="80" width="95" height="50" rx="10" class="nd" /><text x="457" y="102" class="lb">EPC</text><text x="457" y="118" class="s">4G core</text>
          </svg>
          <svg v-else viewBox="0 0 520 210" class="svg">
            <line x1="90" y1="105" x2="200" y2="105" class="ln nr" /><text x="130" y="95" class="t g">NR</text>
            <line x1="300" y1="95" x2="400" y2="70" class="ln" /><text x="330" y="68" class="t">N2</text>
            <line x1="300" y1="115" x2="400" y2="140" class="ln nr" /><text x="330" y="142" class="t g">N3</text>
            <rect x="20" y="85" width="70" height="40" rx="10" class="nd" /><text x="55" y="109" class="lb">UE</text>
            <rect x="200" y="82" width="100" height="46" rx="10" class="nd nrb" /><text x="250" y="110" class="lb">5G gNB</text>
            <rect x="385" y="25" width="125" height="160" rx="14" class="core" /><text x="447" y="45" class="s">5G Core</text>
            <rect x="400" y="55" width="95" height="38" rx="9" class="nd" /><text x="447" y="73" class="lb">AMF</text><text x="447" y="87" class="s">control</text>
            <rect x="400" y="122" width="95" height="38" rx="9" class="nd nrb" /><text x="447" y="140" class="lb">UPF</text><text x="447" y="154" class="s">user plane</text>
          </svg>
        </div>
        <div class="card list">
          <div v-for="f in facts[mode]" :key="f[0]" class="li"><span>{{ f[0] }}</span><b>{{ f[1] }}</b></div>
        </div>
      </div>
    </Transition>
  </div>
</template>

<style scoped>
.body { display: flex; gap: 1rem; align-items: center; } .fr { width: 62%; } .svg { width: 100%; display: block; }
.ln { stroke: #b36bff; stroke-width: 2.2; } .ln.nr { stroke: #ffb547; } .ln.dash { stroke-dasharray: 5 4; }
.nd { fill: #2a1646; stroke: #b36bff; stroke-width: 1.5; } .nd.nrb { stroke: #ffb547; }
.core { fill: rgba(255, 77, 148, 0.06); stroke: #ff4d94; stroke-dasharray: 5 4; }
.lb { fill: #fff; font-size: 12px; font-weight: 700; text-anchor: middle; } .s { fill: #a99bc4; font-size: 9px; text-anchor: middle; }
.t { fill: #a99bc4; font-size: 10px; } .t.g { fill: #ffb547; }
.list { flex: 1; }
.li { display: flex; justify-content: space-between; padding: 0.35rem 0; border-bottom: 1px solid rgba(190, 150, 255, 0.2); font-size: 0.8rem; }
.li span { color: #a99bc4; } .li:last-child { border: 0; }
</style>