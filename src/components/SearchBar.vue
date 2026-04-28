<script setup>
defineProps({
  modelValue: {
    type: String,
    default: '',
  },
})

const emit = defineEmits(['update:modelValue', 'create'])

function updateValue(event) {
  emit('update:modelValue', event.target.value)
}
</script>

<template>
  <section class="search-card">
    <div class="search-card__copy">
      <p class="search-card__eyebrow">Search</p>
      <h2 class="search-card__title">Найди нужную задачу или создай новую</h2>
    </div>

    <div class="search-card__controls">
      <label class="search-input">
        <span class="search-input__icon">⌕</span>
        <input
          :value="modelValue"
          type="search"
          placeholder="Поиск по названию задачи"
          @input="updateValue"
        />
      </label>

      <button class="action-button action-button--accent" type="button" @click="emit('create')">
        Add task
      </button>
    </div>
  </section>
</template>
