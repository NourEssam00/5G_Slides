<script setup lang="ts">
import { ref, computed } from 'vue'
const props = defineProps<{ kind: 'nf' | 'org' }>()
const data = {
  nf: [
    ['AMF', 'Access and Mobility Management: registration, connection, NAS signalling.'],
    ['SMF', 'Session Management: PDU sessions, IP allocation, controls the UPF over N4.'],
    ['UPF', 'User Plane Function: packet routing/forwarding and QoS enforcement.'],
    ['PCF', 'Policy Control: QoS, charging and slicing rules.'],
    ['UDM', 'Unified Data Management: subscriber data and credentials.'],
    ['AUSF', 'Authentication Server Function: handles user authentication.'],
    ['NRF', 'Network Repository: registration and discovery of network functions.'],
    ['NSSF', 'Network Slice Selection: picks the right slice for the UE.'],
    ['NEF', 'Network Exposure: securely exposes capabilities to applications.'],
    ['NWDAF', 'Network Data Analytics: AI/ML-driven analytics and telemetry.'],
  ],
  org: [
    ['ITU-R', 'Defines the IMT-2020 framework and requirements; allocates spectrum at WRC.'],
    ['3GPP', 'Main technical body: NR radio, 5G Core and services in numbered Releases.'],
    ['ETSI', 'NFV, multi-access edge computing and zero-touch management; 3GPP partner.'],
    ['IEEE', 'Wi-Fi interworking and Ethernet/TSN for industrial networks.'],
    ['IETF', 'Internet protocols in core/transport: HTTP/2, QUIC, IPv6, segment routing.'],
    ['NGMN', 'Operator alliance defining requirements and use cases for 5G.'],
    ['GSMA', 'Operator association: deployment guidelines, roaming, spectrum advocacy.'],
    ['O-RAN Alliance', 'Open, intelligent RAN interfaces for multi-vendor radio networks.'],
  ],
}
const list = computed(() => data[props.kind])
const sel = ref(-1)
</script>

<template>
  <div>
    <div class="chips">
      <button v-for="(it, i) in list" :key="it[0]" class="chip" :class="{ on: sel === i }" @click="sel = i">{{ it[0] }}</button>
    </div>
    <Transition name="f" mode="out-in">
      <div v-if="sel < 0" key="p" class="ph"><ph-cursor-click-duotone /> Click a chip to see its role</div>
      <div v-else :key="sel" class="card det"><h3>{{ list[sel][0] }}</h3><p>{{ list[sel][1] }}</p></div>
    </Transition>
  </div>
</template>

<style scoped>
.det { min-height: 4.2rem; } .det p { font-size: 0.9rem !important; }
</style>