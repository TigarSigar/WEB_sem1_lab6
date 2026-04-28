<script setup>
import TodoItem from './TodoItem.vue'

defineProps({
  title: {
    type: String,
    required: true,
  },
  eyebrow: {
    type: String,
    default: '',
  },
  emptyMessage: {
    type: String,
    required: true,
  },
  todos: {
    type: Array,
    required: true,
  },
  tone: {
    type: String,
    default: 'default',
  },
})

const emit = defineEmits(['toggle', 'edit', 'delete'])
</script>

<template>
  <section class="todo-list" :class="tone === 'muted' ? 'todo-list--muted' : ''">
    <header class="todo-list__header">
      <div>
        <p class="todo-list__eyebrow">{{ eyebrow }}</p>
        <h2 class="todo-list__title">{{ title }}</h2>
      </div>
      <span class="todo-list__count">{{ todos.length }}</span>
    </header>

    <div v-if="todos.length" class="todo-list__items">
      <TodoItem
        v-for="todo in todos"
        :key="todo.id"
        :todo="todo"
        @toggle="emit('toggle', $event)"
        @edit="emit('edit', $event)"
        @delete="emit('delete', $event)"
      />
    </div>

    <p v-else class="todo-list__empty">{{ emptyMessage }}</p>
  </section>
</template>
