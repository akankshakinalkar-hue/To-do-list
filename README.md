# My Tasks

A cozy, pastel productivity dashboard, to-do list, weekly planner, interactive calendar, and goals tracker built with React, TypeScript, and Tailwind CSS.

## Features

- **Dashboard Overview**:
  - **Daily Note**: Rotating positive quotes paired with persistent daily personal notes (`Note for today`).
  - **Theme Cover Image**: Clean rounded dashboard image banner customizable from **Settings**.
  - **Progress Metrics**: Live totals for scheduled, pending/active, completed, and completion-rate progress.
- **Interactive Calendar**:
  - Dedicated monthly **Calendar** view positioned right under **Dashboard** in the sidebar.
  - **Day Topic & Soft Pastel Colors**: Color-code any calendar day for *Exam*, *Event*, *Reminder*, *Personal*, or *Anything* using an 8-color soft pastel palette (`Soft Lavender`, `Dusty Rose`, `Soft Peach`, `Warm Buttercream`, `Meadow Sage`, `Powder Blue`, `Soft Mint`, `Blush Coral`).
  - **Calendar Notes & Inline Tasks**: Full calendar notes and task titles wrap cleanly inside each day cell alongside a detailed selected-day agenda panel.
- **To-Do List & Weekly Planner**:
  - Full CRUD for tasks with due dates, categories, priorities (`High`, `Medium`, `Low`), status tracking (`Pending`, `In Progress`, `Completed`), search, and timeframe/status/priority filters.
  - 7-day **Weekly Planner** with per-day completion progress bars, today highlight, and week reset option.
  - Live due-soon and overdue reminders bell in the header.
- **Monthly & Yearly Goals**:
  - Create, track, increment/decrement, edit, and delete monthly and yearly progress goals.
- **Personalization & Settings**:
  - **Your Name**: Customize the welcome greeting with your name.
  - **4 Pastel Themes**: Switch seamlessly between *Warm Linen*, *Meadow Sage*, *Dusty Rose*, and *Soft Apricot*.
  - **Custom Theme Image**: Upload an image or GIF from your device (or paste a URL), adjust image fit/crop focus, or pick from included preset artwork.
- **Cozy Details**:
  - Animated coffee cup, strawberry, and cat mascots that react to task completions, plus a bright gold star cursor.
  - All data (tasks, goals, daily notes, calendar highlights, custom cover, name, and theme) persists locally in `localStorage`.

## Tech Stack

- **Framework**: React 19 + TypeScript + Vite
- **Styling**: Tailwind CSS v4 (`@tailwindcss/vite`)
- **Icons & Motion**: `lucide-react`, `motion`
- **Fonts**: DM Sans

## Getting Started

### Prerequisites

- Node.js 20+ and npm

### Installation & Local Development

```bash
npm install
npm run dev
```

The development server runs at `http://localhost:3000`.

### Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start Vite dev server on port `3000` |
| `npm run build` | Build production bundle into `dist/` |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run TypeScript type checking (`tsc --noEmit`) |

## Project Structure

```text
├── index.html
├── metadata.json
├── package.json
├── public/                     # Static assets & mascot images
├── src/
│   ├── App.tsx                 # Main application shell and state coordination
│   ├── index.css               # Theme variables, star cursor, and mascot animations
│   ├── themes.ts               # Pastel theme definitions (ivory, sage, rose, peach)
│   ├── types.ts                # Shared TypeScript interfaces
│   ├── assets/images/          # Preset theme banner illustrations
│   ├── components/
│   │   ├── CalendarWidget.tsx  # Compact & monthly task calendar widget
│   │   ├── ConfirmDialog.tsx   # Delete/reset confirmation modal
│   │   ├── DailyQuoteNote.tsx  # Daily positive quotes & personal notes
│   │   ├── FullCalendarPage.tsx# Dedicated calendar with soft color coding & day notes
│   │   ├── GoalModal.tsx       # Create/edit goal modal
│   │   ├── GoalsSection.tsx    # Monthly & yearly goals tracker
│   │   ├── Header.tsx          # Greeting, search, reminders, theme switcher
│   │   ├── Mascots.tsx         # Animated coffee, strawberry, and cat mascots
│   │   ├── SettingsPage.tsx    # Name, pastel palette, and theme cover image uploader
│   │   ├── Sidebar.tsx         # Navigation sidebar & Today's Focus card
│   │   ├── TaskCard.tsx        # Task row card with status toggle & actions
│   │   ├── TaskDetailModal.tsx # Task details view
│   │   ├── TaskModal.tsx       # Create/edit task modal
│   │   ├── ThemeBannerCard.tsx # Dashboard top theme image frame
│   │   └── WeeklyPlanner.tsx   # 7-day planner grid
│   └── utils/
│       ├── bannerStorage.ts    # Custom banner & user name persistence
│       ├── dateUtils.ts        # Local YYYY-MM-DD & calendar helpers
│       └── storage.ts          # Tasks, goals, and theme persistence
└── vite.config.ts
```
