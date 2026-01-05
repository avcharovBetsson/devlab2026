<template>
  <div class="slidev-layout default">
    <slot />
  </div>
</template>

<style scoped>
.slidev-layout.default {
  display: flex;
  flex-direction: column;
  padding: 3rem;
  height: 100%;
  background: #000000;
  position: relative;
  overflow: hidden;
}
</style>
