# User Role Management - Web

Angular frontend client for the [`user-role-management-api`](https://github.com/lyritzis286/user-role-management-api) backend (Node.js/TypeScript). The project started as a step-by-step Angular learning app (see the `stepX-...` components) and evolved to cover authentication, Google login, JWT-based sessions, and role-based access (e.g. admin-only screens).

## Tech stack

- **Angular 22** (standalone components, signals)
- **Angular Material** & **Bootstrap 5** for UI
- **RxJS**
- **jwt-decode** for decoding the JWT access token
- **Vitest** for unit tests

## Prerequisites

- Node.js (compatible with Angular CLI 22)
- npm `11.x`
- The backend [`user-role-management-api`](https://github.com/lyritzis286/user-role-management-api) running locally (default: `http://localhost:3003`)

## Installation

```bash
npm install
```

## Environment configuration

The API URL is set in the environment files:

```ts
// src/environments/environment.development.ts
export const environment = {
  apiUrl: 'http://localhost:3003',
};
```

Update `apiUrl` to point at your backend.

## Running (development server)

```bash
npm start
```

The app will be available at `http://localhost:4200/`. It automatically reloads on any source file change.

## Build

```bash
npm run build
```

Build artifacts are stored in the `dist/` directory.

## Tests

```bash
npm test
```

Runs the unit tests with Vitest.

## Deploy (GitHub Pages)

```bash
npm run gitdeploy
```

## Project structure

```
src/app/
├── components/         # Angular learning steps + application screens
│   ├── step13-user-login/       # Email/password login form
│   ├── step14-google-login/     # Google OAuth login
│   ├── step15-create-user/      # Create user (admin only)
│   └── restricted-content-example/  # Example route protected by a guard
└── shared/
    ├── guards/          # auth.guard, has-admin-role.guard
    ├── interfaces/      # User, Role, Google user, etc.
    └── services/        # UserService, GoogleService, auth interceptor
```

## Authentication & Authorization

- After login, the backend returns a JWT `access_token`, which is stored in `localStorage`.
- The user's role/permissions are derived by decoding the token (`jwt-decode`).
- `authGuardGuard` protects routes that require a logged-in user.
- `hasAdminRoleGuard` protects routes that require the `ADMIN` role (e.g. creating a user).
- An HTTP interceptor (`auth-interceptor`) attaches the token to requests sent to the API.

## Related repos

- Backend API: [`user-role-management-api`](https://github.com/lyritzis286/user-role-management-api)
