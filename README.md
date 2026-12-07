# User Role Management - Web

Angular frontend client για το [`user-role-management-api`](https://github.com/lyritzis286/user-role-management-api) backend (Node.js/TypeScript). Το project ξεκίνησε ως βήμα-βήμα εκπαιδευτική εφαρμογή Angular (δείτε τα components `stepX-...`) και εξελίχθηκε ώστε να καλύπτει authentication, Google login, JWT-based session και role-based πρόσβαση (π.χ. admin-only οθόνες).

## Τεχνολογίες

- **Angular 22** (standalone components, signals)
- **Angular Material** & **Bootstrap 5** για UI
- **RxJS**
- **jwt-decode** για αποκωδικοποίηση JWT access token
- **Vitest** για unit tests

## Προαπαιτούμενα

- Node.js (συμβατό με Angular CLI 22)
- npm `11.x`
- Το backend [`user-role-management-api`](https://github.com/lyritzis286/user-role-management-api) να τρέχει τοπικά (default: `http://localhost:3003`)

## Εγκατάσταση

```bash
npm install
```

## Ρύθμιση περιβάλλοντος

Το API URL ορίζεται στα environment files:

```ts
// src/environments/environment.development.ts
export const environment = {
  apiUrl: 'http://localhost:3003',
};
```

Προσαρμόστε το `apiUrl` ώστε να δείχνει στο backend σας.

## Εκτέλεση (development server)

```bash
npm start
```

Η εφαρμογή θα είναι διαθέσιμη στο `http://localhost:4200/`. Θα γίνεται αυτόματο reload σε κάθε αλλαγή πηγαίου κώδικα.

## Build

```bash
npm run build
```

Τα παραγόμενα αρχεία αποθηκεύονται στον φάκελο `dist/`.

## Tests

```bash
npm test
```

Εκτελεί τα unit tests με το Vitest.

## Deploy (GitHub Pages)

```bash
npm run gitdeploy
```

## Δομή project

```
src/app/
├── components/         # Βήματα εκμάθησης Angular + οθόνες της εφαρμογής
│   ├── step13-user-login/       # Login φόρμα (email/password)
│   ├── step14-google-login/     # Google OAuth login
│   ├── step15-create-user/      # Δημιουργία χρήστη (admin only)
│   └── restricted-content-example/  # Παράδειγμα route με guard
└── shared/
    ├── guards/          # auth.guard, has-admin-role.guard
    ├── interfaces/      # User, Role, Google user κ.ά.
    └── services/        # UserService, GoogleService, auth interceptor
```

## Authentication & Authorization

- Μετά το login, το backend επιστρέφει JWT `access_token`, το οποίο αποθηκεύεται στο `localStorage`.
- Ο ρόλος/τα δικαιώματα του χρήστη προκύπτουν από αποκωδικοποίηση του token (`jwt-decode`).
- Το `authGuardGuard` προστατεύει routes που απαιτούν συνδεδεμένο χρήστη.
- Το `hasAdminRoleGuard` προστατεύει routes που απαιτούν ρόλο `ADMIN` (π.χ. δημιουργία χρήστη).
- Ένα HTTP interceptor (`auth-interceptor`) επισυνάπτει το token στα αιτήματα προς το API.

## Σχετικά repos

- Backend API: [`user-role-management-api`](https://github.com/lyritzis286/user-role-management-api)
