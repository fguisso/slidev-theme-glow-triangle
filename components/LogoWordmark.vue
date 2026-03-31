<script setup lang="ts">
withDefaults(defineProps<{
  label?: string
  showLeftMarker?: boolean
  showRightMarker?: boolean
  width?: number | string
}>(), {
  label: 'guisso',
  showLeftMarker: true,
  showRightMarker: true,
  width: 180,
})
</script>

<template>
  <svg
    xmlns="http://www.w3.org/2000/svg"
    viewBox="0 0 849.6 329.92"
    class="logo-wordmark"
    role="img"
    :aria-label="`${label} logotipo`"
    :width="width"
  >
    <title>{{ label }}</title>
    <text transform="translate(5.52 250.66)" fill="currentColor">{{ label }}</text>
    <template v-if="showLeftMarker">
      <polygon points="60.34 198.02 84.8 150.91 107.45 198.02 60.34 198.02" fill="currentColor" />
      <polygon
        v-if="showRightMarker && label.trim().toLowerCase() !== 'g'"
        points="741.17 161.02 765.63 208.13 788.28 161.02 741.17 161.02"
        fill="currentColor"
      />
    </template>
  </svg>
</template>

<style scoped>
.logo-wordmark {
  display: block;
  width: auto;
  max-width: 100%;
  color: inherit;
}

.logo-wordmark text {
  font-size: 296.85px;
  font-family: 'Didact Gothic', 'Oferta do Dia', 'Inter', sans-serif;
  /* Reset inherited CSS that breaks SVG text rendering in footers */
  text-transform: none;
  letter-spacing: normal;
  font-variant: normal;
}
</style>
