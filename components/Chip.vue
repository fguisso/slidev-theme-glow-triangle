<script setup lang="ts">
defineProps<{
  color?: 'green' | 'purple' | 'blue' | 'orange' | 'red' | 'default'
}>()
</script>

<template>
  <span class="chip" :class="`chip--${color ?? 'default'}`">
    <slot />
  </span>
</template>

<style scoped>
.chip {
  display: inline-flex;
  align-items: center;
  gap: 0.3rem;
  padding: 0.28rem 0.75rem;
  border-radius: 999px;
  font-family: var(--font-display, 'Space Grotesk', sans-serif);
  font-size: 0.72rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.18em;
  border: 1px solid transparent;
  white-space: nowrap;
}

.chip--default { background: rgba(255,255,255,0.08); border-color: rgba(255,255,255,0.12); color: #f5f5ff; }
.chip--green   { background: rgba(0,255,127,0.12);   border-color: rgba(0,255,127,0.35);   color: #d7ffe9; }
.chip--purple  { background: rgba(154,26,255,0.12);  border-color: rgba(154,26,255,0.35);  color: #e8d4ff; }
.chip--blue    { background: rgba(110,110,255,0.12); border-color: rgba(110,110,255,0.35); color: #d6d8ff; }
.chip--orange  { background: rgba(255,179,71,0.10);  border-color: rgba(255,179,71,0.35);  color: #ffddb0; }
.chip--red     { background: rgba(255,77,109,0.10);  border-color: rgba(255,77,109,0.35);  color: #ffd3de; }
</style>
