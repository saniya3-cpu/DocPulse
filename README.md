# DocPulse – Smart Virtual Care Gateway

A healthcare web app where patients can book doctors, chat with an AI health assistant, join video consultations and manage reminders, with separate dashboards for patients and doctors.

**Live demo:** https://saniya3-cpu.github.io/docpulse/

## Features

- **Appointment booking:** choose a specialty, doctor, date (30-day calendar) and time, in clinic or by video
- **AI health assistant:** describes symptoms and suggests the right specialist, powered by Ollama (`qwen3:4b`)
- **Voice assistant:** speak your questions or commands (Chrome and Edge), with spoken replies in English, Hindi and Kannada
- **Video consultation:** call screen with timer, mic and camera controls and in-call chat (demo interface)
- **Reminders and notifications:** medicine and visit reminders, plus a notification centre with unread counter
- **My appointments:** view, join or cancel upcoming visits
- **Patient and doctor dashboards:** charts, schedules, and appointment requests the doctor can accept or decline
- **Location search:** pick a city (including Bidar) or use your location, with nearest-first sorting, a clinic map and a Google Maps link
- **Doctor profiles,** an About us page, a language switch (English, ಕನ್ನಡ, हिन्दी), dark and light mode, and a responsive design

## Tech stack

HTML5, CSS3 and JavaScript (no framework, no build step), Ollama for the AI assistant, and the browser Web Speech API for voice.

## Voice commands

Tap the 🎤 button and say: "book appointment", "my appointments", "open reminders", "notifications", "video call", "dashboard", "about us" or "home". Longer sentences are sent to the AI assistant as questions.


## Project structure

```
docpulse/
├── index.html    page structure
├── style.css     styling
├── script.js     all features
└── README.md
```

