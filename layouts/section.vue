<template>
  <div class="slidev-layout layout-section">
    <div class="section-content">
      <slot />
    </div>
  </div>
</template>

<style scoped>
.layout-section {
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
  width: 100%;
  height: 100%;
  overflow: hidden;
}

/* Content */
.section-content {
  text-align: center;
  position: relative;
  z-index: 1;
  padding: 2rem 4rem;
}

.section-content :deep(h1) {
  font-size: 3rem;
  font-weight: 700;
  letter-spacing: -0.025em;
  margin: 0 0 0.8rem;
  color: var(--fg);
}

.section-content :deep(h2) {
  font-size: 1.1rem;
  font-weight: 400;
  color: var(--muted);
  margin: 0;
}

.section-content :deep(p) {
  color: var(--muted);
  font-size: 1rem;
  margin: 0.5rem 0 0;
}

/* Eyebrow text above h1 */
.section-content :deep(h4) {
  font-size: 0.7rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.3em;
  color: var(--accent);
  margin: 0 0 1rem;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
}

.section-content :deep(h4)::before {
  content: '';
  display: inline-block;
  width: 20px;
  height: 1px;
  background: var(--accent);
  opacity: 0.7;
}
.section-content :deep(h4)::after {
  content: '';
  display: inline-block;
  width: 20px;
  height: 1px;
  background: var(--accent);
  opacity: 0.7;
}
</style>
