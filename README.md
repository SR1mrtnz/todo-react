# To-Do List in React — Laboratorio 10.1 (pag. 356-357)

**Non è HTML, è React.** Questo progetto è scritto in JavaScript + JSX con i componenti
React, creato con `npm create vite@latest todo-react` (framework: React, linguaggio: JavaScript).
Non c'è nessun task scritto a mano nell'HTML: l'unica cosa che fa `index.html` è contenere
il `<div id="root">` vuoto, dentro il quale React disegna tutta l'app.

## I componenti

```
App.jsx                  ← lo stato: l'array di tasks vive SOLO qui
├── TodoInput.jsx        ← il form per aggiungere un task
└── TodoList.jsx         ← la lista dei task
    └── TodoItem.jsx     ← il singolo task (barrato se completato, × per eliminarlo)
```

| File | Cosa contiene |
| --- | --- |
| `src/main.jsx` | punto di ingresso: monta `<App />` dentro `#root` |
| `src/App.jsx` | **stato** con `useState` (array di tasks) + le 3 funzioni che lo modificano: `aggiungiTask`, `toggleTask`, `eliminaTask` + salvataggio in `localStorage` |
| `src/components/TodoInput.jsx` | input controllato (`value` + `onChange`); alla submit chiama `onAggiungi(testo)` |
| `src/components/TodoList.jsx` | riceve `tasks` come prop e fa `.map()` → un `<TodoItem>` per ogni task |
| `src/components/TodoItem.jsx` | riceve il singolo `task`; click sul titolo → `onToggle(task.id)`, click su × → `onElimina(task.id)` |

## Come scorrono i dati

- **verso il basso**: i dati passano dai padri ai figli tramite le **props**
  (`tasks`, `task`, `onToggle`, `onElimina`, `onAggiungi`)
- **verso l'alto**: i figli non modificano mai lo stato altrui, chiamano le
  **funzioni callback** ricevute come props, e così è `App` a cambiare lo stato

## Persistenza

Ogni modifica chiama `localStorage.setItem("todo-tasks", ...)`; all'avvio lo stato
iniziale di `useState` viene letto con `localStorage.getItem("todo-tasks")`.
Chiudi e riapri la pagina: i task restano.

## Come eseguirlo

```bash
npm install     # scarica react, react-dom, vite (una volta sola)
npm run dev     # avvia il server di sviluppo → apri l'URL che stampa
npm run build   # versione di produzione in dist/
```

Dipendenze da `package.json`: `react` e `react-dom` (runtime), `vite` e `@vitejs/plugin-react` (dev).
