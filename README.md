# FocusFlow AI — Smart Study & Task Planner

**FocusFlow AI** is an AI-powered study and productivity web application built for the **Global AI Builder's Challenge 2026**. It helps students and busy professionals overcome procrastination by turning any overwhelming exam topic or project deadline into an immediate, structured, and interactive study session.

## Key Features
- **Real-Time Gemini AI Planning:** Uses the Google Gemini API (`gemini-3.8-flash`) with strict JSON output to generate a tailored, time-boxed study roadmap.
- **Interactive Progress Checklist:** Users can check off completed steps with a live progress bar.
- **Built-in Pomodoro Timer:** Focus (25m), Short Break (5m), and Long Break (15m) intervals integrated directly beside the study plan.
- **Active Recall Quick Quiz:** Automatically generates 3 topic-specific multiple-choice questions with instant grading and explanations.
- **Flexible & Reliable:** Supports instant plan regeneration when schedules change, graceful error handling for missing inputs, and a built-in **Demo Mode** for instant testing without an API key.

## How to Run
1. Open the live web app via **GitHub Pages** (or open `index.html` directly in any modern browser).
2. Click **API Key** in the top-right corner and enter a free Google Gemini API key (stored securely in your browser's `localStorage`), **or** click **Try Demo Mode (No Key)** to explore the workflow immediately.
3. Enter your study topic, select your available time, and click **Generate Plan**.

## Built With
- HTML5, Vanilla JavaScript, Tailwind CSS
- Google Gemini API (`gemini-3.8-flash`)
- Built by [Your Team Name]
