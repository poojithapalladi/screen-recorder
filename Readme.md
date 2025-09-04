 
# 🎥 Screen Recorder App

## 📌 Overview

This project is a **browser-based screen recorder** built using **HTML, CSS, and JavaScript**.
It allows users to:

* Record the current browser tab with microphone audio.
* Limit recordings to **3 minutes**.
* Preview recordings after stopping.
* Download the video locally.
* (Optional) Upload functionality prepared for backend integration.

⚠️ Note: The original requirement mentioned **MERN stack**.
Due to time constraints, I implemented this using **HTML, CSS, and JavaScript**.
The core recording features are working as expected.
If required, this project can be extended into a MERN app by:

* Wrapping the frontend in React.
* Connecting a Node/Express backend with SQL for storing metadata and files.

---

## 🚀 Features

* ▶️ **Start / Stop Recording** of screen + mic.
* ⏱️ **Live Timer** with max 3 minutes.
* 🎬 **Preview Player** after recording.
* 💾 **Download Recording** as `.webm`.
* 📤 (Future Scope) Upload to backend for storage & streaming.

---

## 🛠️ Tech Stack

* **Frontend:** HTML, CSS, JavaScript
* **APIs:** `navigator.mediaDevices.getDisplayMedia`, `MediaRecorder`
* **Deployment:** Netlify

---

## ⚡ How to Run Locally

1. Clone this repository:

   ```bash
   git clone https://github.com/poojithapalladi/screen-recorder.git
   
   ```
2. Open `index.html` in Chrome (recommended).
3. Click **Start Recording** → allow permissions.
4. Stop recording → preview & download file.

---

## 🌐 Deployment

Frontend is deployed here:
👉 [Netlify Live Link](screenrecorde.netlify.app

)

---

## 📌 Known Limitations

* Currently no connected backend (Node/SQL).
* Upload button is UI-only.
* File metadata not yet stored in DB.

---

## ✨ Future Improvements

* Convert frontend into **React** components.
* Add **Node + Express backend** for file storage.
* Use **SQL (Postgres/SQLite)** to store metadata.
* Deploy backend to **Render** with file streaming.

---

 
* GitHub: [@poojithapalladi](https://github.com/poojithapalladi)
 
 