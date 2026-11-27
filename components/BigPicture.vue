<template>
  <div class="frame">
    <svg viewBox="0 0 960 290" class="svg">
      <defs>
        <marker id="bp-m" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto">
          <path d="M0 0L10 5L0 10z" fill="#ff4d94" /></marker>
        <marker id="bp-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto">
          <path d="M0 0L10 5L0 10z" fill="#ffb547" /></marker>
      </defs>

      <g v-click>
        <rect x="10" y="105" width="120" height="80" rx="14" class="bx" />
        <text x="70" y="140" class="t1">UE</text><text x="70" y="160" class="t2">phones · IoT · CPE</text>
        <line x1="132" y1="145" x2="186" y2="145" class="l a" marker-end="url(#bp-a)" />
        <text x="159" y="136" class="lb">NR radio</text>
        <rect x="190" y="105" width="120" height="80" rx="14" class="bx" />
        <text x="250" y="140" class="t1">NG-RAN</text><text x="250" y="160" class="t2">gNB</text>
      </g>

      <g v-click>
        <rect x="385" y="10" width="350" height="270" rx="18" class="core" />
        <text x="403" y="32" class="ct">5G CORE (5GC)</text>
        <line x1="312" y1="125" x2="414" y2="85" class="l m" marker-end="url(#bp-m)" />
        <text x="345" y="92" class="lb m">N2</text>
        <rect x="415" y="45" width="290" height="80" rx="14" class="bx cp" />
        <text x="560" y="80" class="t1">Control plane</text><text x="560" y="101" class="t2">AMF · SMF · AUSF · UDM · PCF · NRF</text>
      </g>

      <g v-click>
        <line x1="312" y1="165" x2="414" y2="205" class="l a" marker-end="url(#bp-a)" />
        <text x="350" y="206" class="lb">N3</text>
        <line x1="560" y1="127" x2="560" y2="168" class="l m" marker-end="url(#bp-m)" />
        <text x="572" y="152" class="lb m">N4</text>
        <rect x="415" y="170" width="290" height="80" rx="14" class="bx up" />
        <text x="560" y="205" class="t1">User plane</text><text x="560" y="226" class="t2">UPF · routing · forwarding · QoS</text>
      </g>

      <g v-click>
        <path d="M707 210 H770 V145 H806" class="l a" marker-end="url(#bp-a)" />
        <text x="740" y="200" class="lb">N6</text>
        <rect x="810" y="105" width="140" height="80" rx="14" class="bx goal" />
        <text x="880" y="140" class="t1">Data Network</text><text x="880" y="160" class="t2">Internet · cloud</text>
      </g>
    </svg>
  </div>
</template>

<style scoped>
.svg { width: 100%; display: block; }
.bx { fill: rgba(179, 107, 255, 0.12); stroke: #b36bff; stroke-width: 1.5; }
.bx.cp { stroke: #ff4d94; fill: rgba(255, 77, 148, 0.1); }
.bx.up { stroke: #ffb547; fill: rgba(255, 181, 71, 0.1); }
.bx.goal { stroke: #3be0a3; fill: rgba(59, 224, 163, 0.1); }
.core { fill: rgba(255, 255, 255, 0.025); stroke: #b36bff; stroke-width: 1.2; stroke-dasharray: 6 5; }
.ct { fill: #a99bc4; font-size: 11px; letter-spacing: 0.15em; }
.t1 { fill: #fff; font-size: 15px; font-weight: 700; text-anchor: middle; }
.t2 { fill: #a99bc4; font-size: 11px; text-anchor: middle; }
.l { fill: none; stroke-width: 2.2; } .l.a { stroke: #ffb547; } .l.m { stroke: #ff4d94; }
.lb { fill: #ffb547; font-size: 11px; font-weight: 700; text-anchor: middle; } .lb.m { fill: #ff4d94; }
</style>