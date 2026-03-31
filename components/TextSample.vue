<script setup lang="ts">
defineProps<{
  label?: string
}>()
</script>

<template>
  <div class="text-sample">
    <div v-if="label" class="text-sample__label">{{ label }}</div>
    <div class="text-sample__content">
      <slot />
    </div>
  </div>
</template>

<style scoped>
.text-sample {
  padding: 0.6rem 0.9rem;
  background: rgba(255, 255, 255, 0.03);
  border-radius: 0.5rem;
  border: 1px solid rgba(255, 255, 255, 0.06);
}

.text-sample__label {
  font-family: var(--font-mono, 'JetBrains Mono', monospace);
  font-size: 0.58rem;
  color: rgba(168, 169, 187, 0.45);
  text-transform: uppercase;
  letter-spacing: 0.1em;
  margin-bottom: 0.3rem;
}

.text-sample__content {
  line-height: 1.4;
}
</style>
