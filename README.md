# TP8 React Native Project

A robust React Native application built with **Expo**, featuring a comprehensive set of functionalities including state management, persistent storage, and native device feature integration.

## 🚀 Features

*   **Authentication & Backend**: Integration with **Firebase** (Auth & Firestore) for user management and real-time data.
*   **State Management**: Hybrid approach using **Redux Toolkit** and **Zustand**.
*   **Navigation**: Complex navigation flows using **React Navigation** (Stack, Drawer, and Bottom Tabs).
*   **Local Storage**:
    *   `AsyncStorage` for simple key-value persistence.
    *   `expo-sqlite` for structured offline data storage.
*   **Native Device Features**:
    *   📸 Camera access (`expo-camera`)
    *   📍 Geolocation (`expo-location`)
    *   📒 Contacts access (`expo-contacts`)
    *   🔔 Notifications (`expo-notifications`)

## 🛠 Prerequisites

Ensure you have the following installed:
*   [Node.js](https://nodejs.org/) (LTS version recommended)
*   [Expo Go](https://expo.dev/client) app on your physical device (iOS or Android) or an emulator.

## 📦 Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/elbaroudidouae/TP8-ReactNative.git
    cd TP8-ReactNative
    ```

2.  **Install dependencies:**
    ```bash
    npm install
    ```

## 🏃‍♂️ Running the App

Start the development server:

```bash
npm start
# or
npx expo start
```

*   **Scan the QR code** with the Expo Go app (Android) or Camera app (iOS).
*   Press `a` to open on Android Emulator.
*   Press `w` to open in Web Browser.

## 📁 Project Structure

*   `/screens`: Application screens (Login, Home, Profile, etc.)
*   `/navigation`: Navigation configuration (Stack, Tabs, Drawer)
*   `/context`: React Context API providers (Auth, Theme)
*   `/services`: API and Database services (Firebase, SQLite)
*   `/store`: Redux store and slices
*   `/assets`: Images and static resources

## 📜 Scripts

*   `npm start`: Runs `expo start`
*   `npm run android`: Runs `expo start --android`
*   `npm run ios`: Runs `expo start --ios`
*   `npm run web`: Runs `expo start --web`

## 🤝 Contributing

Contributions are welcome! Please fork the repository and submit a pull request.
