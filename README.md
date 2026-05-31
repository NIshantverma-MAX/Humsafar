# 🧭 Humsafar: The Modern Student's Course Tracker

> **Stop drifting. Start tracking.** A singular, focused environment to build consistency, log daily deep work, and actually finish what you start.

## 🌟 The Vision
Built out of necessity, **Humsafar** is a premium, data-driven course tracker designed for modern tech students. It eliminates the chaos of scattered resources by providing a beautifully designed, gamified dashboard to track your curriculum, analyze your momentum, and maintain unbreakable learning streaks.

## ✨ Premium Features
- **Mitra AI Study Coach:** An integrated Google Gemini 1.5 AI that reads your exact course progress and provides personalized, context-aware motivational advice.
- **Unbreakable Streaks:** A psychological momentum engine tracking your consecutive days of deep work.
- **Data-Driven Analytics:** Visual progress bars, dynamic SVG area charts, and consistency heatmaps.
- **Real-Time Cloud Sync:** Powered by Firebase Firestore, your curriculum state is instantly available across all devices.
- **Absolute Local Storage:** Built entirely as a self-contained application requiring no complex Node.js build pipelines.

## 🛠️ Tech Stack
- **Frontend:** React 18 (CDN), Tailwind CSS (JIT)
- **Icons & Markdown:** Lucide Icons, Marked.js
- **Backend:** Firebase v10 Modular SDK (Auth & Firestore)
- **AI Integration:** Google Gemini 1.5 Flash API

## 🚀 Local Setup & Installation

**1. Clone the Repository**
```bash
git clone https://github.com/NIshantverma-MAX/Humsafar.git
cd Humsafar
```

**2. Configure Environment Variables**
Rename the provided config template:
```bash
mv config.example.js config.js
```
Open `config.js` and insert your own Firebase configuration object and Gemini API Key.

**3. Run Locally**
Since this is a self-contained application, simply serve it using Python:
```bash
python3 -m http.server 8000
```
Visit `http://localhost:8000` in your browser.
