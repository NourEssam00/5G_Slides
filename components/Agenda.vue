<script setup lang="ts">
const items = [
  ['◆', 'Introduction', 's-intro'], ['1', '5G in the News', 's-news'],
  ['2', '5G Objectives, Requirements and Opportunities', 's-obj'],
  ['3', '5G Deployment Options (NSA and SA)', 's-dep'], ['4', 'Software 5G Networks', 's-soft'],
  ['5', '5G Standardization', 's-std'], ['6', '5G Spectrum', 's-spec'],
  ['7', '5G Network Architecture', 's-arch'], ['8', '5G Network Features', 's-feat'],
  ['9', 'Conclusion', 's-concl'],
]
</script>

<template>
  <div class="ag">
    <div v-for="it in items" :key="it[2]" v-click>
      <Link :to="it[2]" class="row"><span class="n">{{ it[0] }}</span><span class="t">{{ it[1] }}</span></Link>
    </div>
  </div>
</template>

<style scoped>
.ag { display: grid; grid-template-columns: 1fr 1fr; grid-template-rows: repeat(5, auto); grid-auto-flow: column; gap: 0.7rem 1.2rem; }
.row { display: flex; align-items: center; gap: 0.7rem; padding: 0.6rem 0.8rem; border-radius: 12px; background: rgba(255, 255, 255, 0.055);
  border: 1px solid rgba(190, 150, 255, 0.25); text-decoration: none !important; color: #f3ecff; transition: all 0.25s; }
.row:hover { border-color: #ff4d94; background: rgba(255, 77, 148, 0.1); }
.n { min-width: 1.9rem; height: 1.9rem; display: grid; place-items: center; border-radius: 50%;
  background: linear-gradient(135deg, #b36bff, #ff4d94); color: #fff; font-weight: 700; font-size: 0.8rem; }
.t { font-size: 0.86rem; }
</style>