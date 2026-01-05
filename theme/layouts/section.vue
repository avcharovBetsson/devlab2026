<template>
  <div class="slidev-layout section">
    <slot />
  </div>
</template>

<style scoped>
.slidev-layout.section {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  text-align: center;
  padding: 3rem;
  height: 100%;
  background: #000000;
  position: relative;
  overflow: hidden;
}
</style>
