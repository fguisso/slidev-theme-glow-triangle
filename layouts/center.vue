<template>
  <div class="slidev-layout layout-center">
    <div class="center-content">
      <slot />
    </div>
  </div>
</template>

<style scoped>
.layout-center {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 100%;
  height: 100%;
  padding: 2rem 4rem;
  overflow: hidden;
}

.center-content {
  text-align: center;
  width: 100%;
  max-width: 900px;
  position: relative;
  z-index: 1;
}

.center-content :deep(h1) {
  font-size: 4rem;
  font-weight: 700;
  letter-spacing: -0.03em;
  margin: 0 0 0.5rem;
  line-height: 1;
}

.center-content :deep(h2) {
  font-size: 1.4rem;
  font-weight: 400;
  color: var(--muted);
  margin: 0 0 1.5rem;
  font-family: var(--font-sans);
}

.center-content :deep(p) {
  color: var(--muted);
  font-size: 1.1rem;
  line-height: 1.7;
  margin: 0;
}

/* Large stat number pattern */
.center-content :deep(.stat) {
  font-size: 6rem;
  font-weight: 700;
  font-family: var(--font-display);
  background: linear-gradient(90deg, #00ff7f, #6e6eff);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  line-height: 1;
  display: block;
  margin-bottom: 0.3rem;
}
</style>
