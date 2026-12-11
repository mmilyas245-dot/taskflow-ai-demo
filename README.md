# TaskFlow AI

A polished, responsive personal task workspace built with React, TypeScript, Vite, Tailwind CSS, Lucide, and Recharts. TaskFlow keeps task data in your browser, so the app works without an account, backend, paid API, or API key. The “AI” name is branding only; this demo does not claim to provide AI features.

**Live demo:** [taskflow-ai-demo-six.vercel.app](https://taskflow-ai-demo-six.vercel.app)

## Features

- At-a-glance dashboard with task counts, completion progress, and weekly activity chart
- The dashboard labels its weekly chart as sample activity; task counts and progress reflect your saved tasks
- Create and edit tasks with project, priority, and due-date fields; delete with confirmation
- Mark tasks complete and see progress update immediately
- Search by task title or project, and filter by status, priority, or project
- Light and dark themes, remembered between visits
- Responsive sidebar and layouts for desktop, tablet, and mobile
- Tasks and preferences persist in browser `localStorage`
- Empty states, confirmation toasts, and reduced-motion support

## Getting started

Requirements: Node.js 20.19+ or 22.12+ and npm.

```bash
npm install
npm run dev
```

Open the local URL printed by Vite. To create and preview a production build:

```bash
npm run build
npm run preview
```

## Data and privacy

Tasks and theme preference are stored locally in the current browser under `taskflow-tasks` and `taskflow-theme`. Clearing site data removes them. There is no server sync.

## Screenshots

Screenshots will be added after the hosted dashboard is available.

## License

MIT

