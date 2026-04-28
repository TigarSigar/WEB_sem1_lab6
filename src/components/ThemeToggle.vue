<script setup>
defineProps({
  theme: {
    type: String,
    required: true,
  },
})

const emit = defineEmits(['toggle'])
</script>

<template>
  <button class="theme-toggle" type="button" @click="emit('toggle')">
    <span class="theme-toggle__label">Theme</span>
    <span class="theme-toggle__value">{{ theme === 'light' ? 'Light' : 'Dark' }}</span>
  </button>
</template>
