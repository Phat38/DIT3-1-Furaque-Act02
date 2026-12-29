# MultiHello (Activity 02)

A two-screen Android prototype demonstrating Intent-based navigation and Android Activity lifecycle logging.

## Screenshots
![Screen 1](Activity2/Screen1.jpg)
![Screen 2](Activity2/Screen2.jpg)

## Guide Questions Reflection

### 1. What did you observe about the app lifecycle when switching between screens or minimizing the app?
- **Switching from Screen 1 to Screen 2:** `MainActivity` calls `onPause()`, then `SecondActivity` goes through `onCreate()`, `onStart()`, and `onResume()`. Once `SecondActivity` is visible, `MainActivity` calls `onStop()` (it stays in memory on the back stack rather than being destroyed).
- **Pressing Back from Screen 2 to Screen 1:** `SecondActivity` calls `onPause()`, `MainActivity` calls `onRestart()`, `onStart()`, and `onResume()`, and then `SecondActivity` calls `onStop()` and `onDestroy()`.
- **Minimizing (backgrounding) the app:** The active screen calls `onPause()` followed by `onStop()`. Returning to the app triggers `onRestart()`, `onStart()`, and `onResume()`.
- **Rotating the device:** The current activity is destroyed (`onPause()` → `onStop()` → `onDestroy()`) and recreated (`onCreate()` → `onStart()` → `onResume()`).

### 2. What did you learn about activity management in Android?
I learned that Android manages activities using a **back stack** (Last-In, First-Out). Launching a new activity pushes it onto the stack while pausing and stopping the previous one, and pressing Back pops and destroys the top activity. Understanding lifecycle callbacks is essential for saving UI state across configuration changes (like rotation) and releasing resources when an app moves to the background to prevent memory leaks or battery drain.