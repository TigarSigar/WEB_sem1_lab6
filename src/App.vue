<script setup>
import { computed, reactive, ref, watch } from 'vue'
import AddTodoModal from './components/AddTodoModal.vue'
import SearchBar from './components/SearchBar.vue'
import ThemeToggle from './components/ThemeToggle.vue'
import TodoList from './components/TodoList.vue'

const STORAGE_KEY = 'tdt-lab6-todos'
const THEME_KEY = 'tdt-lab6-theme'
const logoSrc = `${import.meta.env.BASE_URL}ic_launcher-playstore.png`

const starterTodos = [
  {
    id: 1,
    title: 'Собрать референсы для pixel-art обложки',
    tag: 'Design',
    completed: false,
    createdAt: '2026-04-13T10:00:00.000Z',
  },
  {
    id: 2,
    title: 'Протестировать форму добавления задачи',
    tag: 'Sprint',
    completed: false,
    createdAt: '2026-04-13T10:05:00.000Z',
  },
  {
    id: 3,
    title: 'Проверить адаптивность desktop и tablet версии',
    tag: 'QA',
    completed: false,
    createdAt: '2026-04-13T10:10:00.000Z',
  },
  {
    id: 4,
    title: 'Подготовить короткий питч к защите',
    tag: 'Pitch',
    completed: true,
    createdAt: '2026-04-13T10:15:00.000Z',
  },
]

function loadTodos() {
  try {
    const raw = localStorage.getItem(STORAGE_KEY)
    return raw ? JSON.parse(raw) : starterTodos
  } catch (error) {
    console.error('Failed to load todos from storage', error)
    return starterTodos
  }
}

const todos = ref(loadTodos())
const searchQuery = ref('')
const theme = ref(localStorage.getItem(THEME_KEY) || 'light')
const modalState = reactive({
  open: false,
  mode: 'create',
  todo: null,
})

const filteredTodos = computed(() => {
  const normalizedQuery = searchQuery.value.trim().toLowerCase()

  if (!normalizedQuery) {
    return todos.value
  }

  return todos.value.filter((todo) => todo.title.toLowerCase().includes(normalizedQuery))
})

const activeTodos = computed(() => filteredTodos.value.filter((todo) => !todo.completed))
const completedTodos = computed(() => filteredTodos.value.filter((todo) => todo.completed))
const openTasksCount = computed(() => todos.value.filter((todo) => !todo.completed).length)
const completedTasksCount = computed(() => todos.value.filter((todo) => todo.completed).length)

watch(
  todos,
  (value) => {
    localStorage.setItem(STORAGE_KEY, JSON.stringify(value))
  },
  { deep: true },
)

watch(
  theme,
  (value) => {
    document.documentElement.dataset.theme = value
    localStorage.setItem(THEME_KEY, value)
  },
  { immediate: true },
)

function openCreateModal() {
  modalState.open = true
  modalState.mode = 'create'
  modalState.todo = null
}

function openEditModal(todo) {
  modalState.open = true
  modalState.mode = 'edit'
  modalState.todo = { ...todo }
}

function closeModal() {
  modalState.open = false
  modalState.todo = null
}

function saveTodo(payload) {
  if (payload.id) {
    todos.value = todos.value.map((todo) => (todo.id === payload.id ? { ...todo, ...payload } : todo))
  } else {
    todos.value = [
      {
        id: Date.now(),
        title: payload.title,
        tag: payload.tag,
        completed: false,
        createdAt: new Date().toISOString(),
      },
      ...todos.value,
    ]
  }

  closeModal()
}

function toggleTodo(id) {
  todos.value = todos.value.map((todo) => (todo.id === id ? { ...todo, completed: !todo.completed } : todo))
}

function deleteTodo(id) {
  todos.value = todos.value.filter((todo) => todo.id !== id)
}

function toggleTheme() {
  theme.value = theme.value === 'light' ? 'dark' : 'light'
}
</script>

<template>
  <div class="app-shell" :class="`app-shell--${theme}`">
    <div class="app-shell__glow app-shell__glow--one"></div>
    <div class="app-shell__glow app-shell__glow--two"></div>

    <main class="workspace">
      <section class="hero-card">
        <div class="hero-card__copy">
          <p class="hero-card__eyebrow">Lab 6 • Vue 3 + Vite</p>
          <h1 class="hero-card__title">ToDoTime</h1>
          <p class="hero-card__text">
            Переписанный TDT Web на Vue-компонентах: поиск, модалка, разделение задач
            по статусам и переключение темы в одном Vite-проекте.
          </p>
        </div>

        <div class="hero-card__meta">
          <div class="logo-badge">
            <img :src="logoSrc" alt="TDT logo" />
          </div>

          <div class="stat-pill">
            <span class="stat-pill__label">Open tasks</span>
            <span class="stat-pill__value">{{ openTasksCount }}</span>
          </div>

          <ThemeToggle :theme="theme" @toggle="toggleTheme" />
        </div>
      </section>

      <section class="panel-grid">
        <div class="panel-grid__main">
          <header class="toolbar">
            <SearchBar
              :model-value="searchQuery"
              @update:model-value="searchQuery = $event"
              @create="openCreateModal"
            />
          </header>

          <TodoList
            title="Открытые задачи"
            eyebrow="Today"
            empty-message="Все задачи закрыты. Самое время добавить новую."
            :todos="activeTodos"
            @toggle="toggleTodo"
            @edit="openEditModal"
            @delete="deleteTodo"
          />

          <TodoList
            title="Завершённые задачи"
            eyebrow="Done"
            empty-message="Завершённые задачи появятся здесь после отметки."
            :todos="completedTodos"
            tone="muted"
            @toggle="toggleTodo"
            @edit="openEditModal"
            @delete="deleteTodo"
          />
        </div>

        <aside class="panel-grid__side summary-card">
          <div class="summary-card__section">
            <p class="summary-card__eyebrow">Workspace</p>
            <h2 class="summary-card__title">Vue component map</h2>
            <ul class="summary-card__list">
              <li><span>App.vue</span><strong>state + computed</strong></li>
              <li><span>SearchBar</span><strong>query + add button</strong></li>
              <li><span>TodoList</span><strong>props + emit</strong></li>
              <li><span>AddTodoModal</span><strong>v-if modal form</strong></li>
              <li><span>ThemeToggle</span><strong>watch + localStorage</strong></li>
            </ul>
          </div>

          <div class="summary-card__section summary-card__section--accent">
            <p class="summary-card__eyebrow">Status</p>
            <div class="summary-card__metrics">
              <div>
                <span>Active</span>
                <strong>{{ openTasksCount }}</strong>
              </div>
              <div>
                <span>Completed</span>
                <strong>{{ completedTasksCount }}</strong>
              </div>
            </div>
            <p class="summary-card__text">
              Данные сохраняются в <code>localStorage</code>, а тема приложения
              синхронизируется через <code>watch</code>.
            </p>
          </div>
        </aside>
      </section>

      <button class="fab" type="button" @click="openCreateModal">
        <span>+</span>
      </button>
    </main>

    <AddTodoModal
      v-if="modalState.open"
      :mode="modalState.mode"
      :todo="modalState.todo"
      @close="closeModal"
      @save="saveTodo"
    />
  </div>
</template>
