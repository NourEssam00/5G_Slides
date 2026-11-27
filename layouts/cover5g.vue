<template>
  <div class="slidev-layout cv">
    <div class="bg-5g" aria-hidden="true">
      <svg class="tower" viewBox="0 0 320 320" fill="none">
        <defs>
          <radialGradient id="cv-beam" cx="50%" cy="32%" r="55%">
            <stop offset="0%" stop-color="#ff4d94" stop-opacity="0.18" />
            <stop offset="55%" stop-color="#b36bff" stop-opacity="0.06" />
            <stop offset="100%" stop-color="#0e0a18" stop-opacity="0" />
          </radialGradient>
          <linearGradient id="cv-mast" x1="160" y1="96" x2="160" y2="310" gradientUnits="userSpaceOnUse">
            <stop offset="0%" stop-color="#b36bff" stop-opacity="0.55" />
            <stop offset="100%" stop-color="#b36bff" stop-opacity="0.06" />
          </linearGradient>
        </defs>

        <circle cx="160" cy="102" r="145" fill="url(#cv-beam)" />

        <g stroke-linecap="round" stroke-width="2">
          <path class="wave w1" d="M 134 78 A 36 36 0 0 0 134 126" stroke="#ff4d94" />
          <path class="wave w1" d="M 186 78 A 36 36 0 0 1 186 126" stroke="#ff4d94" />

          <path class="wave w2" d="M 116 62 A 60 60 0 0 0 116 142" stroke="#b36bff" />
          <path class="wave w2" d="M 204 62 A 60 60 0 0 1 204 142" stroke="#b36bff" />

          <path class="wave w3" d="M 96 44 A 86 86 0 0 0 96 160" stroke="#ffb547" />
          <path class="wave w3" d="M 224 44 A 86 86 0 0 1 224 160" stroke="#ffb547" />

          <path class="wave w4" d="M 75 26 A 112 112 0 0 0 75 178" stroke="#3be0a3" />
          <path class="wave w4" d="M 245 26 A 112 112 0 0 1 245 178" stroke="#3be0a3" />
        </g>

        <path d="M160 104 L132 308 M160 104 L188 308" stroke="url(#cv-mast)" stroke-width="2" />
        <path d="M150 175 L170 175 M144 218 L176 218 M138 262 L182 262" stroke="url(#cv-mast)" stroke-width="1.4" />
        <path d="M150 175 L176 218 M170 175 L144 218 M144 218 L182 262 M176 218 L138 262" stroke="url(#cv-mast)" stroke-width="1.1" opacity="0.65" />
        <rect x="148" y="92" width="24" height="14" rx="4" fill="#1a1230" stroke="#b36bff" stroke-width="1.6" />
        <circle class="beacon" cx="160" cy="99" r="4.5" fill="#ffb547" />
      </svg>

      <div class="spec">
        <span v-for="n in 12" :key="n" :style="{ '--d': `${(n % 5) * 0.25}s`, '--h': `${14 + ((n * 17) % 28)}px` }" />
      </div>
    </div>

    <div class="lg"><img src="/logo.png" alt="logo" /></div>
    <div class="body"><slot /></div>
  </div>
</template>

<style scoped>
.cv { display: flex; flex-direction: column; align-items: center; justify-content: center; text-align: center; overflow: hidden; }
.lg { position: relative; z-index: 1; width: 116px; height: 116px; flex: none; border-radius: 50%; overflow: hidden; background: #fff; }
.lg img { width: 100%; height: 100%; object-fit: cover; transform: scale(var(--zoom, 1.15)); }
.body { position: relative; z-index: 1; width: 100%; margin-top: 1.1rem; }

.bg-5g { position: absolute; inset: 0; pointer-events: none; overflow: hidden; }
.tower { position: absolute; right: 1.5%; bottom: -22px; width: 250px; height: 250px; opacity: 0.42; }
.wave { opacity: 0.12; animation: pulse 2.8s ease-out infinite; }
.w1 { animation-delay: 0s; }
.w2 { animation-delay: 0.55s; }
.w3 { animation-delay: 1.1s; }
.w4 { animation-delay: 1.65s; }
.beacon { animation: glow 2.8s ease-in-out infinite; }

.spec { position: absolute; left: 2.2rem; bottom: 1.3rem; display: flex; align-items: flex-end; gap: 6px; height: 42px; opacity: 0.22; }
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
</style>