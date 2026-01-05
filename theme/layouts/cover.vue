<template>
  <div class="slidev-layout cover">
    <slot />
  </div>
</template>

<style scoped>
.slidev-layout.cover {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 3rem;
  height: 100%;
  background: #000000;
  position: relative;
  overflow: hidden;
}
</style>
