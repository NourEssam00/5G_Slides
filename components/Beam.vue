<script setup lang="ts">
import { ref } from 'vue'
const mode = ref<'' | 'legacy' | 'massive'>('')
</script>

<template>
  <div>
    <div class="chips">
      <button class="chip" :class="{ on: mode === 'legacy' }" @click="mode = 'legacy'">4G sector antenna</button>
      <button class="chip" :class="{ on: mode === 'massive' }" @click="mode = 'massive'">5G Massive MIMO</button>
    </div>
    <div class="frame">
      <svg viewBox="0 0 440 230" class="svg">
        <rect x="40" y="90" width="22" height="60" rx="4" class="ant" />
        <Transition name="o"><polygon v-if="mode === 'legacy'" points="70,120 400,10 400,230" class="wide" /></Transition>
        <Transition name="o">
          <g v-if="mode === 'massive'">
            <polygon points="70,120 330,52 330,72" class="beam" />
            <polygon points="70,120 355,112 355,128" class="beam" />
            <polygon points="70,120 330,168 330,188" class="beam" />
          </g>
        </Transition>
        <circle cx="335" cy="62" r="10" :class="['ue', mode]" /><text x="352" y="66" class="t">UE 1</text>
        <circle cx="360" cy="120" r="10" :class="['ue', mode]" /><text x="377" y="124" class="t">UE 2</text>
        <circle cx="335" cy="178" r="10" :class="['ue', mode]" /><text x="352" y="182" class="t">UE 3</text>
      </svg>
    </div>
    <p class="cap">{{ mode === ''
      ? 'Click a button above to compare the two antennas.'
      : mode === 'legacy'
        ? 'Energy spreads across the whole sector: more interference, lower gain.'
        : 'Narrow steerable beams: higher SINR, extended range and MU-MIMO capacity.' }}</p>
  </div>
</template>

<style scoped>
.svg { width: 100%; height: 200px; display: block; } .ant { fill: #6d5a8f; }
.wide { fill: rgba(179, 107, 255, 0.2); stroke: rgba(179, 107, 255, 0.6); }
.beam { fill: rgba(255, 77, 148, 0.65); animation: pulse 1.6s ease-in-out infinite; }
.ue { fill: #5b3f85; transition: fill 0.4s; } .ue.massive { fill: #ffb547; } .ue.legacy { fill: #b36bff; }
.t { fill: #a99bc4; font-size: 10px; } .cap { text-align: center; color: #a99bc4; font-size: 0.8rem; margin-top: 0.5rem; }
.o-enter-active, .o-leave-active { transition: opacity 0.5s; } .o-enter-from, .o-leave-to { opacity: 0; }
@keyframes pulse { 0%, 100% { opacity: 0.55; } 50% { opacity: 1; } }
</style>