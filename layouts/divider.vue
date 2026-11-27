<script setup lang="ts">
defineProps({ num: { type: String, default: '' }, heading: { type: String, default: '' }, sub: { type: String, default: '' } })
</script>

<template>
  <div class="slidev-layout dv">
    <div class="bg-5g" aria-hidden="true">
      <!-- Subtle 5G RF Signal & Beamforming Tower Motif -->
      <svg class="tower" viewBox="0 0 320 320" fill="none">
        <defs>
          <radialGradient id="beam" cx="50%" cy="32%" r="55%">
            <stop offset="0%" stop-color="#ff4d94" stop-opacity="0.22" />
            <stop offset="55%" stop-color="#b36bff" stop-opacity="0.08" />
            <stop offset="100%" stop-color="#0e0a18" stop-opacity="0" />
          </radialGradient>
          <linearGradient id="mast" x1="160" y1="96" x2="160" y2="310" gradientUnits="userSpaceOnUse">
            <stop offset="0%" stop-color="#b36bff" stop-opacity="0.65" />
            <stop offset="100%" stop-color="#b36bff" stop-opacity="0.08" />
          </linearGradient>
        </defs>

        <circle cx="160" cy="102" r="145" fill="url(#beam)" />

        <!-- Radiating 5G RF signal arcs (left & right) -->
        <g stroke-linecap="round" stroke-width="2.2">
          <path class="wave w1" d="M 134 78 A 36 36 0 0 0 134 126" stroke="#ff4d94" />
          <path class="wave w1" d="M 186 78 A 36 36 0 0 1 186 126" stroke="#ff4d94" />

          <path class="wave w2" d="M 116 62 A 60 60 0 0 0 116 142" stroke="#b36bff" />
          <path class="wave w2" d="M 204 62 A 60 60 0 0 1 204 142" stroke="#b36bff" />

          <path class="wave w3" d="M 96 44 A 86 86 0 0 0 96 160" stroke="#ffb547" />
          <path class="wave w3" d="M 224 44 A 86 86 0 0 1 224 160" stroke="#ffb547" />

          <path class="wave w4" d="M 75 26 A 112 112 0 0 0 75 178" stroke="#3be0a3" />
          <path class="wave w4" d="M 245 26 A 112 112 0 0 1 245 178" stroke="#3be0a3" />
        </g>

        <!-- gNB Lattice Mast & Phased-Array Antenna -->
        <path d="M160 104 L132 308 M160 104 L188 308" stroke="url(#mast)" stroke-width="2.2" />
        <path d="M150 175 L170 175 M144 218 L176 218 M138 262 L182 262" stroke="url(#mast)" stroke-width="1.5" />
        <path d="M150 175 L176 218 M170 175 L144 218 M144 218 L182 262 M176 218 L138 262" stroke="url(#mast)" stroke-width="1.2" opacity="0.7" />
        <rect x="148" y="92" width="24" height="14" rx="4" fill="#1a1230" stroke="#b36bff" stroke-width="1.8" />
        <circle class="beacon" cx="160" cy="99" r="5" fill="#ffb547" />
      </svg>

      <!-- Subtle 5G Spectrum Bars along bottom -->
      <div class="spec">
        <span v-for="n in 12" :key="n" :style="{ '--d': `${(n % 5) * 0.25}s`, '--h': `${18 + ((n * 17) % 34)}px` }" />
      </div>
    </div>

    <div class="num">{{ num }}</div>
    <div class="txt">
      <div class="next">Next topic</div>
      <h2>{{ heading }}</h2>
      <p>{{ sub }}</p>
    </div>
  </div>
</template>

<style scoped>
.dv { display: flex; align-items: center; justify-content: center; gap: 2.5rem; overflow: hidden; }
.num { font-size: 9rem; font-weight: 800; line-height: 1; z-index: 1;
  background: linear-gradient(180deg, #ff4d94, #b36bff 70%, transparent);
  -webkit-background-clip: text; background-clip: text; -webkit-text-fill-color: transparent;
  animation: pop 0.9s cubic-bezier(0.2, 0.9, 0.3, 1.2) both; }
.txt { z-index: 1; max-width: 32rem; animation: slide 0.9s 0.2s ease both; }
.next { color: #ffb547; letter-spacing: 0.3em; font-size: 0.7rem; text-transform: uppercase; }
h2 { font-size: 2.1rem; margin: 0.3rem 0; color: #fff !important; line-height: 1.2; }
p { color: #a99bc4; margin: 0; }

.bg-5g { position: absolute; inset: 0; pointer-events: none; overflow: hidden; }
.tower { position: absolute; right: 2.5%; bottom: -18px; width: 310px; height: 310px; opacity: 0.55; }
.wave { opacity: 0.12; animation: pulse 2.8s ease-out infinite; }
.w1 { animation-delay: 0s; }
.w2 { animation-delay: 0.55s; }
.w3 { animation-delay: 1.1s; }
.w4 { animation-delay: 1.65s; }
.beacon { animation: glow 2.8s ease-in-out infinite; }

.spec { position: absolute; left: 2.4rem; bottom: 1.2rem; display: flex; align-items: flex-end; gap: 6px; height: 48px; opacity: 0.26; }
.spec span { width: 4px; height: var(--h); border-radius: 3px;
  background: linear-gradient(180deg, #ff4d94, #b36bff);
  animation: eq 2.2s var(--d) ease-in-out infinite alternate; transform-origin: bottom; }

@keyframes pulse {
  0% { opacity: 0.1; }
  30% { opacity: 0.85; }
  100% { opacity: 0.12; }
}
@keyframes glow {
  0%, 100% { opacity: 0.65; }
  50% { opacity: 1; }
}
@keyframes eq {
  0% { transform: scaleY(0.35); opacity: 0.45; }
  100% { transform: scaleY(1); opacity: 0.95; }
}
@keyframes pop { from { transform: scale(0.5); opacity: 0; } to { transform: scale(1); opacity: 1; } }
@keyframes slide { from { transform: translateX(40px); opacity: 0; } to { transform: none; opacity: 1; } }
</style>