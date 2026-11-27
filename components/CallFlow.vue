<script setup lang="ts">
import { ref, computed } from 'vue'
const nodes: Record<string, [number, number, string]> = {
  ue: [70, 190, 'UE'], gnb: [220, 190, 'gNB'], upf: [400, 190, 'UPF'],
  dn: [560, 190, 'Data Network'], amf: [220, 60, 'AMF'], smf: [400, 60, 'SMF'],
}
const links: [string, string, string, string][] = [
  ['ue-gnb', 'ue', 'gnb', 'NR'], ['gnb-amf', 'gnb', 'amf', 'N2'], ['gnb-upf', 'gnb', 'upf', 'N3'],
  ['amf-smf', 'amf', 'smf', 'Nsmf'], ['smf-upf', 'smf', 'upf', 'N4'], ['upf-dn', 'upf', 'dn', 'N6'],
]
const steps = [
  { l: ['ue-gnb'], n: ['ue', 'gnb'], t: 'The UE connects to the gNB over the radio interface.' },
  { l: ['gnb-amf', 'gnb-upf'], n: ['gnb', 'amf', 'upf'], t: 'The gNB sends signalling to the AMF (N2) and user data toward the UPF (N3). The UE talks to the AMF over N1.' },
  { l: ['amf-smf'], n: ['amf', 'smf'], t: 'The AMF registers the device and forwards session requests to the SMF (Nsmf).' },
  { l: ['smf-upf'], n: ['smf', 'upf'], t: 'The SMF sets up the PDU session and configures the UPF over N4 (PFCP): forwarding and QoS rules.' },
  { l: ['upf-dn'], n: ['upf', 'dn'], t: 'The UPF forwards user data to the Data Network (Internet) through N6.' },
  { l: ['ue-gnb', 'gnb-upf', 'upf-dn'], n: ['ue', 'gnb', 'upf', 'dn'], t: 'The video returns to the phone along the same user-plane path.' },
]
const s = ref(-1)
const cur = computed(() => (s.value >= 0 ? steps[s.value] : { l: [] as string[], n: [] as string[], t: '' }))
const mid = (a: string, b: string) => [(nodes[a][0] + nodes[b][0]) / 2, (nodes[a][1] + nodes[b][1]) / 2]
</script>

<template>
  <div>
    <div class="frame">
      <svg viewBox="0 0 640 250" class="svg">
        <text x="10" y="20" class="zone">CONTROL PLANE</text>
        <line x1="0" y1="118" x2="640" y2="118" class="sep" />
        <text x="10" y="240" class="zone">USER PLANE</text>
        <g v-for="l in links" :key="l[0]">
          <line :x1="nodes[l[1]][0]" :y1="nodes[l[1]][1]" :x2="nodes[l[2]][0]" :y2="nodes[l[2]][1]" class="ln" :class="{ on: cur.l.includes(l[0]) }" />
          <text :x="mid(l[1], l[2])[0] + 6" :y="mid(l[1], l[2])[1] - 6" class="lab">{{ l[3] }}</text>
        </g>
        <g v-for="(n, id) in nodes" :key="id">
          <rect :x="n[0] - 42" :y="n[1] - 20" width="84" height="40" rx="10" class="nd" :class="{ on: cur.n.includes(String(id)) }" />
          <text :x="n[0]" :y="n[1] + 5" class="nt">{{ n[2] }}</text>
        </g>
      </svg>
    </div>
    <div class="ctl">
      <button class="chip" :disabled="s < 0" @click="s--">‹ Prev</button>
      <div class="dots"><i v-for="(_, i) in steps" :key="i" :class="{ on: i === s }" @click="s = i" /></div>
      <button class="chip on" :disabled="s === steps.length - 1" @click="s++">{{ s < 0 ? 'Start ›' : 'Next ›' }}</button>
    </div>
    <Transition name="f" mode="out-in">
      <div v-if="s < 0" key="p" class="ph"><ph-cursor-click-duotone /> Click “Start” to follow a video request through the network</div>
      <div v-else :key="s" class="card"><h3>Step {{ s + 1 }} of {{ steps.length }}</h3><p>{{ cur.t }}</p></div>
    </Transition>
  </div>
</template>

<style scoped>
.svg { width: 100%; height: 215px; display: block; } .zone { fill: #a99bc4; font-size: 9px; letter-spacing: 0.15em; }
.sep { stroke: rgba(190, 150, 255, 0.3); stroke-dasharray: 5 5; }
.ln { stroke: #5b3f85; stroke-width: 2.5; transition: all 0.3s; }
.ln.on { stroke: #ffb547; stroke-width: 3.5; stroke-dasharray: 8 5; animation: dash 0.8s linear infinite; }
.lab { fill: #a99bc4; font-size: 10px; }
.nd { fill: #2a1646; stroke: #5b3f85; stroke-width: 1.5; transition: all 0.3s; }
.nd.on { stroke: #ff4d94; fill: #4a1f5c; filter: drop-shadow(0 0 8px #ff4d94); }
.nt { fill: #fff; font-size: 12px; font-weight: 700; text-anchor: middle; }
.ctl { display: flex; align-items: center; justify-content: center; gap: 1rem; margin: 0.6rem 0; }
.chip:disabled { opacity: 0.3; cursor: default; }
.dots { display: flex; gap: 6px; } .dots i { width: 9px; height: 9px; border-radius: 50%; background: #5b3f85; cursor: pointer; transition: all 0.3s; }
.dots i.on { background: #ffb547; transform: scale(1.3); }
@keyframes dash { to { stroke-dashoffset: -26; } }
</style>