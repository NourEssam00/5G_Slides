---
theme: default
title: 5G Survey and Research Project
info: CSE364 – Mobile and Wireless Networks – Fall 2026
colorSchema: dark
aspectRatio: 16/9
transition: fade
fonts:
  sans: Poppins
  mono: JetBrains Mono
layout: cover5g
---

<div v-motion :initial="{ y: 20, opacity: 0 }" :enter="{ y: 0, opacity: 1, transition: { delay: 200, duration: 700 } }"
  style="font-size:2.3rem;font-weight:800;line-height:1.2">
  Survey and Research Project on
  <span style="background:linear-gradient(90deg,#b36bff,#ff4d94,#ffb547);-webkit-background-clip:text;-webkit-text-fill-color:transparent">5G</span>
</div>

<div class="grid3" style="max-width:720px;margin:1.2rem auto 0"
  v-motion :initial="{ y: 30, opacity: 0 }" :enter="{ y: 0, opacity: 1, transition: { delay: 500, duration: 800 } }">
  <div class="card"><b>Nourhan Hesham</b><br><span class="muted small">23P0442</span></div>
  <div class="card"><b>Nour Essam Eldin</b><br><span class="muted small">23P0392</span></div>
  <div class="card"><b>Ziad Abdallah</b><br><span class="muted small">2201375</span></div>
</div>

<div style="margin-top:1.1rem;font-size:1.25rem;font-weight:700" class="gold"
  v-motion :initial="{ opacity: 0 }" :enter="{ opacity: 1, transition: { delay: 1000, duration: 800 } }">
  Dr. Wagdy Anis Aziz
</div>

---
transition: fade
---

<div class="tag">Roadmap</div>

# Topics We Will Cover

<Agenda />

<p class="small muted" style="margin-top:.8rem">Click any topic to jump straight to it.</p>

---
layout: divider
routeAlias: s-intro
num: '◆'
heading: Introduction
sub: Why 5G, and how we got here
transition: fade-out
---

---

<div class="tag">Introduction</div>

# From 2G to 5G: Evolution

<div class="grid4" style="margin-top:1rem;align-items:end">
  <div v-click class="card" style="height:175px"><span class="ic"><ph-phone-call-duotone /></span><h3>2G</h3><p><b>GSM / GPRS / EDGE</b></p><p>Digital voice and SMS, basic data.</p></div>
  <div v-click class="card" style="height:205px"><span class="ic"><ph-globe-hemisphere-west-duotone /></span><h3>3G</h3><p><b>UMTS / HSPA</b></p><p>WCDMA: voice plus mobile internet and early video calls.</p></div>
  <div v-click class="card" style="height:235px"><span class="ic"><ph-video-camera-duotone /></span><h3>4G</h3><p><b>LTE / LTE-A</b></p><p>All-IP Evolved Packet Core, OFDMA, MIMO, carrier aggregation.</p></div>
  <div v-click class="card" style="height:265px;border-color:#ff4d94"><span class="ic a"><ph-rocket-launch-duotone /></span><h3>5G</h3><p><b>NR + 5GC</b></p><p>Flexible OFDM and a cloud-native core: eMBB, URLLC and mMTC on one platform.</p></div>
</div>

<div v-click class="note">Protocols give every vendor's devices, base stations and servers common rules for routing, mobility, reliability, QoS and security.</div>

---

<div class="tag">Introduction</div>

# Objectives, Scope and Method

<div class="grid2">
  <div class="card">
    <h3><ph-target-duotone /> Objectives</h3>
    <ul>
      <li v-click>Review 5G news and market trends</li>
      <li v-click>Explain IMT-2020 goals, KPIs and use cases</li>
      <li v-click>Compare NSA and SA deployments</li>
      <li v-click>Analyze software enablers, spectrum, architecture, features</li>
    </ul>
  </div>
  <div>
    <div class="card" v-click>
      <h3><ph-books-duotone /> Methodology</h3>
      <span class="pill">ITU-R M.2083 / M.2410 / M.2160</span><span class="pill">3GPP TS 23.501</span>
      <span class="pill">TS 38.300</span><span class="pill">TS 33.501</span>
      <span class="pill">Ericsson</span><span class="pill">GSMA</span><span class="pill">ETSI</span>
    </div>
    <div class="note" v-click>Scope: a literature survey and architectural analysis. No hardware prototyping, field measurements or simulation.</div>
  </div>
