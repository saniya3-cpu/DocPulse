# DocPulse – Smart Virtual Care Gateway

A healthcare web app where patients can book doctors, chat with an AI health assistant, join video consultations and manage reminders, with separate dashboards for patients and doctors.

**Guru Nanak Dev Engineering College, Bidar**
Department of Computer Science and Engineering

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

## Run it locally

1. Download or clone this repository.
2. Open the folder in VS Code and install the **Live Server** extension.
3. Right-click `index.html` and choose **Open with Live Server**.

Use Chrome or Edge. The microphone does not work when you double-click the file, so use Live Server or GitHub Pages.

## Set up the AI assistant (Ollama)

1. Install Ollama from https://ollama.com
2. Run `ollama pull qwen3:4b` and keep Ollama running.
3. If your browser blocks the request, start Ollama with the environment variable `OLLAMA_ORIGINS="*"`.

Without Ollama running, the assistant uses simple built-in replies. The model only runs on a computer that has Ollama installed, so visitors to the GitHub Pages link get the basic replies.

## Voice commands

Tap the 🎤 button and say: "book appointment", "my appointments", "open reminders", "notifications", "video call", "dashboard", "about us" or "home". Longer sentences are sent to the AI assistant as questions.

## Publish on GitHub Pages

1. Go to **Settings → Pages**.
2. Choose **Deploy from a branch**, then **main** and **/ (root)**, and click **Save**.
3. Your site will be live at `https://saniya3-cpu.github.io/docpulse/`.

## Screenshots

Add your screenshots to a `screenshots/` folder and list them here:

```
![Home](screenshots/home.png)
![Booking](screenshots/booking.png)
![AI assistant](screenshots/assistant.png)
```

## Project structure

```
docpulse/
├── index.html    page structure
├── style.css     styling
├── script.js     all features
└── README.md
```

## Note

The doctors, clinics, prices and sample patients are demo data, and nothing is saved when the page is refreshed. This version has no login or real video calling.
