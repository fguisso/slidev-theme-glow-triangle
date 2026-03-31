<script setup lang="ts">
defineProps<{
  gap?: string
}>()
</script>

<template>
  <div class="slidev-layout layout-two-cols">
    <main class="content">
      <!-- Left column -->
      <div class="col col-left">
        <slot />
      </div>

      <!-- Vertical divider -->
      <div class="col-divider" />

      <!-- Right column -->
      <div class="col col-right">
        <slot name="right" />
      </div>
    </main>

    <footer class="slide-footer">
      <LogoWordmark label="guisso.dev" :width="38" class="footer-logo" />
    </footer>
  </div>
</template>

<style scoped>
.layout-two-cols {
  position: relative;
  display: flex;
  flex-direction: column;
  width: 100%;
  height: 100%;
  padding: 2.4rem 2.8rem 3rem;
  overflow: hidden;
}

.content {
  flex: 1;
  display: grid;
  grid-template-columns: 1fr auto 1fr;
  gap: 0;
  min-height: 0;
  align-items: start;
}

.col {
  display: flex;
  flex-direction: column;
  min-height: 0;
  min-width: 0;
  overflow: hidden;
  padding: 0 1.6rem;
}

.col-left  { padding-left: 0; }
.col-right { padding-right: 0; }

/* h1 in first col acts as the section title spanning top */
.col-left :deep(h1:first-child),
.col-right :deep(h1:first-child) {
  font-size: 1.9rem;
  margin-bottom: 1rem;
  padding-bottom: 0.5rem;
  border-bottom: 1px solid rgba(255, 255, 255, 0.07);
  position: relative;
}

.col-left :deep(h1:first-child)::after {
  content: '';
  position: absolute;
  bottom: -1px; left: 0;
  width: 2.5rem; height: 2px;
  background: linear-gradient(90deg, #00ff7f, transparent);
}

.col-right :deep(h1:first-child)::after {
  content: '';
  position: absolute;
  bottom: -1px; left: 0;
  width: 2.5rem; height: 2px;
  background: linear-gradient(90deg, #9a1aff, transparent);
}

/* Vertical divider */
.col-divider {
  width: 1px;
  align-self: stretch;
  background: linear-gradient(
    to bottom,
    transparent,
    rgba(255, 255, 255, 0.1) 15%,
    rgba(255, 255, 255, 0.1) 85%,
    transparent
  );
}

/* Footer */
.slide-footer {
  position: absolute;
  bottom: 0.9rem;
  left: 2.8rem;
  right: 2.8rem;
  display: flex;
  align-items: center;
  pointer-events: none;
}

.footer-logo {
  flex-shrink: 0;
}
</style>
