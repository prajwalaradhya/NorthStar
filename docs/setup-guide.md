# NorthStar Setup Guide

## Prerequisites

- Windows with WSL2 and Ubuntu 26.04 LTS.
- VS Code with React Native and Expo extensions.
- Android Studio configured for physical device debugging.
- Git and Git Bash.
- Node.js 18+ and npm.
- Expo CLI installed globally.

## Clone the repository

```bash
git clone <repository-url>
cd NorthStar
```

## Install frontend dependencies

```bash
cd frontend
npm install
```

## Run the app on Android device

1. Connect your Android device via USB and enable USB debugging.
2. In the repository root, start the Expo server:

```bash
cd frontend
npx expo start --tunnel
```

3. Open Expo Go on your device and scan the QR code.

## Development recommendations

- Use a physical device instead of an emulator whenever possible.
- Keep other heavyweight tools minimized to preserve RAM.
- Use Git branches for feature work.

## Future backend setup

- The backend will be prepared in `backend/`.
- Java 21 and Maven 3.9.x will be required when backend development begins.

## Notes

- This project begins as an offline-first app; backend sync is a later phase.
- Keep the `main` branch stable and create feature branches under `feature/`.
