# React Native Recruitment App

A React Native mobile application for a recruitment and staffing platform. This is the candidate-facing app that enables job seekers to browse opportunities, apply, and manage their recruitment journey.

## Project Overview

This app is the candidate-side mobile client for a recruitment and staffing platform. It demonstrates building a B2B recruitment mobile application with Firebase integration, custom typography, and production-ready Android build configuration.

## Key Features

- Candidate-facing recruitment interface
- Job browsing and application flow
- Firebase backend integration
- Custom typography and polished UI
- Production-ready Android build configuration
- Cross-platform (iOS and Android)

## Technology Stack

| Layer | Technology |
|---|---|
| Framework | React Native |
| Language | JavaScript |
| Backend | Firebase |
| Platforms | iOS, Android |
| UI | Custom fonts (Mont Trial) |

## Installation

```bash
git clone https://github.com/Muzammil-Arain/react-native-recruitment-app.git
cd react-native-recruitment-app
npm install
# or
yarn install
```

### iOS

```bash
cd ios && pod install && cd ..
npx react-native run-ios
```

### Android

```bash
npx react-native run-android
```

## Configuration

Place your Firebase configuration file:
- Android: `android/app/google-services.json`
- iOS: `GoogleService-Info.plist` in the iOS project

## Project Structure

```
App.js              Main application entry
android/            Android native project
ios/                iOS native project
Appissues/          Issue tracking notes
```

## Future Improvements

- Add real-time application status tracking
- Add in-app messaging between candidates and recruiters
- Add push notifications for job alerts
- Add resume upload and profile management

## Contact

Built by **Muhammad Muzammil** — Full-Stack & React Native Developer

- LinkedIn: https://linkedin.com/in/muhammad-muzammil-2b9212217
- Upwork: https://www.upwork.com/freelancers/muzammildeveloper
- APPNEXA: Mobile & Software Development Studio

Need a recruitment or staffing app? Let's talk.