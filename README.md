# Task Manager

A simple web app for adding tasks and keeping track of what's done.

**Live demo:** https://task-manager-eta-fawn.vercel.app/

## Features

- Add, complete and delete tasks
- Filter tasks by All, Active or Completed
- Switch between light and dark mode
- Tasks stay saved after a page refresh

## Tech Stack

- React 19
- TypeScript
- Vite
- Tailwind CSS 4
- Browser Local Storage

## Getting Started

You need Node.js 20.19+ or 22.12+ and npm.

```bash
git clone https://github.com/Stephanie-17/Task-Manager.git
cd Task-Manager
npm install
npm run dev
```

Then open the local address shown in your terminal (usually http://localhost:5173).

No environment variables or API keys are needed.

## Project Structure

```
src/
├── components/
│   ├── NavBar.tsx         # Title and theme toggle
│   ├── TaskInput.tsx      # Form for adding a task
│   ├── FilterButtons.tsx  # All, Active and Completed filters
│   ├── TaskList.tsx       # List of tasks and empty state
│   └── Task.tsx           # A single task: complete or delete
├── utils/
│   └── localStorage.ts    # Read and write saved tasks
├── types.ts               # Task type
├── App.tsx                # Task state and saving
└── main.tsx               # Entry point
```

## How It Works

The task list lives in `App.tsx`. It is loaded from Local Storage when the app opens and saved again whenever it changes. Filtering only changes which tasks are shown, so nothing is removed.

## Limitations

- Tasks are stored in one browser and don't sync across devices
- The light or dark choice resets on refresh

## Author

Stephanie ([@Stephanie-17](https://github.com/Stephanie-17))