</div>

---
layout: divider
routeAlias: s-news
num: '01'
heading: 5G in the News
sub: Deployment milestones and market trends
transition: fade-out
---

---

<div class="tag">1 · 5G in the News</div>

# Recent Milestones (2025 – 2026)

<div class="ev" v-click><ph-map-pin-duotone /><b>4 Jun 2025</b><span>Egypt: nationwide commercial 5G launch by WE, Vodafone, Orange and e&amp;</span></div>
<div class="ev" v-click><ph-cell-tower-duotone /><b>2026</b><span>du (UAE) activates commercial Upper 6 GHz on its 5G-Advanced network, 350 MHz block</span></div>
<div class="ev" v-click><ph-flask-duotone /><b>2–3 Nov 2026</b><span>MediaTek, Ericsson and T-Mobile pre-6G trial: above 5 Gbit/s, 4 ms latency (7 GHz band)</span></div>
<div class="ev" v-click><ph-scroll-duotone /><b>4 Nov 2026</b><span>3GPP opens Release 21, toward the first normative 6G specifications</span></div>
<div class="ev" v-click><ph-graduation-cap-duotone /><b>26 Nov 2026</b><span>Asiacell launches Iraq's first 5G R&amp;D lab and completes the first 5G call (1,660 Mbit/s)</span></div>

---

<div class="tag">1 · 5G in the News</div>

# Global Deployment Status

<div class="grid3" style="margin-top:1rem">
  <Stat v-click :at="1" :to="3.3" :decimals="1" suffix=" B" label="5G subscriptions (mid-2026)" />
  <Stat v-click :at="2" :to="390" suffix="+" label="operators with commercial 5G" />
  <Stat v-click :at="3" :to="90" suffix="+" label="operators running 5G Standalone" />
  <Stat v-click :at="4" :to="50" suffix="%" label="of mobile data traffic carried by 5G" />
  <Stat v-click :at="5" :to="84" label="commercial network-slicing offerings" />
  <Stat v-click :at="6" :to="70" suffix="%" label="of FWA providers offer 5G broadband" />
</div>

<p v-click class="small muted" style="margin-top:.7rem">Forecast: 6.4–6.5 billion 5G subscriptions by 2031 · Source: Ericsson Mobility Report</p>

---

<div class="tag">1 · 5G in the News</div>

# Regional Penetration and Market Trends

<div class="grid2" style="margin-top:.6rem">
  <RegionBars />
  <div>
    <div class="card" v-click style="margin-bottom:.5rem"><h3><ph-house-line-duotone /> Fixed Wireless Access</h3><p>Fiber-like home broadband where fixed lines are missing.</p></div>
    <div class="card" v-click style="margin-bottom:.5rem"><h3><ph-factory-duotone /> Private 5G and slicing</h3><p>Manufacturing, ports and utilities with SLA-backed slices.</p></div>
    <div class="card" v-click style="margin-bottom:.5rem"><h3><ph-recycle-duotone /> Legacy sunsets</h3><p>80+ operators shut down 3G to refarm spectrum.</p></div>
    <div class="card" v-click><h3><ph-device-mobile-duotone /> Devices and NTN</h3><p>RedCap IoT, cheaper CPE, satellite direct-to-cell trials.</p></div>
  </div>
</div>

---

<div class="tag">1 · 5G in the News</div>

# Regional Status: Egypt and MENA

