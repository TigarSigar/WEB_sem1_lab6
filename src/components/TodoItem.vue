<script setup>
defineProps({
  todo: {
    type: Object,
    required: true,
  },
})

const emit = defineEmits(['toggle', 'edit', 'delete'])
</script>

<template>
  <article class="todo-item" :class="{ 'todo-item--done': todo.completed }">
    <label class="todo-item__check">
      <input type="checkbox" :checked="todo.completed" @change="emit('toggle', todo.id)" />
      <span></span>
    </label>

    <div class="todo-item__content">
      <h3 class="todo-item__title">{{ todo.title }}</h3>
      <span class="todo-item__tag">{{ todo.tag }}</span>
    </div>

    <div class="todo-item__actions">
      <button class="icon-button" type="button" aria-label="Edit task" @click="emit('edit', todo)">
        Edit
      </button>
      <button
        class="icon-button icon-button--danger"
        type="button"
        aria-label="Delete task"
        @click="emit('delete', todo.id)"
      >
        Delete
      </button>
    </div>
  </article>
</template>
