# ClubSync - Club Management System

ClubSync is a comprehensive web application designed to streamline the management of university clubs, organizations, and student groups. It provides tools for member management, event planning, attendance tracking, and financial oversight.

## Features

*   **Dashboard:** Real-time overview of club statistics, upcoming events, and recent activities.
*   **Member Management:** CRUD operations for members, role assignment, and search functionality.
*   **Event Management:** Create and manage events, track attendance, and view analytics.
*   **Authentication:** Secure user authentication via Supabase (Email/Password).
*   **PWA Support:** Installable on mobile and desktop devices with offline caching capabilities.
*   **Responsive Design:** Fully optimized for mobile, tablet, and desktop views.
*   **Real-time Updates:** Instant data synchronization across devices using Supabase Realtime.

## Tech Stack

*   **Frontend:** React (Vite), Tailwind CSS, Headless UI / Heroicons.
*   **Backend:** Supabase (PostgreSQL, Auth, Realtime, Storage).
*   **Routing:** React Router v6.
*   **State Management:** React Context API.

## Prerequisites

*   Node.js (v16 or higher)
*   npm or yarn
*   Supabase Account

## Setup Instructions

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/yourusername/clubsync.git
    cd clubsync
    ```

2.  **Install dependencies:**
    ```bash
    npm install
    ```

3.  **Environment Configuration:**
    Create a `.env` file in the root directory based on `.env.example`:
    ```env
    VITE_SUPABASE_URL=your_supabase_project_url
    VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
    ```

4.  **Database Setup:**
    *   Go to your Supabase project dashboard -> SQL Editor.
    *   Run the script found in `supabase/schema_final.sql`.
    *   This will create all necessary tables (Profiles, Clubs, Members, Events, Attendance) and set up Row Level Security (RLS) policies.

5.  **Run Development Server:**
    ```bash
    npm run dev
    ```
    Open [http://localhost:5173](http://localhost:5173) in your browser.

## Building for Production

To create a production build:

```bash
npm run build
```

The output will be in the `dist` folder, ready to be deployed to static hosting providers like Vercel, Netlify, or GitHub Pages.

## PWA Features

ClubSync is a Progressive Web App.
*   **Manifest:** Configured in `public/manifest.json`.
*   **Service Worker:** Caching strategy implemented in `public/sw.js` for offline access to static assets.

## Security

*   **RLS:** Row Level Security is enabled on all tables.
*   **Authentication:** Managed via Supabase Auth.
*   **Protection:** Protected routes ensure only authenticated users can access sensitive pages.

## License

MIT
