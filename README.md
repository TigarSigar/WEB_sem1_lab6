# Lab 6 • TDT Web on Vue 3

Шестая лабораторная переписывает `TDT Web` на `Vue 3 + Vite + SASS`.

## Что реализовано

- список задач на Vue-компонентах;
- добавление и редактирование через модальное окно;
- поиск по названию;
- разделение на открытые и завершённые задачи;
- светлая и тёмная темы;
- сохранение задач и темы в `localStorage`;
- сборка через `Vite`;
- подготовленный CI/CD workflow для GitHub Pages.

## Структура

- `src/App.vue` — корневой компонент и состояние приложения;
- `src/components/TodoItem.vue` — карточка задачи;
- `src/components/TodoList.vue` — секция списка;
- `src/components/AddTodoModal.vue` — модальное окно;
- `src/components/SearchBar.vue` — поиск и кнопка добавления;
- `src/components/ThemeToggle.vue` — переключение темы;
- `src/styles/main.scss` — общие стили.

## Скрипты

```bash
npm install
npm start
npm run dev
npm run build
```

`index.html` в корне `lab6` — это Vite-entry, его не нужно открывать двойным кликом через `file://`.

## Деплой

Workflow для GitHub Pages лежит в `.github/workflows/lab6-deploy.yml`.

Ссылка на деплой после публикации репозитория:
`https://<github-username>.github.io/<repository-name>/`
