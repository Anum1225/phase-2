# Frontend Implementation Plan

## Architecture
-   **Client-Side Rendering (CSR)**: Primarily for dashboard and interactive elements.
-   **App Router**: Leveraging Next.js 15 routing capabilities.
-   **Auth**: Custom hook `useAuth` wrapping `AuthContext` to manage `accessToken` and user profile.

## Components Strategy
-   **Atomic Design**: Small reusable atoms (Button, Input) -> Molecules (TaskCard, LoginForm) -> Organisms (TaskDashboard) -> Templates/Pages.
-   **Tailwind UI**: Custom implementation inspired by premium UI kits.

## Data Fetching
-   Centralized API client in `src/lib/api.ts`.
-   Interceptors to automatically attach `Authorization: Bearer <token>` header.
-   Global error handling (e.g., redirect to login on 401).

## Routing
-   `/`: Landing page (redirect to /dashboard if logged in, else login).
-   `/login`: Login page.
-   `/signup`: Signup page.
-   `/dashboard`: Main task management interface (Protected).