<div class="grid2" style="margin-top:.6rem">
<div>
  <div class="ev" v-click><b style="min-width:5rem">Jan 2024</b><span>NTRA awards Telecom Egypt (WE) a 15-year 5G licence for $150 M</span></div>
  <div class="ev" v-click><b style="min-width:5rem">Oct 2024</b><span>Licences follow for Vodafone, Orange and e&amp; Egypt</span></div>
  <div class="ev" v-click><b style="min-width:5rem">4 Jun 2025</b><span>Nationwide launch on refarmed 2.6 GHz mid-band with upgraded fibre backhaul</span></div>
</div>
<div v-click class="card" style="text-align:center;padding:1.6rem">
  <div style="font-size:3.4rem;font-weight:800" class="gold">≈53%</div>
  <div class="muted">5G subscription penetration in GCC countries</div>
  <hr style="border-color:rgba(190,150,255,.25);margin:.9rem 0">
  <div class="small">North Africa is accelerating rapidly, supporting Egypt's <b class="vio">Vision 2030</b> digital transformation.</div>
</div>
</div>

---
layout: divider
routeAlias: s-obj
num: '02'
heading: 5G Objectives, Requirements and Opportunities
sub: What 5G was designed to achieve
transition: fade-out
---

---

<div class="tag">2 · Objectives</div>

# Three Usage Scenarios (ITU-R M.2083)

<Triangle />

---

<div class="tag">2 · Requirements</div>

# Key Performance Indicators: 4G vs 5G

<KpiCompare />

---

<div class="tag">2 · Opportunities</div>

# New Use Cases

<div class="grid3" style="margin-top:.8rem">
  <div v-click class="card"><span class="ic"><ph-car-duotone /></span><h3>Transport and V2X</h3><p>Platooning, hazard warnings, automated traffic management.</p></div>
  <div v-click class="card"><span class="ic a"><ph-factory-duotone /></span><h3>Smart manufacturing</h3><p>Private 5G, AGVs, closed-loop robot control, machine vision.</p></div>
  <div v-click class="card"><span class="ic m"><ph-heartbeat-duotone /></span><h3>Digital healthcare</h3><p>Connected ambulances, remote imaging, assisted tele-surgery.</p></div>
  <div v-click class="card"><span class="ic"><ph-buildings-duotone /></span><h3>Smart cities and grids</h3><p>Massive IoT sensors and millisecond fault isolation.</p></div>
  <div v-click class="card"><span class="ic a"><ph-house-line-duotone /></span><h3>Broadband inclusion</h3><p>Fibre-equivalent access via FWA without trenching.</p></div>
  <div v-click class="card"><span class="ic m"><ph-shield-check-duotone /></span><h3>Public safety and XR</h3><p>Mission-critical push-to-talk, drones, cloud AR/VR.</p></div>
</div>

---
layout: divider
routeAlias: s-dep
num: '03'
heading: 5G Deployment Options (NSA and SA)
sub: Two paths to the same destination
transition: fade-out
---

---

<div class="tag">3 · Deployment Options</div>

# NSA vs SA

<NsaSa />

---

<div class="tag">3 · Migration Path</div>

# Typical Migration: 4G → 5G SA

<Migration />

<div class="grid3" style="margin-top:.7rem">
  <div v-click class="card"><h3>Option 3x</h3><p>EN-DC: LTE master with NR secondary. The most common commercial launch.</p></div>
  <div v-click class="card"><h3>Options 4 / 5 / 7</h3><p>Intermediate options that already use the 5G Core.</p></div>
  <div v-click class="card"><h3>Option 2</h3><p>Pure 5G: gNB connected directly to the 5GC. The target architecture.</p></div>
</div>

---

<div class="tag">3 · Comparison</div>

# NSA versus SA

