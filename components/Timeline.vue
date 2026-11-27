<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'
import { useIsSlideActive } from '@slidev/client'

const rel = [
  { r: 'Rel-15', y: '2017–19', t: 'First 5G phase', d: 'NR, NSA (Dec 2017) and SA (Jun 2018), 5G Core with SBA, massive MIMO, mmWave.' },
  { r: 'Rel-16', y: '2020', t: 'URLLC & industrial IoT', d: 'Time-sensitive networking, V2X, NR-U, integrated access & backhaul, NWDAF, positioning.' },
  { r: 'Rel-17', y: '2022', t: 'Reach & reduced capability', d: 'RedCap devices, NR up to 71 GHz, non-terrestrial (satellite) networks, sidelink & multicast.' },
  { r: 'Rel-18', y: '2024', t: 'Start of 5G-Advanced', d: 'AI/ML in air interface and network, enhanced mobility, XR support, energy savings.' },
  { r: 'Rel-19', y: '2025', t: '5G-Advanced evolution', d: 'Further AI/ML and energy-efficiency enhancements.' },
  { r: 'Rel-20', y: '2026+', t: 'Completing 5G-Advanced', d: 'Completes 5G-Advanced and begins the first 6G studies.' },
]
const sel = ref(-1)
const isActive = useIsSlideActive()

function onKey(e: KeyboardEvent) {
  if (!isActive.value) return
  if (e.key === 'ArrowRight' && sel.value < rel.length - 1) {
    e.preventDefault()
    e.stopImmediatePropagation()
    sel.value++
  } else if (e.key === 'ArrowLeft' && sel.value >= 0) {
    e.preventDefault()
    e.stopImmediatePropagation()
    sel.value--
  }
}

onMounted(() => window.addEventListener('keydown', onKey, { capture: true }))
onUnmounted(() => window.removeEventListener('keydown', onKey, { capture: true }))
</script>

<template>
  <div>
    <div class="frame">
      <div class="track">
        <div class="line"><i :style="{ width: (Math.max(sel, 0) / (rel.length - 1)) * 100 + '%' }" /></div>
        <div v-for="(it, i) in rel" :key="it.r" class="pt" @click="sel = i">
          <div class="dot" :class="{ on: i <= sel, cur: i === sel }" /><b>{{ it.r }}</b><span>{{ it.y }}</span>
        </div>
      </div>
    </div>
    <Transition name="f" mode="out-in">
      <div v-if="sel < 0" key="p" class="ph" style="margin-top:.8rem"><ph-cursor-click-duotone /> Click a release or press → to explore</div>
      <div v-else :key="sel" class="card det" style="margin-top:.8rem"><h3>{{ rel[sel].r }} · {{ rel[sel].t }}</h3><p>{{ rel[sel].d }}</p></div>
    </Transition>
  </div>
</template>

<style scoped>
.track { position: relative; display: flex; justify-content: space-between; padding: 0.2rem 0; }
.line { position: absolute; top: 19px; left: 8%; right: 8%; height: 3px; background: rgba(255, 255, 255, 0.12); border-radius: 3px; }
.line i { display: block; height: 100%; background: linear-gradient(90deg, #b36bff, #ff4d94); transition: width 0.3s ease; }
.pt { position: relative; z-index: 1; display: flex; flex-direction: column; align-items: center; cursor: pointer; width: 16.6%; font-size: 0.8rem; }
.pt span { color: #a99bc4; font-size: 0.68rem; }
.dot { width: 20px; height: 20px; border-radius: 50%; background: #2a1646; border: 2px solid #6d5a8f; margin: 0.3rem 0;
  transition: transform 0.25s ease, background-color 0.25s ease, border-color 0.25s ease; }
.dot.on { border-color: #ff4d94; background: #b36bff; }
.dot.cur { background: #ffb547; border-color: #ffb547; box-shadow: 0 0 14px #ffb547; transform: scale(1.25); }
.det { min-height: 5rem; } .det p { font-size: 0.88rem !important; }
</style>