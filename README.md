# Notion Clone - TypeScript

This repository contains a Notion-like application built with React and TypeScript. It allows users to create, organize, and manage notes in a hierarchical tree structure, complete with authentication and storage powered by Supabase.

## Features

-   **Authentication:** Secure user sign-up and login.
-   **Note Management:** Create, update, and delete notes and pages.
-   **Hierarchical Organization:** Arrange notes in a nested, tree-like sidebar.
-   **Drag & Drop:** Easily reorder notes using DndKit.
-   **Customization:** Change page titles and cover images.
-   **Image Handling:** Upload, update, and delete images associated with notes.

## Tech Stack

-   **Framework:** [React](https://react.dev/)
-   **Language:** [TypeScript](https://www.typescriptlang.org/)
-   **Build Tool:** [Vite](https://vitejs.dev/)
-   **Backend-as-a-Service:** [Supabase](https://supabase.com/) (Database, Authentication, Storage)
-   **Routing:** [React Router](https://reactrouter.com/)
-   **Drag & Drop:** [DndKit](https://dndkit.com/)
-   **Styling:** [CSS Modules](https://github.com/css-modules/css-modules)
-   **Hosting:** [Netlify](https://www.netlify.com/)

## Getting Started

Follow these instructions to set up and run the project locally.

### Prerequisites

-   Node.js (v18 or higher)
-   A free [Supabase](https://supabase.com/) account

### Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/atul-jee/notion-clone-typescript.git
    cd notion-clone-typescript
    ```

2.  **Install dependencies:**
    ```bash
    npm install
    ```

3.  **Set up Supabase:**
    -   Create a new project on your Supabase dashboard.
    -   Navigate to **Project Settings** > **API**.
    -   Find your **Project URL** and `anon` **public API Key**.

4.  **Configure Environment Variables:**
    -   Create a new file named `.env.local` in the root of the project.
    -   Add your Supabase credentials to this file:
        ```env
        VITE_SUPABASE_URL="YOUR_SUPABASE_PROJECT_URL"
        VITE_SUPABASE_API_KEY="YOUR_SUPABASE_ANON_PUBLIC_KEY"
        ```

5.  **Run the development server:**
    ```bash
    npm run dev
    ```
    The application will be running at `http://localhost:5173`.

## Available Scripts

This project includes several scripts to help with development:

-   `npm run dev`: Starts the Vite development server with Hot Module Replacement.
-   `npm run build`: Compiles TypeScript and builds the application for production.
-   `npm run lint`: Lints the source code using ESLint to enforce code quality.
-   `npm run preview`: Serves the production build locally to preview the final app.
-   `npm run supabase:start`: Starts the local Supabase instance (requires Supabase CLI).
-   `npm run supabase:init`: Initializes Supabase configuration in the project (requires Supabase CLI).
