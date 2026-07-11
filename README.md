# 🤖 Tenna AI - 2006 Edition

**A fully functional, nostalgic AI assistant powered by Google Gemini.**

## 💾 Concept
What if modern Generative AI existed in the Windows XP era? Tenna AI is a custom-built desktop application that brings the power of Google Gemini into a meticulously crafted 2006 UI. Complete with a procedural 8-bit synthesizer, CRT monitor effects, and an offline presentation fallback.

## ✨ Features
* **Retro UI/UX:** Accurate Windows XP-style window, menus, CRT flicker, and CSS boot animations.
* **Smart API Routing:** Dynamic "CPU" selector allowing users to switch between Gemini 1.5 Flash, 1.0 Pro, or a hardcoded Offline Demo mode for presentations.
* **Procedural BGM:** A custom-written Web Audio API synthesizer generating dynamic 8-bit music on the fly with zero external MP3 dependencies.
* **Sentiment Analysis:** Parses AI emotional tags to dynamically change the robot's physical expression.
* **Standalone Execution:** Runs as an isolated, frame-less Chrome application shell to mimic native desktop software.

## 🚀 How to Run 

**Method 1: Chrome App Mode (Recommended)**
1. Clone this repository or download the files to your machine.
2. Open Windows PowerShell.
3. Run the following command (update the path to match where you saved `tenna.html`):
   `& "C:\Program Files\Google\Chrome\Application\chrome.exe" --app="file:///D:/path/to/tenna.html"`
4. Input your Google AI Studio API key when prompted, or select "Offline Demo" from the CPU menu to test without a key!

**Method 2: Standard Browser**
Simply double-click `tenna.html` to open it as a standard web page in any modern browser.

## 🛠️ Tech Stack
* **Frontend:** HTML5, CSS3, Vanilla JavaScript
* **AI Integration:** Google Generative AI API (Gemini v1 & v1beta)
* **Audio:** Web Audio API (Custom Synth)
* **Visuals:** Canvas Confetti
