# Todo App — React Router

**A task manager demonstrating client-side routing and REST API requests.**

## Features

- Task list with search and alphabetical sorting.
- Add a task.
- Open an individual task page by its ID.
- Edit and delete a task from its detail page.
- Loading states and navigation between list and detail views.

## Technology

- React 19
- React Router 7
- Fetch API and custom request hooks
- CSS Modules
- JSON Server (external local API)

## Run locally

Requirements: Node.js and npm.

Install and start the frontend:

```bash
npm install
npm start
```

Start the JSON Server API in a separate terminal from the repository root:

```bash
npx json-server@0.17.4 --watch src/db.json --port 3005
```

The frontend expects the API at `http://localhost:3005/todos`.

## Project status

A React learning project focused on routing, URL parameters, reusable request hooks, and CRUD workflows. JSON Server is launched separately and is not listed as a project dependency.

## Русская версия

<details>
<summary>Описание на русском</summary>

Менеджер задач на React Router. Список задач поддерживает поиск, сортировку и добавление. Каждая задача открывается на отдельной странице, где доступны редактирование и удаление.

Запуск frontend:

```bash
npm install
npm start
```

Запуск локального API во втором терминале:

```bash
npx json-server@0.17.4 --watch src/db.json --port 3005
```

Проект демонстрирует маршрутизацию, параметры URL, собственные хуки запросов и CRUD-операции.

</details>
