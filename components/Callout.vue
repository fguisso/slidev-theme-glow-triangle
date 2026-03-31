<script setup lang="ts">
const props = defineProps<{
  type?: 'info' | 'tip' | 'warn' | 'danger'
  title?: string
}>()

const config = {
  info:   { icon: 'ℹ',  label: 'Info',    color: '#6e6eff', bg: 'rgba(110,110,255,0.08)', border: 'rgba(110,110,255,0.3)' },
  tip:    { icon: '◆',  label: 'Tip',     color: '#00ff7f', bg: 'rgba(0,255,127,0.07)',   border: 'rgba(0,255,127,0.3)'   },
  warn:   { icon: '▲',  label: 'Warning', color: '#ffb347', bg: 'rgba(255,179,71,0.08)',  border: 'rgba(255,179,71,0.3)'  },
  danger: { icon: '✕',  label: 'Danger',  color: '#ff4d6d', bg: 'rgba(255,77,109,0.08)', border: 'rgba(255,77,109,0.3)'  },
}

const variant = props.type ?? 'info'
const c = config[variant]
</script>

<template>
  <div
    class="callout"
    :style="{
      '--c-color':  c.color,
      '--c-bg':     c.bg,
      '--c-border': c.border,
    }"
  >
    <span class="callout__icon" aria-hidden="true">{{ c.icon }}</span>
    <div class="callout__content">
      <strong v-if="title ?? c.label" class="callout__title">{{ title ?? c.label }}</strong>
      <slot />
    </div>
  </div>
</template>

<style scoped>
.callout {
  display: flex;
  gap: 0.9rem;
  padding: 0.9rem 1.2rem;
  border-radius: 0.6rem;
  background: var(--c-bg);
  border: 1px solid var(--c-border);
  border-left-width: 3px;
  margin: 0.8rem 0;
  font-size: 0.92rem;
  align-items: flex-start;
}

.callout__icon {
  font-size: 0.85em;
  color: var(--c-color);
  line-height: 1.7;
  flex-shrink: 0;
  font-style: normal;
}

.callout__content {
  flex: 1;
  min-width: 0;
  color: var(--muted-strong, #d2d3e4);
  line-height: 1.6;
}

.callout__title {
  display: block;
  font-family: var(--font-display, 'Space Grotesk', sans-serif);
  font-size: 0.78rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.15em;
  color: var(--c-color);
  margin-bottom: 0.3rem;
}
</style>
