# SvelteKit Todo App

A small frontend app built with **SvelteKit**, **TypeScript**, and **Tailwind CSS**.  
It shows basic routing, dynamic routes, and a simple todo list UI.


## Features

- Home, About, and Todo pages
- Dynamic route for todo details (`/todo/:id`)
- Shared layout with navigation
- Tailwind CSS styling
- TypeScript support

## Routes

- `/` → Home
- `/about` → About page
- `/todo` → Todo list
- `/todo/:id` → Todo details (dynamic)

## Project Structure

```

src/
├── app.css
└── routes/
├── +layout.svelte
├── +page.svelte
├── about/+page.svelte
└── todo/
├── +page.svelte
└── [id]/
├── +page.ts
└── +page.svelte

````

## Setup

1. Install dependencies
```bash
npm install
````

2. Run the app

```bash
npm run dev
```

Open `http://localhost:5173`

## Notes

* Todos are stored only in memory (no backend).
* Page refresh will reset the list.
* This project is for learning frontend routing and structure.