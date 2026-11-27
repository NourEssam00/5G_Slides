<template>
  <div class="slidev-layout cv">
    <div class="lg"><img src="/logo.png" alt="logo" /></div>
    <div class="body"><slot /></div>
  </div>
</template>

<style scoped>
.cv { display: flex; flex-direction: column; align-items: center; justify-content: center; text-align: center; overflow: hidden; }
.lg { width: 116px; height: 116px; flex: none; border-radius: 50%; overflow: hidden; background: #fff; }
.lg img { width: 100%; height: 100%; object-fit: cover; transform: scale(var(--zoom, 1.15)); }
.body { width: 100%; margin-top: 1.1rem; }
</style>