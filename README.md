# Equitask Frontend Prototype

Equitask is a fair-workload collaboration platform designed to solve the "freeloader problem" in student group assignments. It features a fully functional mock UI with complex state management, democratic story-point voting, and algorithmic task assignment recommendations.

**Note:** This is a strictly visual and state-driven prototype. It uses `localStorage` for persisting changes during a browser session but has no backend database (like Supabase or Firebase).

## Key Features

- **Democratic Story Point Voting**: Team members vote on task difficulty (using Fibonacci points). Disagreements are automatically flagged for discussion.
- **Kanban Scrum Board**: Drag-and-drop or click-based status management for tasks.
- **Fair Assignment Engine**: Recommends the optimal team member for a task based on current workload, past completion rates, and approaching deadlines.
- **Fairness Score**: A transparent, global metric grading the health and equity of the team's workload distribution.
- **Detailed Analytics**: Member overview pages and burndown/voting consensus charts powered by Recharts.

## Tech Stack

- React 18
- TypeScript
- Vite
- Tailwind CSS (with arbitrary value and thematic `hsl` variables)
- React Router (DOM)
- Recharts (for analytics and dashboards)
- Lucide React (for iconography)

## Setup Instructions

Once you've cloned the repository, setting up the project is simple:

1. **Install Dependencies**
   Run the following command to install all necessary packages:
   ```bash
   npm install
   ```

2. **Start the Development Server**
   Start the Vite local development server:
   ```bash
   npm run dev
   ```
   The application will be accessible at `http://localhost:5173`.

## Demo Data and Resetting State

Upon first load, Equitask seeds `localStorage` with a realistic mock team (Moin, Peter, James, Jaret) and 12 predefined tasks in various statuses (Backlog, To Do, In Progress, Review, Done). 

If you want to clear your changes and start over:
1. Navigate to the **Settings** page via the sidebar.
2. Under "Prototype Data Control", click **Reset All Demo Data**.
3. The page will reload and restore the original seeded state.

## Project Structure

- `/src/components` - Reusable UI, Layout, Dashboard, and Scrum specific components.
- `/src/context` - React Context (`EquitaskContext.tsx`) managing global state and `localStorage` syncing.
- `/src/data` - The raw seeded mock data used on first load.
- `/src/lib` - Utility logic, notably `voting.ts` containing the core algorithms for averages and disagreement weighting.
- `/src/pages` - The root views corresponding to application routes.
