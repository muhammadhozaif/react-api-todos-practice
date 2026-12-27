# Fetching From API Practice (React Todo App)

A simple React + Vite practice application that fetches and displays todo items from the [JSONPlaceholder](https://jsonplaceholder.typicode.com/todos) API.

---

## Features

- Fetches todo items on mount using `fetch` inside `useEffect`
- Manages fetched state with `useState`
- Renders each todo (`userId`, `id`, `title`, and `completed` status) using a reusable `Card` component styled with CSS Modules

---

## Tech Stack

- **Frontend:** React 19, Vite
- **Styling:** CSS Modules (`Card.module.css`)
- **API:** JSONPlaceholder (`/todos`)

---

## Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/muhammadhozaif/Fetching-from-Api-practice.git
   cd Fetching-from-Api-practice
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Run the development server**
   ```bash
   npm run dev
   ```

4. Open the local Vite URL (usually `http://localhost:5173`) in your browser.
