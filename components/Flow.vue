<script setup lang="ts">
defineProps<{ steps: { t: string; s?: string }[]; from?: string; to?: string }>()
</script>

<template>
  <div class="frame">
    <div class="row">
      <div v-for="(st, i) in steps" :key="i" v-click class="box" :class="{ last: i === steps.length - 1 }">
        <svg v-if="i > 0" class="arr" viewBox="0 0 28 14">
          <path d="M1 7h22M17 1.5L25 7l-8 5.5" fill="none" stroke="#ff4d94" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" />
        </svg>
        <span class="n">{{ i + 1 }}</span>
        <b>{{ st.t }}</b>
        <small v-if="st.s">{{ st.s }}</small>
      </div>
    </div>
    <div v-if="from" class="axis">
      <span>{{ from }}</span><i /><span>{{ to }}</span>
    </div>
  </div>
</template>

<style scoped>
.row { display: flex; gap: 30px; padding: 0.4rem 0; }
.box { position: relative; flex: 1; min-width: 0; display: flex; flex-direction: column; align-items: center; text-align: center; gap: 0.25rem;
  padding: 1.1rem 0.5rem 0.8rem; border-radius: 12px; background: rgba(179, 107, 255, 0.1); border: 1px solid rgba(190, 150, 255, 0.35); }
.box.last { border-color: #ffb547; background: rgba(255, 181, 71, 0.1); }
.box b { font-size: 0.8rem; } .box small { font-size: 0.66rem; color: #a99bc4; line-height: 1.3; }
.n { position: absolute; top: -10px; width: 20px; height: 20px; border-radius: 50%; display: grid; place-items: center;
  background: linear-gradient(135deg, #b36bff, #ff4d94); font-size: 0.66rem; font-weight: 700; color: #fff; }
.arr { position: absolute; left: -29px; top: 50%; width: 26px; height: 14px; margin-top: -7px; }
.axis { display: flex; align-items: center; gap: 0.6rem; margin-top: 0.7rem; font-size: 0.7rem; color: #a99bc4; }
.axis i { flex: 1; height: 3px; border-radius: 2px; background: linear-gradient(90deg, #3be0a3, #b36bff, #ffb547); }
</style>