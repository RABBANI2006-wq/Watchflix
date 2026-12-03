# Watchflix

A Netflix-style streaming app built with React, Firebase and styled-components.

## Stack

- React 18 with Vite
- React Router v6 (protected routes and redirect routes)
- Firebase Authentication (email and password)
- Firebase Firestore (series and films)
- styled-components v6
- Custom hooks and Context
- Fuse.js for search
- Vitest and React Testing Library

## Pages

| Route | Page | Access |
|-------|------|--------|
| / | Home | Public (redirects to /browse when signed in) |
| /signin | Sign in | Public (redirects to /browse when signed in) |
| /signup | Sign up | Public (redirects to /browse when signed in) |
| /browse | Browse | Protected (redirects to /signin when signed out) |

## Architecture

- `hooks/use-auth-listener.js` listens to Firebase auth state with `onAuthStateChanged` and exposes `user` and `refreshUser`.
- `hooks/use-content.js` reads a Firestore collection (`series` or `films`) and returns it.
- `context/firebase.jsx` provides `auth` and `db`. `context/auth.jsx` provides the current user.
- `helpers/routes.jsx` contains `IsUserRedirect` and `ProtectedRoute`.
- `utils/selection-filter.js` groups Firestore documents into genre rows.

### Compound components

Every presentational component in `src/components` uses the compound component pattern, where sub-components are attached to the parent and share state through context when needed.

| Component | Sub-components |
|-----------|----------------|
| Accordion | Title, Frame, Item, Header, Body |
| Card | Group, Title, SubTitle, Text, Entities, Meta, Item, Image, Feature |
| Feature | Title, SubTitle |
| Footer | Title, Row, Column, Link, Text, Break |
| Form | Error, Base, Title, Text, TextSmall, Link, Input, Submit |
| Header | Frame, Group, Logo, ButtonLink, Feature, FeatureCallOut, Text, TextLink, PlayButton, Search, Profile, Picture, Dropdown |
| Jumbotron | Container, Pane, Title, SubTitle, Image |
| Loading | ReleaseBody |
| OptForm | Input, Button, Text, Break |
| Player | Video, Button |
| Profiles | Title, List, User, Picture, Name |

Containers in `src/containers` compose these components with data and behavior. The components themselves stay simple, which makes them easy to test (see `src/__tests__`).

## Setup

### 1. Firebase project

1. Create a project at https://console.firebase.google.com
2. Add a Web app and copy the config values.
3. Authentication: open Sign-in method and enable Email/Password.
4. Firestore Database: create a database.

### 2. Environment variables

    cp .env.example .env

On Windows use `copy .env.example .env`. Fill in the six `VITE_FIREBASE_*` values.

### 3. Firestore rules

For the first run (seeding needs write access), use:

    rules_version = '2';
    service cloud.firestore {
      match /databases/{database}/documents {
        match /{collection}/{doc} {
          allow read, write: if request.auth != null
            && collection in ['series', 'films'];
        }
      }
    }

After seeding, change `allow read, write` to `allow read` so users cannot modify the catalog.

### 4. Install and run

    npm install
    npm run dev

Open http://localhost:5173

### 5. Seed the catalog

1. Set `VITE_SEED=true` in `.env` and restart the dev server.
2. Sign up with a new account. The first time you are signed in, the `series` and `films` collections are filled with sample titles. Existing collections are never overwritten.
3. Set `VITE_SEED=false` again.

The catalog lives in `src/fixtures/catalog.js`.

## Scripts

| Command | Purpose |
|---------|---------|
| npm run dev | Start the dev server |
| npm run build | Production build |
| npm run preview | Preview the production build |
| npm test | Run the tests |

## Notes

- Posters and backgrounds are placeholder images from picsum.photos, generated from each title's slug. Replace the helpers in `src/utils/images.js` to use your own images.
- The player uses a public sample video. Replace `sampleVideo` in `src/utils/images.js` with your own source.
- Profile avatars are colored tiles with the user's initial. The avatar number is stored in the Firebase user `photoURL` field.
- Watchflix is a demo project and is not affiliated with any streaming service.
