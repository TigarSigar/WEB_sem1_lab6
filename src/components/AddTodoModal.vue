<script setup>
import { reactive, watch } from 'vue'

const props = defineProps({
  mode: {
    type: String,
    default: 'create',
  },
  todo: {
    type: Object,
    default: null,
  },
})

const emit = defineEmits(['close', 'save'])

const form = reactive({
  id: null,
  title: '',
  tag: 'General',
})

watch(
  () => props.todo,
  (todo) => {
    form.id = todo?.id ?? null
    form.title = todo?.title ?? ''
    form.tag = todo?.tag ?? 'General'
  },
  { immediate: true },
)

function submitForm() {
  const normalizedTitle = form.title.trim()

  if (!normalizedTitle) {
    return
  }

  emit('save', {
    id: form.id,
    title: normalizedTitle,
    tag: form.tag,
  })
}
</script>

<template>
  <div class="modal-backdrop" @click.self="emit('close')">
    <section class="modal-card">
      <header class="modal-card__header">
        <div>
          <p class="modal-card__eyebrow">{{ mode === 'create' ? 'Create' : 'Edit' }}</p>
          <h2 class="modal-card__title">
            {{ mode === 'create' ? 'Добавить задачу' : 'Обновить задачу' }}
          </h2>
        </div>
        <button class="icon-button" type="button" @click="emit('close')">Close</button>
      </header>

      <form class="modal-form" @submit.prevent="submitForm">
        <label class="modal-form__field">
          <span>Название задачи</span>
          <input
            v-model="form.title"
            type="text"
            maxlength="120"
            placeholder="Например, настроить CI/CD"
          />
        </label>

        <label class="modal-form__field">
          <span>Тег</span>
          <select v-model="form.tag">
            <option>General</option>
            <option>Design</option>
            <option>Sprint</option>
            <option>QA</option>
            <option>Pitch</option>
          </select>
        </label>

        <div class="modal-form__actions">
          <button class="action-button" type="button" @click="emit('close')">Cancel</button>
          <button class="action-button action-button--accent" type="submit">
            {{ mode === 'create' ? 'Save task' : 'Update task' }}
          </button>
        </div>
      </form>
    </section>
  </div>
</template>
