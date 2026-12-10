# Netflix GPT

**A Netflix-style React app with Firebase authentication and Redux state, built as the first stage of a "Netflix GPT" movie-discovery project.**

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![Firebase](https://img.shields.io/badge/Firebase-Auth%20%2B%20Hosting-FFCA28?logo=firebase&logoColor=black)
![Redux Toolkit](https://img.shields.io/badge/Redux%20Toolkit-764ABC?logo=redux&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-3-06B6D4?logo=tailwindcss&logoColor=white)

**Live:** https://netflixgpt-cee91.web.app/ (Firebase Hosting)

> A learning project, currently in progress. The authentication flow, routing and global user state are in place; the movie browsing and GPT-powered search parts of the original idea have not been built yet.

---

## Overview

The app recreates Netflix's sign-in experience on top of Firebase Authentication. Users can sign up or sign in with email and password, the session is kept in sync with a Redux store, and signed-in users are taken to a protected browse page. It is a hands-on exercise in React hooks, form validation, Firebase and Redux Toolkit.

## Features

- **Sign in / sign up** on one form, toggled in place (`useState`), with uncontrolled inputs read via `useRef`
- **Client-side validation** – email format and a strong-password rule (8+ characters with upper and lower case, a number and a special character), with inline error messages
- **Firebase Authentication** – `createUserWithEmailAndPassword` and `signInWithEmailAndPassword`, with Firebase error messages shown to the user
- **Auth state in Redux** – `onAuthStateChanged` dispatches `addUser` / `removeUser` to a Redux Toolkit `userSlice`
- **Routing** – React Router with `/` (login) and `/browse`
- **Netflix-style UI** – hero background, logo and language selector, styled with Tailwind CSS
- **Firebase Hosting** configuration for one-command deploys

## Tech Stack

| Layer | Technology |
|-------|-----------|
| UI | React 18 (Create React App / react-scripts 5) |
| Auth and hosting | Firebase 10 (Authentication, Analytics, Hosting) |
| State | Redux Toolkit, React Redux |
| Routing | React Router 6 |
| Styling | Tailwind CSS 3, PostCSS |

## Project Structure

```
src/
  App.js               Redux Provider and app shell
  components/
    Body.js            Router setup and Firebase auth listener
    Login.js           Sign-in / sign-up form
    Browse.js          Signed-in landing page
    Header.js          Logo and language selector
    Home.js            Netflix-style marketing hero (not yet routed)
    common/Input.js    Reusable input
  utils/
    firebase.js        Firebase initialisation
    appStore.js        Redux store
    userSlice.js       User slice (addUser / removeUser)
    validate.js        Email and password validation
firebase.json          Hosting config (serves the build/ folder)
```

## Getting Started

### Prerequisites

- Node.js 18 or later and npm
- A Firebase project with **Email/Password** sign-in enabled (Firebase console → Authentication → Sign-in method)

### Install and run

```bash
git clone https://github.com/sulthanularief148/netflixgpt-clone.git
cd netflixgpt-clone
npm install
npm start
```

The app opens at http://localhost:3000.

### Use your own Firebase project

The Firebase web configuration lives in `src/utils/firebase.js`. To point the app at your own project, replace the `firebaseConfig` object with the one from Firebase console → Project settings → Your apps, or load it from environment variables such as:

| Variable | Firebase config field |
|----------|----------------------|
| `REACT_APP_FIREBASE_API_KEY` | `apiKey` |
| `REACT_APP_FIREBASE_AUTH_DOMAIN` | `authDomain` |
| `REACT_APP_FIREBASE_PROJECT_ID` | `projectId` |
| `REACT_APP_FIREBASE_STORAGE_BUCKET` | `storageBucket` |
| `REACT_APP_FIREBASE_MESSAGING_SENDER_ID` | `messagingSenderId` |
| `REACT_APP_FIREBASE_APP_ID` | `appId` |
| `REACT_APP_FIREBASE_MEASUREMENT_ID` | `measurementId` |

Also update the project ID in `.firebaserc`.

## Available Scripts

| Command | Description |
|---------|-------------|
| `npm start` | Start the development server |
| `npm run build` | Production build into `build/` |
| `npm test` | Run the CRA test runner (no tests are written yet) |
| `npm run eject` | Eject from Create React App (irreversible) |

## Deployment (Firebase Hosting)

```bash
npm install -g firebase-tools
firebase login
npm run build
firebase deploy
```

`firebase.json` serves the `build/` folder. Run `firebase init` first if you are using a different Firebase project.

---

Built by Sulthanul Arief — WebFarm Technovate (https://webfarmtech.com) · https://arief.pro
