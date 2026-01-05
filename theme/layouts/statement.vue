<template>
  <div class="slidev-layout statement">
    <slot />
  </div>
</template>

<style scoped>
.slidev-layout.statement {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  text-align: center;
  padding: 4rem;
  height: 100%;
  background: #000000;
  position: relative;
  overflow: hidden;
}
</style>
