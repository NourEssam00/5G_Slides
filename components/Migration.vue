<script setup lang="ts">
const boxes = [
  { x: 20, t: '4G LTE + EPC', s: 'Option 1' },
  { x: 195, t: 'NSA', s: 'Option 3x · EN-DC' },
  { x: 370, t: 'NSA + 5GC', s: 'Options 4 / 7' },
  { x: 545, t: 'SA', s: 'Option 2 · target' },
  { x: 720, t: 'Refarm LTE', s: 'spectrum to NR' },
]
</script>

<template>
  <div class="frame">
    <svg viewBox="0 0 900 235" class="svg">
      <defs>
        <marker id="mg-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto">
          <path d="M0 0L10 5L0 10z" fill="#ff4d94" />
        </marker>
        <marker id="mg-g" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto">
          <path d="M0 0L10 5L0 10z" fill="#ffb547" />
        </marker>
      </defs>
      <g v-for="(b, i) in boxes" :key="i" v-click>
        <line v-if="i > 0" :x1="b.x - 32" y1="85" :x2="b.x - 3" y2="85" class="ar" marker-end="url(#mg-a)" />
        <rect :x="b.x" y="50" width="140" height="70" rx="14" :class="['bx', { goal: i === 3 }]" />
        <circle :cx="b.x + 70" cy="50" r="11" class="bd" />
        <text :x="b.x + 70" y="54" class="nn">{{ i + 1 }}</text>
        <text :x="b.x + 70" y="82" class="t1">{{ b.t }}</text>
        <text :x="b.x + 70" y="102" class="t2">{{ b.s }}</text>
      </g>
      <g v-click>
        <path d="M265 120 V165 Q265 190 290 190 H590 Q615 190 615 165 V124" class="by" marker-end="url(#mg-g)" />
        <text x="440" y="214" class="t3">Direct jump: skip the intermediate options</text>
      </g>
    </svg>
  </div>
</template>

<style scoped>
.svg { width: 100%; display: block; }
.bx { fill: rgba(179, 107, 255, 0.12); stroke: #b36bff; stroke-width: 1.5; }
.bx.goal { stroke: #ffb547; fill: rgba(255, 181, 71, 0.12); }
.bd { fill: #ff4d94; } .nn { fill: #fff; font-size: 11px; font-weight: 700; text-anchor: middle; }
.t1 { fill: #fff; font-size: 15px; font-weight: 700; text-anchor: middle; }
.t2 { fill: #a99bc4; font-size: 11px; text-anchor: middle; }
.t3 { fill: #ffb547; font-size: 11px; text-anchor: middle; }
.ar { stroke: #ff4d94; stroke-width: 2.2; }
.by { fill: none; stroke: #ffb547; stroke-width: 2; stroke-dasharray: 7 5; animation: dash 1s linear infinite; }
@keyframes dash { to { stroke-dashoffset: -24; } }
</style>