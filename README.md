# Fit4All

Fit4All is a mobile app project (Expo / React Native) for tracking meals, calories, and workouts.

This folder contains the actual app in the `Fit4All/` subdirectory (the repository root is just a wrapper).

## Features (project scope)
- Meal/calorie tracking
- Workout tracking
- Progress/overview screens
- Local storage using AsyncStorage

## Tech stack
- Expo (SDK 51)
- React Native
- Expo Router
- TypeScript

## Project location
The Expo app is here:
```text
fit4all/
└── Fit4All/   # actual Expo project (package.json, app/, assets/, etc.)
```

## How to run
1. Install Node.js (LTS recommended).
2. Open a terminal in `Fit4All/` (the inner app folder).
3. Install dependencies and start Expo:

```bash
npm install
npx expo start
```

Then open the app using:
- Expo Go
- Android emulator
- iOS simulator (macOS)
- development build

## Notes
- This is an older Expo SDK 51 project; use a compatible Node/Expo environment if you run into tooling issues.
- I did not upgrade dependencies (per request) - only documentation/structure cleanup.
