<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0B1020,60:3B1F7A,100:8B5CF6&height=190&section=header&text=Task%20Flow&fontSize=42&fontColor=E6EDF7&fontAlignY=38&desc=Modern%20Task%20Management%20App%20%C2%B7%20React%2C%20Vite%20%26%20Shadcn%20UI&descSize=16&descAlignY=58&animation=fadeIn" width="100%" alt="Task Flow"/>

</div>

<div align="center">
<a href="https://methun-21.github.io/Task-Manager/"><img src="https://img.shields.io/badge/Live_Demo-Launch_Task_Flow-00D4FF?style=for-the-badge&logo=githubpages&logoColor=05070D" alt="Live Demo"/></a>
</div>

# Task Flow — Task Management App

A sleek and intuitive task management web application built with **React**, **Vite**, **Tailwind CSS**, and **Shadcn UI** to organize daily tasks, filter progress, and stay focused — with persistent browser storage.

![React](https://img.shields.io/badge/React-Vite-61DAFB?style=flat-square&logo=react&logoColor=black)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-CSS-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white)
![Shadcn UI](https://img.shields.io/badge/UI-Shadcn%20%2F%20Radix-000000?style=flat-square)
![ESLint](https://img.shields.io/badge/Lint-ESLint-4B32C3?style=flat-square&logo=eslint&logoColor=white)

---

## Features

- **Task Creation & Editing:** Add tasks with titles and descriptions, edit details, mark complete, or delete.
- **Progress Tracking:** Dynamic progress circle and summary statistics for completed vs. total tasks.
- **Task Filtering:** Switch cleanly between **Today**, **Completed**, and **All Tasks**.
- **Persistent Storage:** Saves tasks in browser `localStorage` so data persists across sessions.
- **Responsive Design:** Accessible, mobile-friendly layout powered by **Shadcn UI** and **Tailwind CSS**.

---

## Tech Stack

- **UI & Build:** React, Vite, Tailwind CSS, Shadcn UI (Radix UI), Lucide Icons
- **Routing & State:** React Router DOM, TanStack Query
- **Persistence & Quality:** Browser `localStorage`, ESLint

---

## Getting Started

### Prerequisites
- [Node.js](https://nodejs.org/) (LTS recommended) — or Yarn / Bun

### Installation & Run

```bash
# 1. Clone the repository
git clone https://github.com/Methun-21/Task-Manager.git
cd Task-Manager

# 2. Install dependencies
npm install

# 3. Start the development server (http://localhost:5173)
npm run dev

# 4. Lint and build for production
npm run lint
npm run build
```

---

## Project Structure

```text
Task-Manager/
├── public/                 # Static assets
├── src/
│   ├── App.jsx             # Root component & routing
│   ├── main.jsx            # Entry point
│   ├── index.css           # Global styles
│   ├── pages/
│   │   ├── Index.jsx       # Main dashboard page
│   │   └── NotFound.jsx    # 404 page
│   ├── components/
│   │   ├── TaskManager.jsx     # Core task state & UI
│   │   ├── Navigation.jsx      # View filters
│   │   ├── AddTaskForm.jsx     # Task creation form
│   │   ├── TaskItem.jsx        # Individual task row
│   │   ├── ProgressTracker.jsx # Progress circle & stats
│   │   └── ui/                 # Shadcn UI primitives
│   ├── hooks/              # Custom hooks
│   └── lib/                # Utility functions
├── package.json
├── tailwind.config.ts
└── vite.config.ts
```

---

## License

Released under the MIT License. Built by **[Methunraj A](https://github.com/Methun-21)**.
