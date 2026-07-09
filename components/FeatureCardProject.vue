<script setup lang="ts">
defineProps<{
  name: string
  tagline?: string
  description?: string
  tags?: string[]
  url?: string
  status?: string   // e.g. 'active', 'v2.0', 'WIP', 'archived'
  color?: 'green' | 'purple' | 'blue'
  icon?: string     // emoji or symbol
}>()

const borders: Record<string, string> = {
  green:  'rgba(0,255,127,0.3)',
  purple: 'rgba(154,26,255,0.3)',
  blue:   'rgba(110,110,255,0.3)',
}
const glows: Record<string, string> = {
  green:  'rgba(0,255,127,0.05)',
  purple: 'rgba(154,26,255,0.06)',
  blue:   'rgba(110,110,255,0.06)',
}
const accents: Record<string, string> = {
  green:  '#00ff7f',
  purple: '#9a1aff',
  blue:   '#6e6eff',
}
const statusColors: Record<string, { bg: string; color: string; border: string }> = {
  active:   { bg: 'rgba(0,255,127,0.1)',   color: '#d7ffe9', border: 'rgba(0,255,127,0.3)'   },
  wip:      { bg: 'rgba(255,179,71,0.1)',   color: '#ffddb0', border: 'rgba(255,179,71,0.3)'  },
  archived: { bg: 'rgba(168,169,187,0.08)', color: '#a8a9bb', border: 'rgba(168,169,187,0.2)' },
}
</script>

<template>
  <component
    :is="url ? 'a' : 'div'"
    :href="url ? (url.startsWith('http') ? url : `https://${url}`) : undefined"
    :target="url ? '_blank' : undefined"
    :rel="url ? 'noopener noreferrer' : undefined"
    class="fcp-card"
    :class="{ 'fcp-card--link': !!url }"
    :style="{
      borderColor: borders[color ?? 'green'],
      background: `linear-gradient(145deg, ${glows[color ?? 'green']}, rgba(12,12,16,0.8))`,
    }"
  >
    <!-- Top bar: icon + name + status -->
    <div class="fcp-top">
      <div class="fcp-identity">
        <span v-if="icon" class="fcp-icon">{{ icon }}</span>
        <svg v-else width="13" height="13" viewBox="0 0 13 13" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
          <polygon
            points="6.5,1 12,11.5 1,11.5"
            fill="none"
            :stroke="accents[color ?? 'green']"
            stroke-width="1.1"
          />
        </svg>
        <span class="fcp-name">{{ name }}</span>
      </div>
      <span
        v-if="status"
        class="fcp-status"
        :style="statusColors[status.toLowerCase()] && {
          background: statusColors[status.toLowerCase()].bg,
          color: statusColors[status.toLowerCase()].color,
          borderColor: statusColors[status.toLowerCase()].border,
        }"
      >{{ status }}</span>
    </div>

    <!-- Tagline -->
    <div v-if="tagline" class="fcp-tagline">{{ tagline }}</div>

    <!-- Description -->
    <p v-if="description" class="fcp-desc">{{ description }}</p>

    <!-- Accent line -->
    <div class="fcp-divider" :style="{ background: accents[color ?? 'green'] }" />

    <!-- Tags + URL -->
    <div class="fcp-footer">
      <div class="fcp-tags">
        <span
          v-for="tag in tags"
          :key="tag"
          class="fcp-tag"
          :style="{ color: accents[color ?? 'green'], borderColor: borders[color ?? 'green'] }"
        >{{ tag }}</span>
      </div>
      <span v-if="url" class="fcp-url">{{ url }}</span>
    </div>
  </component>
</template>

<style scoped>
.fcp-card {
  display: flex;
  flex-direction: column;
  gap: 0.45rem;
  padding: 1rem 1.15rem;
  border: 1px solid;
  border-radius: 0.85rem;
  text-decoration: none;
  color: inherit;
  transition: border-color 0.2s ease, box-shadow 0.2s ease;
}

.fcp-card--link {
  cursor: pointer;
}

.fcp-card--link:hover {
  box-shadow: 0 0 0 1px currentColor;
}

.fcp-top {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 0.5rem;
}

.fcp-identity {
  display: flex;
  align-items: center;
  gap: 0.45rem;
}

.fcp-icon {
  font-size: 1rem;
  line-height: 1;
}

.fcp-name {
  font-family: var(--font-display, 'Space Grotesk', sans-serif);
  font-size: 0.92rem;
  font-weight: 700;
  color: #f5f5ff;
  letter-spacing: -0.015em;
}

.fcp-status {
  font-family: var(--font-display, 'Space Grotesk', sans-serif);
  font-size: 0.58rem;
  font-weight: 700;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  padding: 0.15rem 0.5rem;
  border: 1px solid;
  border-radius: 999px;
  background: rgba(255,255,255,0.06);
  color: rgba(168,169,187,0.7);
  border-color: rgba(255,255,255,0.12);
}

.fcp-tagline {
  font-family: var(--font-display, 'Space Grotesk', sans-serif);
  font-size: 0.78rem;
  font-weight: 600;
  color: rgba(245, 245, 255, 0.75);
  line-height: 1.3;
}

.fcp-desc {
  font-size: 0.7rem;
  color: rgba(168, 169, 187, 0.65);
  line-height: 1.45;
  margin: 0;
}

.fcp-divider {
  height: 1px;
  width: 2rem;
  border-radius: 1px;
  opacity: 0.4;
  /* push divider + footer to the bottom so cards of different text lengths
     keep their tags/url aligned on a common baseline in a grid row */
  margin: auto 0 0.1rem;
}

.fcp-footer {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 0.5rem;
  flex-wrap: wrap;
}

.fcp-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 0.3rem;
}

.fcp-tag {
  font-family: var(--font-display, 'Space Grotesk', sans-serif);
  font-size: 0.58rem;
  font-weight: 700;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  padding: 0.12rem 0.42rem;
  border: 1px solid;
  border-radius: 0.3rem;
  background: rgba(255, 255, 255, 0.04);
}

.fcp-url {
  font-family: var(--font-mono, 'JetBrains Mono', monospace);
  font-size: 0.58rem;
  color: rgba(168, 169, 187, 0.35);
  letter-spacing: 0.02em;
  white-space: nowrap;
}
</style>
