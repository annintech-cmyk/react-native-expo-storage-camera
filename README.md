# 📱 React Native Expo: Storage, Camera and API Demo

A React Native app built with **Expo Router** and **TypeScript** that tries out the main ways a mobile app stores data, uses the camera and talks to an API.

![React Native](https://img.shields.io/badge/React%20Native-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Expo](https://img.shields.io/badge/Expo-000020?style=flat-square&logo=expo&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React Query](https://img.shields.io/badge/React%20Query-FF4154?style=flat-square&logo=reactquery&logoColor=white)

## ✨ Features

| Screen | What it does |
|---|---|
| Splash + Login | Saves and restores credentials with **Expo SecureStore** |
| Todo | Saves the same list four ways: **AsyncStorage**, **SecureStore**, **SQLite** and **file system** |
| Accounts | Fetches and creates users with **React Query** + **Axios** (loading and error states) |
| Resource | Takes a photo with **expo-camera** or picks one from the gallery with **expo-image-picker** |

Bottom-tab navigation, light/dark themed components and haptic tab feedback are included.

## 📁 Project structure

```
app/
├── splashscreen.tsx  _layout.tsx  modal.tsx
└── screens/
    ├── login/login.tsx
    └── (tabs)/index.tsx  todo.tsx  accounts.tsx  accountsservices.ts  resource.tsx
components/  constants/  hooks/
```

## 🚀 Run it

```bash
npm install
npx expo start      # then press a (Android), i (iOS) or scan with Expo Go
```

> This is a learning project. In a real app, store a token rather than the password.