<div class="cmp head" v-click><span>Aspect</span><span>NSA (Option 3x)</span><span>SA (Option 2)</span></div>
<div class="cmp" v-click><b>Core network</b><span>EPC (4G)</span><span>5G Core (service-based)</span></div>
<div class="cmp" v-click><b>Control plane</b><span>Through LTE eNB anchor</span><span>Through gNB and AMF</span></div>
<div class="cmp" v-click><b>Latency</b><span>Moderate improvement</span><span>Lowest (URLLC capable)</span></div>
<div class="cmp" v-click><b>Network slicing</b><span>Not native</span><span>Supported</span></div>
<div class="cmp" v-click><b>Cost</b><span>Lower, reuses 4G</span><span>Higher, new core</span></div>
<div class="cmp" v-click><b>Speed to market</b><span>Fast</span><span>Slower</span></div>
<div class="cmp" v-click><b>Typical use</b><span>First-phase mobile broadband</span><span>Slicing, enterprise, IoT</span></div>

<div class="note" v-click>Many networks run NSA and SA together, with the N26 interface enabling 4G ↔ 5G handovers.</div>

---
layout: divider
routeAlias: s-soft
num: '04'
heading: Software 5G Networks
sub: SDN, NFV, cloud-native, edge and AI
transition: fade-out
---

---

<div class="tag">4 · Software 5G Networks</div>

# SDN and NFV

<div class="grid2" style="margin-top:.6rem">
  <div v-click class="card" style="padding:1rem">
    <span class="ic"><ph-compass-duotone /></span><h3>Software-Defined Networking</h3>
    <p>Separates the <b>control plane</b> from the <b>data plane</b> with a centralized software controller.</p>
    <p class="gold" style="margin-top:.5rem">CUPS: SMF ⟷ N4 ⟷ UPF, so UPFs can sit close to users.</p>
  </div>
  <div v-click class="card" style="padding:1rem">
    <span class="ic a"><ph-cube-duotone /></span><h3>Network Function Virtualization</h3>
    <p>Network functions run as <b>VNFs</b> on commodity servers (ETSI NFV).</p>
    <p class="gold" style="margin-top:.5rem">NFVI + VNFs + MANO: lower cost, faster deployment, elastic scaling.</p>
  </div>
</div>

<div v-click class="card" style="margin-top:.9rem;text-align:center">
  <span class="pill">VNF: AMF</span><span class="pill">VNF: SMF</span><span class="pill">VNF: UPF</span> → <span class="pill">Virtualization layer</span> → <span class="pill">Commodity hardware</span> · <b class="vio">MANO</b> orchestrates it all
</div>

---

<div class="tag">4 · Software 5G Networks</div>

# Cloud-Native Design: the Service-Based Core

<p class="small muted">Each function exposes services over HTTP/2 + JSON/REST, registers in the NRF, and runs as a containerized microservice on Kubernetes.</p>

<ChipInfo kind="nf" />

<div class="note" v-click>CI/CD, auto-scaling and rolling upgrades with no service interruption.</div>

---

<div class="tag">4 · Software 5G Networks</div>

# Where 5G Functions Run

<Flow from="Lowest latency" to="Most centralized" :steps="[
  { t: 'Devices + RU', s: 'radio unit at the antenna' },
  { t: 'Edge cloud', s: 'DU · UPF · MEC apps' },
  { t: 'Regional cloud', s: 'CU · some core NFs' },
  { t: 'Central cloud', s: 'converged core: 5G · 4G · Wi-Fi' }
]" />

<div class="grid3" style="margin-top:.8rem">
  <div v-click class="card"><span class="ic"><ph-cpu-duotone /></span><h3>Cloud RAN / O-RAN</h3><p>gNB split into CU, DU, RU. The RIC hosts AI/ML apps.</p></div>
  <div v-click class="card"><span class="ic a"><ph-lightning-duotone /></span><h3>Edge and MEC</h3><p>Compute near users: lower latency and backhaul load.</p></div>
  <div v-click class="card"><span class="ic m"><ph-brain-duotone /></span><h3>Automation and AI</h3><p>NWDAF and RIC enable closed-loop, zero-touch operation.</p></div>
</div>

---
layout: divider
routeAlias: s-std
num: '05'
heading: 5G Standardization
sub: Who defines 5G, and how
transition: fade-out
---

---

<div class="tag">5 · Standardization</div>

# From Vision to Standard

