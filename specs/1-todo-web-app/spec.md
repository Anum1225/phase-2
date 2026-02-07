# Frontend Specification

## Overview
A modern, responsive frontend for the Task API Backend, built with Next.js and Tailwind CSS. The application will provide a premium user experience for managing tasks, including authentication and CRUD operations.

## Tech Stack
-   **Framework**: Next.js 15 (App Router)
-   **Styling**: Tailwind CSS
-   **Language**: TypeScript
-   **State Management**: React Context / Hooks
-   **HTTP Client**: Axios or Fetch (with interceptors)
-   **Icons**: Lucide React

## Features
1.  **Authentication**
    -   Login with Email/Password
    -   Signup with Name, Email, Password
    -   JWT Token management (storage, attachment to requests)
    -   Protected routes

2.  **Task Management**
    -   List tasks (with status indicators)
    -   Create new tasks
    -   Edit existing tasks
    -   Delete tasks (with confirmation)

3.  **UI/UX**
    -   Premium aesthetic (modern colors, shadows, transitions)
    -   Responsive design (Mobile/Desktop)
    -   Loading states and error handling

## API Integration
The frontend will consume the existing FastAPI backend at `http://localhost:8000`.
-   Auth: `/api/auth/login`, `/api/auth/signup`
-   Tasks: `/api/users/{user_id}/tasks` (CRUD)

## Directory Structure
-   `src/app`: Pages and Layouts
-   `src/components`: Reusable UI components
-   `src/context`: React Contexts (Auth, etc.)
-   `src/lib`: Utilities (API client, helpers)
-   `src/types`: TypeScript definitions
