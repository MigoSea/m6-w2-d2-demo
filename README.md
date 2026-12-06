# Module 6 Week 2 Day 2 In-Class Exercise / Demo — Redux Toolkit Todo App

**Student Name:** Migo Sea  
**Student GitHub:** [https://github.com/MigoSea](https://github.com/MigoSea)  
**Repository:** [m6-w2-d2-demo](https://github.com/MigoSea/m6-w2-d2-demo)  
**Course:** Full Stack Web Development (WEB503 / WEB803) — Westcliff University  
**Submission:** GAP Week 6 Day 2 Exercise  

---

## 📌 Overview
This project implements the **Redux Toolkit Fundamentals Todo Application** using feature slices (`todosSlice`, `filtersSlice`), async thunks (`fetchTodos`, `saveNewTodo`) backed by the MirageJS fake REST API (`src/api/server.js`), and `configureStore` in `src/store.js`.

---

## 📂 Project Structure
```text
m6-w2-d2-demo/
│
├── public/
├── src/
│   ├── api/
│   │   ├── client.js                     # AJAX helper (GET / POST)
│   │   └── server.js                     # MirageJS fake API endpoints & seeded todos
│   ├── exampleAddons/
│   ├── features/
│   │   ├── filters/
│   │   │   ├── colors.js                 # Available color tags & capitalize helper
│   │   │   └── filtersSlice.js           # Status & color filter reducer
│   │   ├── footer/
│   │   │   └── Footer.js                 # Actions, remaining count, status & color filters
│   │   ├── header/
│   │   │   └── Header.js                 # Input box for adding new todos
│   │   └── todos/
│   │       ├── TodoList.js               # Todo list container
│   │       ├── TodoListItem.js           # Todo row (toggle, color select, delete)
│   │       ├── todosSlice.js             # Entity adapter, thunks & todo reducers
│   │       └── times-solid.svg
│   ├── App.js                            # Root layout (Header, TodoList, Footer)
│   ├── index.css
│   ├── index.js                          # Dispatches fetchTodos() & wraps App with Provider
│   └── store.js                          # configureStore combining todos & filters reducers
│
├── screenshots/                          # Visual verification screenshots
│   ├── 01_terminal_npm_start.png
│   ├── 02_vscode_store_features.png
│   ├── 03_vscode_app_js.png
│   ├── 04_vscode_index_js.png
│   └── 05_browser_todos_app.png
│
├── .gitignore
├── package.json
└── README.md
```

---

## 🚀 Setup & Running Locally

```bash
npm install
npm install @reduxjs/toolkit react-redux
npm start
```

---

## 📸 Visual Verification Screenshots

| Portion # | File Name | Description |
|:---|:---|:---|
| **Portion 1** | `screenshots/01_terminal_npm_start.png` | Terminal: Installing packages & running `npm start` |
| **Portion 2** | `screenshots/02_vscode_store_features.png` | VS Code: `src/store.js` & organized `src/features/` directory |
| **Portion 3** | `screenshots/03_vscode_app_js.png` | VS Code: `src/App.js` rendering `<Header />`, `<TodoList />`, `<Footer />` |
| **Portion 4** | `screenshots/04_vscode_index_js.png` | VS Code: `src/index.js` dispatching `fetchTodos()` & `<Provider>` |
| **Portion 5** | `screenshots/05_browser_todos_app.png` | Browser UI: Completed Redux Todos app (`5 items left`, filters & actions) |
