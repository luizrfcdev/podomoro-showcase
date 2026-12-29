# Podomoro

A grape-themed Pomodoro timer that helps students stay focused and see how much they studied. The name plays on 포도 (podo), Korean for grape.

**Live demo:** https://play.google.com/store/apps/details?id=com.luizrfcdev.podomoro_bloc

<img src="docs/timer.png" alt="Podomoro timer screen" width="420">

## Features

* Drag the dial to set a session from 5 to 120 minutes
* Create study topics, each with its own color
* See your study history on a heatmap calendar
* Keep a daily streak, and get a long break after 4 focus sessions in a row
* The timer keeps running in the background, with sound and vibration at the end
* Light and dark themes, in English, Portuguese and Korean

## Tech stack

* Flutter + Dart, with BLoC for state management
* Firebase Authentication and Cloud Firestore for accounts and study history
* Hive for settings stored on the device
* Unit, BLoC and widget tests, with GitHub Actions for CI

## Getting started

The source code is private, so there is nothing to clone. To try the app:

1. Install it from [Google Play](https://play.google.com/store/apps/details?id=com.luizrfcdev.podomoro_bloc).
2. Sign in with Google or create an account with your email.
3. Pick a topic, drag the dial and start.

I'm happy to walk through the code in an interview.

## Technical decisions

* Why BLoC: login, timer, topics and settings each have their own state, so each one can be tested alone.
* Why Hive: settings and the current focus count load from the device, without waiting for the network.
* Why a background service: the timer has to keep counting when the app is not on screen.
* Why the timer stores its end time: the remaining time is always calculated from the clock, so it doesn't drift.
* Why a Firestore transaction: a finished session and the daily streak are saved together or not at all.
