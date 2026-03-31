<template>
  <div class="slidev-layout layout-cover">
    <!-- Brand mark — bottom left using the real wordmark -->
    <div class="cover-logo">
      <LogoWordmark label="guisso.dev" :width="110" />
    </div>

    <!-- Content area -->
    <div class="cover-content">
      <slot />
    </div>
  </div>
</template>

<style scoped>
.layout-cover {
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
  width: 100%;
  height: 100%;
  overflow: hidden;
}

/* Cover content: centered column */
.cover-content {
  text-align: center;
  padding: 2rem 4rem;
  max-width: 840px;
  position: relative;
  z-index: 1;
}

/* Title: Oferta do Dia, plain white — gradient goes on <span class="gradient-text"> */
.cover-content :deep(h1) {
  font-family: var(--font-special, 'Oferta do Dia', 'Space Grotesk', sans-serif);
  font-size: 3.4rem;
  font-weight: 700;
  letter-spacing: -0.03em;
  line-height: 1.1;
  margin: 0 0 1rem;
  color: var(--fg);
}

/* Subtitle / tagline */
.cover-content :deep(h2) {
  font-size: 1.3rem;
  font-weight: 400;
  color: var(--muted);
  letter-spacing: -0.01em;
  margin: 0 0 2rem;
  font-family: var(--font-sans);
}

/* Any paragraph acts as meta info (author, date, etc.) */
.cover-content :deep(p) {
  font-size: 0.85rem;
  color: rgba(168, 169, 187, 0.55);
  letter-spacing: 0.08em;
  font-family: var(--font-display);
  text-transform: uppercase;
  margin: 0;
}

/* Separator */
.cover-content :deep(hr) {
  border: none;
  width: 60px;
  height: 2px;
  margin: 1.5rem auto;
  background: linear-gradient(90deg, #00ff7f, #9a1aff);
  border-radius: 1px;
}

/* Brand logomark — bottom left */
.cover-logo {
  position: absolute;
  bottom: 1.1rem;
  left: 1.8rem;
  color: rgba(168, 169, 187, 0.3);
  pointer-events: none;
  z-index: 1;
}
</style>
