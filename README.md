# ZenStep

ZenStep is a mobile wellness app built with Expo and React Native. It helps users track daily movement with a configurable step goal, view progress toward that goal, and log a simple daily mood.

The app includes onboarding, a Today screen, historical activity and mood entries, and settings for changing the step goal, switching themes, and clearing saved history. Step data is read from the device pedometer through `expo-sensors`, while user preferences and history are stored locally with AsyncStorage.

## Features

- Daily step count and circular goal progress
- Mood logging for happy, neutral, or sad days
- History view for previous step and mood records
- Custom step goals
- Light and dark theme support
- Local data management

## Tech Stack

- Expo
- React Native
- TypeScript
- Expo Router
- AsyncStorage
- Expo Sensors

## Getting Started

```bash
npm install
npm start
```

Then open the app in Expo Go, an iOS simulator, or an Android emulator.

## Screenshots

<p>
  <img src="./assets/images/img1.PNG" alt="ZenStep screenshot 1" width="22%" />
  <img src="./assets/images/img2.PNG" alt="ZenStep screenshot 2" width="22%" />
  <img src="./assets/images/img3.PNG" alt="ZenStep screenshot 3" width="22%" />
  <img src="./assets/images/img4.PNG" alt="ZenStep screenshot 4" width="22%" />
</p>
