# 🗳️ Team Voting App (React Native & Firebase)

A mobile voting app built with **React Native**, **React Navigation**, **Expo AV**, and **Firebase Realtime Database**. Users view the team banner, tap **Team A** or **Team B** to submit a vote, and trigger sound playback via `expo-av`.

## 📱 App Structure
* **Navigation (`App.js`):** Sets up a switch navigator (`createSwitchNavigator` and `createAppContainer`) routing to `HomeScreen`.
* **Header (`AppHeader.js`):** Displays a dark blue banner titled **Team Voting App**.
* **Voting & Audio (`HomeScreen.js`):** Renders `TeamImage.png`, **Team A** and **Team B** buttons, `playSound()` using `Audio.Sound.createAsync`, and database updates via `db.ref('/').update(...)`.

## 💡 What I Practiced
* Structuring React Native apps with screen and component modules (`screens/HomeScreen.js` and `components/AppHeader.js`).
* Connecting a mobile app to Firebase Realtime Database (`db.ref('/').update(...)`) and playing audio with `expo-av`.
* Styling buttons, containers, and typography with `StyleSheet`.

## 🚀 How to Run Locally
1. Clone the repository:
   ```bash
   git clone [https://github.com/Anushreya-Satish/Team-Voting.git](https://github.com/Anushreya-Satish/Team-Voting.git)
2. Add your Firebase configuration in config.js, install dependencies, and start the app:
   ```bash
   npm install
   npx expo start