<Flow :steps="[
  { t: 'ITU-R M.2083', s: 'IMT-2020 vision' },
  { t: 'ITU-R M.2410', s: 'minimum requirements' },
  { t: '3GPP Releases', s: 'NR and 5GC specs' },
  { t: 'Submission', s: 'candidate sent to ITU-R' },
  { t: 'Evaluation', s: 'checked vs requirements' },
  { t: 'IMT-2020', s: '5G recognised' }
]" />

<div class="note" v-click>Operators and governments pressed for early launch, so 3GPP specified NSA first and SA later.</div>

---

<div class="tag">5 · Standardization</div>

# Standardization Organizations

<ChipInfo kind="org" />

<div class="note" v-click>ITU-R sets the IMT-2020 requirements; 3GPP writes the technical specifications that meet them.</div>

---

<div class="tag">5 · Standardization</div>

# 3GPP Releases for 5G

<Timeline />

<p v-click class="small muted" style="margin-top:.6rem">IMT-2020 minimums: 20 Gbit/s peak · 1 ms URLLC latency · 10⁶ devices/km² · 500 km/h mobility</p>

---
layout: divider
routeAlias: s-spec
num: '06'
heading: 5G Spectrum
sub: Low, mid and high bands
transition: fade-out
---

---

<div class="tag">6 · 5G Spectrum</div>

# Low, Mid and High Bands

<BandExplorer />

---

<div class="tag">6 · 5G Spectrum</div>

# Frequency Ranges and Propagation

<div class="grid2">
<div>
  <div v-click>
    <div class="cmp head"><span>3GPP range</span><span>Frequencies</span><span>Class</span></div>
    <div class="cmp"><b>FR1</b><span>410 MHz – 7.125 GHz</span><span>Low + mid</span></div>
    <div class="cmp"><b>FR2-1</b><span>24.25 – 52.6 GHz</span><span>mmWave</span></div>
    <div class="cmp"><b>FR2-2</b><span>52.6 – 71 GHz</span><span>Ext. mmWave</span></div>
  </div>
  <div v-click class="card" style="margin-top:.7rem"><h3>Scalable numerology</h3><p>Δf = 15 · 2<sup>μ</sup> kHz. Larger spacing means shorter slots and lower latency.</p></div>
</div>
<div>
  <div v-click class="card"><h3>The trade-off</h3>
    <div style="height:14px;border-radius:7px;background:linear-gradient(90deg,#3be0a3,#b36bff,#ffb547);margin:.5rem 0"></div>
    <div style="display:flex;justify-content:space-between;font-size:.7rem" class="muted"><span>Low freq.</span><span>High freq.</span></div>
    <p>Higher frequency: more bandwidth and capacity, but shorter range and weaker penetration.</p>
  </div>
  <div v-click class="card" style="margin-top:.7rem"><h3>mmWave challenges</h3><p>Foliage, body shadowing, rain fade and oxygen absorption shrink cells to about 100–300 m.</p></div>
</div>
</div>

---

<div class="tag">6 · 5G Spectrum</div>

# Spectrum Allocation and Operating Bands

<div class="grid4">
  <div v-click class="card"><h3>FDD</h3><p>Paired channels; typical for low-band coverage.</p></div>
  <div v-click class="card"><h3>TDD</h3><p>Flexible UL/DL ratio, reciprocity for Massive MIMO.</p></div>
  <div v-click class="card"><h3>DSS</h3><p>LTE and NR share one FDD carrier during migration.</p></div>
  <div v-click class="card"><h3>SUL</h3><p>A sub-1 GHz uplink extends 3.5 GHz cell-edge coverage.</p></div>
</div>

