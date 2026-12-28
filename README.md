# DayGrid — Daily Schedule App

A lightweight, mobile-first Progressive Web App (PWA) combining **Google Calendar**, **Google Keep**, and **Google Tasks** into one minimal daily planner.

**Live App:** https://tasnimul-islam-rahib.github.io/daily-scheduler/

## Features
- **Month Calendar View (Calendar style):** Full-month grid showing total scheduled time (e.g., `2h 30m`) and color-coded task dots for each date.
- **Notes & Instructions (Keep style):** Color-coded task cards with built-in "How to do / Notes" fields.
- **Tasks & Sub-branches (Tasks style):** Circular completion checkboxes, nested subtasks with optional time/notes, and completion counters.
- **Early Reminders:** Configurable alerts (0, 5, 10, 15, 30, or 60 minutes before start time) plus a built-in **Export Alarm (.ics)** button to add tasks straight into Google Calendar for closed-app Android alarms.
- **Backup & Restore:** Export and import your schedule as a `.json` file anytime.
- **Dark Mode & Offline Support:** Installs on Android and loads offline via Service Worker.

## Install on Android
1. Open the live link above in **Google Chrome** on your phone.
2. Tap the **⋮** menu (top right) → **Install app** (or **Add to Home screen**).
3. Launch **DayGrid** from your home screen and tap the **🔔** icon to allow notifications.

## Privacy & Data Storage
All tasks, notes, and subtasks are stored **locally on your device** (`localStorage`). No data is sent to any external server, and nothing personal is stored in this repository.

## Project Structure
```text
daily-scheduler/
├── index.html      # Full app UI, logic, calendar, tasks, subtasks & alerts
├── manifest.json   # PWA configuration for Android installation
├── sw.js           # Service worker for offline caching & notifications
├── icon.svg        # App icon
└── README.md       # Project documentation
