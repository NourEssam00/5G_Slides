<script setup lang="ts">
const top = [['NRF', 'discovery'], ['UDM', 'subscriber data'], ['AUSF', 'authentication'], ['PCF', 'policy'], ['NEF', 'exposure']]
const bot = [['AMF', 'access · mobility'], ['SMF', 'sessions'], ['NSSF', 'slice selection'], ['CHF', 'charging'], ['NWDAF', 'analytics']]
const x = (i: number) => 60 + i * 168
</script>

<template>
  <div class="frame">
    <svg viewBox="0 0 900 265" class="svg">
      <defs>
        <linearGradient id="sb-g" x1="0" x2="1"><stop offset="0" stop-color="#b36bff" /><stop offset="1" stop-color="#ff4d94" /></linearGradient>
      </defs>
      <g v-click>
        <rect x="30" y="118" width="840" height="30" rx="15" fill="url(#sb-g)" />
        <text x="450" y="138" class="bus">Service-Based Interface (SBI) · HTTP/2 + JSON · OpenAPI</text>
      </g>
      <g v-click>
        <g v-for="(n, i) in top" :key="n[0]">
          <line :x1="x(i) + 60" y1="76" :x2="x(i) + 60" y2="118" class="cn" />
          <circle :cx="x(i) + 60" cy="118" r="4.5" class="dt" />
          <rect :x="x(i)" y="20" width="120" height="56" rx="12" class="bx" />
          <text :x="x(i) + 60" y="44" class="t1">{{ n[0] }}</text>
          <text :x="x(i) + 60" y="62" class="t2">{{ n[1] }}</text>
        </g>
      </g>
      <g v-click>
        <g v-for="(n, i) in bot" :key="n[0]">
          <line :x1="x(i) + 60" y1="148" :x2="x(i) + 60" y2="190" class="cn" />
          <circle :cx="x(i) + 60" cy="148" r="4.5" class="dt" />
          <rect :x="x(i)" y="190" width="120" height="56" rx="12" class="bx" />
          <text :x="x(i) + 60" y="214" class="t1">{{ n[0] }}</text>
          <text :x="x(i) + 60" y="232" class="t2">{{ n[1] }}</text>
        </g>
      </g>
    </svg>
  </div>
</template>

<style scoped>
.svg { width: 100%; display: block; }
.bx { fill: rgba(179, 107, 255, 0.12); stroke: #b36bff; stroke-width: 1.5; }
.bus { fill: #fff; font-size: 12px; font-weight: 700; text-anchor: middle; }
.t1 { fill: #fff; font-size: 14px; font-weight: 700; text-anchor: middle; }
.t2 { fill: #a99bc4; font-size: 10.5px; text-anchor: middle; }
.cn { stroke: #ffb547; stroke-width: 2; } .dt { fill: #ffb547; }
</style>