<div v-click style="margin-top:.8rem">
  <div class="cmp c4 head"><span>NR band</span><span>Frequencies</span><span>Duplex</span><span>Group</span></div>
  <div class="cmp c4"><b>n28</b><span>703–748 / 758–803 MHz</span><span>FDD</span><span>Low-band</span></div>
  <div class="cmp c4"><b>n41</b><span>2496–2690 MHz</span><span>TDD</span><span>Mid-band (2.6 GHz)</span></div>
  <div class="cmp c4"><b>n78</b><span>3300–3800 MHz</span><span>TDD</span><span>Mid-band (3.5 GHz)</span></div>
  <div class="cmp c4"><b>n258</b><span>24.25–27.5 GHz</span><span>TDD</span><span>High-band (26 GHz)</span></div>
  <div class="cmp c4"><b>n260</b><span>37–40 GHz</span><span>TDD</span><span>High-band (39 GHz)</span></div>
</div>

---
layout: divider
routeAlias: s-arch
num: '07'
heading: 5G Network Architecture
sub: UE, RAN, Core and the service-based design
transition: fade-out
---

---

<div class="tag">7 · 5G Network Architecture</div>

# The Big Picture

<BigPicture />

<div class="note" v-click>Control plane (AMF, SMF) decides; user plane (UPF) carries the data. The SMF programs the UPF over N4.</div>

---

<div class="tag">7 · 5G Network Architecture</div>

# How It Works: Opening a Video

<CallFlow />

---

<div class="tag">7 · 5G Network Architecture</div>

# Service-Based Architecture (SBA)

<SbaBus />

<div class="grid2" style="margin-top:.7rem">
  <div v-click class="card"><span class="ic"><ph-flow-arrow-duotone /></span><h3>RESTful services</h3><p>Functions call each other's APIs, with optional SCP routing.</p></div>
  <div v-click class="card"><span class="ic a"><ph-puzzle-piece-duotone /></span><h3>Why it matters</h3><p class="gold">Flexible · Scalable · Modular · Easy to integrate</p></div>
</div>

---

<div class="tag">7 · 5G Network Architecture</div>

# Control Plane, User Plane, Roaming

<div class="grid2" style="margin-top:.6rem">
  <div v-click class="card" style="border-color:#b36bff"><h3>Control plane</h3><p><b>AMF and SMF</b> carry signalling: registration, sessions, mobility.</p></div>
  <div v-click class="card" style="border-color:#ffb547"><h3 style="color:#ffb547">User plane</h3><p><b>UPF</b> forwards the actual user data (e.g. Internet traffic).</p></div>
  <div v-click class="card"><span class="ic m"><ph-wifi-high-duotone /></span><h3>Converged access</h3><p>N3IWF integrates untrusted Wi-Fi into the 5G Core.</p></div>
  <div v-click class="card"><span class="ic a"><ph-globe-hemisphere-west-duotone /></span><h3>Roaming</h3><p>SEPP secures roaming: Local Breakout or Home-Routed.</p></div>
</div>

<div class="note" v-click>QoS is managed per <b>QoS Flow</b> (QFI / 5QI), not per bearer as in 4G.</div>

---

<div class="tag">7 · 5G Network Architecture</div>

# Network Slicing

<SliceDemo />

---
layout: divider
routeAlias: s-feat
num: '08'
heading: 5G Network Features
sub: Massive MIMO, CA, URLLC, security and automation
transition: fade-out
---

---

<div class="tag">8 · 5G Network Features</div>

# Massive MIMO and Beamforming

<Beam />

<div class="grid2" style="margin-top:.5rem">
  <div class="card" v-click><h3>3D beamforming</h3><p>Phase and amplitude control steers narrow beams to each user.</p></div>
  <div class="card" v-click><h3>MU-MIMO</h3><p>Several UEs share the same time–frequency resources.</p></div>
</div>

---

<div class="tag">8 · 5G Network Features</div>

# Carrier Aggregation and URLLC

<div class="grid2" style="margin-top:.5rem">
<div>
  <h2 style="font-size:1rem;margin:0 0 .4rem">Multi-connectivity</h2>
  <div class="card" v-click style="margin-bottom:.5rem"><h3>Carrier Aggregation</h3><p>Up to 16 carriers, effective bandwidth up to 1 GHz.</p></div>
  <div class="card" v-click style="margin-bottom:.5rem"><h3>MR-DC</h3><p>EN-DC and NR-DC: simultaneous master and secondary nodes.</p></div>
  <div class="card" v-click><h3>IAB and Sidelink</h3><p>Wireless self-backhaul and direct device-to-device / V2X.</p></div>
