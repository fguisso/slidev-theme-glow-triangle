<script setup lang="ts">
// Displays any string broken into labeled, colored segments.
// Works for URLs, commands, regex, schemas, or any string anatomy.
//
// Usage:
// <Breakdown :parts="[
//   { text: 'http://', label: 'protocol', color: '#9a1aff' },
//   { text: 'api.example.com', label: 'host', sub: 'domínio', color: '#00ff7f' },
// ]" />

interface Part {
  text:   string
  label:  string
  sub?:   string
  color:  string  // CSS color — e.g. '#00ff7f' or 'var(--accent)'
}

defineProps<{
  parts: Part[]
}>()
</script>

<template>
  <div class="bd-row">
    <div
      v-for="(p, i) in parts"
      :key="i"
      class="bd-seg"
      :style="`--c: ${p.color}; --bg: color-mix(in srgb, ${p.color} 13%, transparent)`"
    >
      <div class="bd-text">{{ p.text }}</div>
      <div class="bd-line" aria-hidden="true" />
      <div class="bd-meta">
        <span class="bd-label">{{ p.label }}</span>
        <span v-if="p.sub" class="bd-sub">{{ p.sub }}</span>
      </div>
    </div>
  </div>
</template>

<style scoped>
.bd-row {
  display: flex;
  align-items: flex-start;
  overflow-x: auto;
  flex-wrap: nowrap;
}

.bd-seg {
  display: flex;
  flex-direction: column;
  align-items: center;
  cursor: default;
}

.bd-text {
  background: var(--bg);
  color: var(--c);
  font-family: var(--font-mono, 'JetBrains Mono', monospace);
  font-size: 0.9rem;
  font-weight: 500;
  padding: 0.35rem 0.55rem;
  border-radius: 5px 5px 0 0;
  border-bottom: 2px solid var(--c);
  white-space: nowrap;
  box-shadow: inset 0 0 0 1px rgba(255, 255, 255, 0.04);
  transition: box-shadow 0.18s;
}

.bd-seg:hover .bd-text {
  box-shadow: 0 0 14px var(--c), inset 0 0 0 1px rgba(255, 255, 255, 0.04);
}

.bd-line {
  width: 1px;
  height: 0.9rem;
  background: var(--c);
  opacity: 0.35;
  flex-shrink: 0;
}

.bd-meta {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.1rem;
}

.bd-label {
  font-family: var(--font-mono, 'JetBrains Mono', monospace);
  font-size: 0.6rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.07em;
  color: var(--c);
  white-space: nowrap;
}

.bd-sub {
  font-family: var(--font-sans, 'Inter', system-ui, sans-serif);
  font-size: 0.57rem;
  font-style: italic;
  color: rgba(168, 169, 187, 0.5);
  white-space: nowrap;
}
</style>
