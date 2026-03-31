<script setup lang="ts">
defineProps<{
  title?: string
  color?: 'green' | 'purple' | 'blue' | 'default'
}>()
</script>

<template>
  <div class="glow-box" :class="`glow-box--${color ?? 'default'}`">
    <div v-if="title" class="glow-box__title">{{ title }}</div>
    <div class="glow-box__body">
      <slot />
    </div>
  </div>
</template>

<style scoped>
.glow-box {
  position: relative;
  border-radius: 0.75rem;
  padding: 1.2rem 1.4rem;
  background: var(--panel, #131318);
  border: 1px solid rgba(255, 255, 255, 0.08);
  overflow: hidden;
}

/* Glow pseudo-layer */
.glow-box::before {
  content: '';
  position: absolute;
  inset: 0;
  border-radius: inherit;
  pointer-events: none;
  opacity: 0.35;
  filter: blur(30px);
  transition: opacity 0.2s ease;
}

.glow-box--default::before { background: linear-gradient(135deg, rgba(0,255,127,0.2), rgba(110,110,255,0.2)); }
.glow-box--green::before   { background: linear-gradient(135deg, rgba(0,255,127,0.3), rgba(0,200,80,0.2)); }
.glow-box--purple::before  { background: linear-gradient(135deg, rgba(154,26,255,0.3), rgba(100,0,200,0.2)); }
.glow-box--blue::before    { background: linear-gradient(135deg, rgba(110,110,255,0.3), rgba(70,70,200,0.2)); }

/* Border accent line */
.glow-box--default { border-color: rgba(0,255,127,0.18); }
.glow-box--green   { border-color: rgba(0,255,127,0.3); }
.glow-box--purple  { border-color: rgba(154,26,255,0.3); }
.glow-box--blue    { border-color: rgba(110,110,255,0.3); }

/* Triangle corner accent */
.glow-box::after {
  content: '';
  position: absolute;
  top: 0; right: 0;
  width: 0; height: 0;
  border-style: solid;
  border-width: 0 20px 20px 0;
  opacity: 0.3;
}

.glow-box--default::after { border-color: transparent #00ff7f transparent transparent; }
.glow-box--green::after   { border-color: transparent #00ff7f transparent transparent; }
.glow-box--purple::after  { border-color: transparent #9a1aff transparent transparent; }
.glow-box--blue::after    { border-color: transparent #6e6eff transparent transparent; }

.glow-box__title {
  font-family: var(--font-display, 'Space Grotesk', sans-serif);
  font-size: 0.75rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.2em;
  color: rgba(168, 169, 187, 0.7);
  margin-bottom: 0.75rem;
  position: relative;
  z-index: 1;
}

.glow-box--green  .glow-box__title { color: rgba(0, 255, 127, 0.8); }
.glow-box--purple .glow-box__title { color: rgba(154, 26, 255, 0.9); }
.glow-box--blue   .glow-box__title { color: rgba(110, 110, 255, 0.9); }

.glow-box__body {
  position: relative;
  z-index: 1;
}
</style>