</div>
<div>
  <h2 style="font-size:1rem;margin:0 0 .4rem">1 ms and 99.999%</h2>
  <div class="card" v-click style="margin-bottom:.5rem"><h3>Mini-slots</h3><p>2, 4 or 7 symbols: urgent packets skip the slot boundary.</p></div>
  <div class="card" v-click style="margin-bottom:.5rem"><h3>Pre-emption and configured grants</h3><p>URLLC interrupts eMBB; grant-free uplink skips handshakes.</p></div>
  <div class="card" v-click><h3>PDCP duplication</h3><p>Critical packets sent over two independent paths.</p></div>
</div>
</div>

---

<div class="tag">8 · 5G Network Features</div>

# Enhanced Security: Hiding the Identity

<SecuritySeq />

<div class="grid2" style="margin-top:.55rem">
  <div v-click class="card"><span class="ic"><ph-lock-key-duotone /></span><h3>SUPI to SUCI</h3><p>The permanent ID is encrypted before transmission, stopping IMSI-catcher tracking.</p></div>
  <div v-click class="card"><span class="ic a"><ph-shield-check-duotone /></span><h3>Protected core</h3><p>Mutual authentication, user-plane integrity, TLS/OAuth on the SBI.</p></div>
</div>

---

<div class="tag">8 · 5G Network Features</div>

# Edge, Automation and Power Saving

<div class="grid3" style="margin-top:.5rem">
  <div v-click class="card"><span class="ic"><ph-map-pin-duotone /></span><h3>Multi-access Edge Computing</h3><p>Local UPF plus app servers keep AR/VR and V2X traffic near the user.</p></div>
  <div v-click class="card"><span class="ic a"><ph-brain-duotone /></span><h3>AI-based automation</h3><p>NWDAF forecasts load and anomalies; the RIC optimizes beams, energy and traffic.</p></div>
  <div v-click class="card"><span class="ic m"><ph-battery-charging-duotone /></span><h3>UE power saving</h3><p>Bandwidth Parts, RRC_INACTIVE, eDRX and Release 17 RedCap.</p></div>
</div>

---
layout: divider
routeAlias: s-concl
num: '09'
heading: Conclusion
sub: Key takeaways
transition: fade-out
---

---

<div class="tag">9 · Conclusion</div>

# Key Takeaways

<div class="ev" v-click><ph-rocket-launch-duotone /><b>Momentum</b><span>3.1B+ subscriptions in early 2026, nearly half of mobile traffic; Egypt launched nationwide in June 2025.</span></div>
<div class="ev" v-click><ph-target-duotone /><b>Objectives</b><span>eMBB + URLLC + mMTC on one platform: 20 Gbit/s, 1 ms, 99.999%, 10⁶ devices/km².</span></div>
<div class="ev" v-click><ph-flow-arrow-duotone /><b>Deployment</b><span>NSA enabled fast launches; SA unlocks slicing and cloud-native agility (SDN, NFV, SBA, Cloud RAN, MEC).</span></div>
<div class="ev" v-click><ph-cell-tower-duotone /><b>Technology</b><span>Multi-band spectrum, service-based core, Massive MIMO, slicing, SUCI security, NWDAF/RIC automation.</span></div>

---
layout: cover5g
transition: fade
---

<div v-motion :initial="{ scale: .8, opacity: 0 }" :enter="{ scale: 1, opacity: 1, transition: { duration: 800 } }">
  <div style="font-size:3.4rem;font-weight:800;background:linear-gradient(90deg,#b36bff,#ff4d94,#ffb547);-webkit-background-clip:text;-webkit-text-fill-color:transparent">Thank You</div>
  <div style="font-size:1.4rem;margin-top:.3rem">Questions?</div>
</div>