<script setup lang="ts">
import { useNav, useSlideContext } from '@slidev/client'

const { currentPage, total } = useNav()
const { $slidev } = useSlideContext() as any
</script>

<template>
  <div class="slidev-layout layout-default">
    <main class="content">
      <slot />
    </main>

    <!-- Footer -->
    <footer class="slide-footer">
      <div class="footer-left">
        <LogoWordmark label="guisso.dev" :width="38" class="footer-logo" />
        <svg class="footer-sep" viewBox="0 0 6 6" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
          <polygon points="3,0.5 5.5,5.5 0.5,5.5" fill="currentColor" />
        </svg>
        <span>{{ $slidev?.configs?.title ?? '' }}</span>
      </div>
      <span class="footer-page">{{ currentPage }} / {{ total }}</span>
    </footer>
  </div>
</template>

<style scoped>
.layout-default {
  position: relative;
  display: flex;
  flex-direction: column;
  width: 100%;
  height: 100%;
  padding: 2.4rem 2.8rem 3.2rem;
  overflow: hidden;
}

.content {
  flex: 1;
  display: flex;
  flex-direction: column;
  min-height: 0;
}

/* First h1 in content acts as slide title */
.content :deep(h1:first-child) {
  font-size: 2.2rem;
  margin-bottom: 1.2rem;
  padding-bottom: 0.6rem;
  border-bottom: 1px solid rgba(255, 255, 255, 0.07);
  position: relative;
}

.content :deep(h1:first-child)::after {
  content: '';
  position: absolute;
  bottom: -1px;
  left: 0;
  width: 3rem;
  height: 2px;
  background: linear-gradient(90deg, #00ff7f, transparent);
}

/* Footer */
.slide-footer {
  position: absolute;
  bottom: 0.9rem;
  left: 2.8rem;
  right: 2.8rem;
  display: flex;
  align-items: center;
  justify-content: space-between;
  font-family: var(--font-display);
  font-size: 0.62rem;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: rgba(168, 169, 187, 0.4);
  pointer-events: none;
}

.footer-left {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.footer-logo {
  flex-shrink: 0;
}

.footer-sep {
  width: 8px;
  height: 8px;
  flex-shrink: 0;
  opacity: 0.5;
  color: var(--accent);
}
</style>
