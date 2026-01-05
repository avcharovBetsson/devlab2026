<template>
  <div class="slidev-layout two-cols-header">
    <div class="header">
      <slot name="header" />
    </div>
    <div class="left">
      <slot name="left" />
    </div>
    <div class="right">
      <slot name="right" />
    </div>
    <slot />
  </div>
</template>

<style scoped>
.slidev-layout.two-cols-header {
  display: grid;
  grid-template-rows: auto 1fr;
  grid-template-columns: 1fr 1fr;
  gap: 2rem;
  padding: 3rem;
  height: 100%;
  background: #000000;
  position: relative;
  overflow: hidden;
}

.header {
  grid-column: 1 / -1;
}

.left, .right {
  display: flex;
  flex-direction: column;
  justify-content: center;
}
</style>
