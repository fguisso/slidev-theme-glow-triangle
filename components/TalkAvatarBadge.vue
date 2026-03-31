<script setup lang="ts">
defineProps<{
  avatar: string   // primary image — avatar/cartoon (foreground)
  photo: string    // secondary image — real photo (background)
}>()
</script>

<template>
  <div class="talk-avatar" aria-hidden="true">
    <img
      class="talk-avatar__circle talk-avatar__circle--primary"
      :src="avatar"
      alt=""
      loading="lazy"
      decoding="async"
    />
    <img
      class="talk-avatar__circle talk-avatar__circle--secondary"
      :src="photo"
      alt=""
      loading="lazy"
      decoding="async"
    />
  </div>
</template>

<style scoped>
.talk-avatar {
  display: inline-flex;
  align-items: center;
  justify-content: flex-start;
  padding: 0.25rem 0.5rem 0.25rem 0.25rem;
  border-radius: 999px;
  background: transparent;
  gap: 0;
}

.talk-avatar__circle {
  width: 4.5rem;
  height: 4.5rem;
  border-radius: 999px;
  object-fit: cover;
  box-shadow: 0 14px 30px rgba(0, 0, 0, 0.55);
  border: 2px solid rgba(2, 2, 4, 0.85);
  background: rgba(255, 255, 255, 0.04);
}

.talk-avatar__circle + .talk-avatar__circle {
  margin-left: -0.75rem;
}

.talk-avatar__circle--primary {
  position: relative;
  z-index: 2;
}

.talk-avatar__circle--secondary {
  position: relative;
  z-index: 1;
  transform: translateX(-0.75rem) scale(0.88);
  opacity: 0.65;
  filter: saturate(0.75);
}
</style>
