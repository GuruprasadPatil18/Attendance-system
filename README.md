# Face Recognition Attendance System

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/Guide/HTML/HTML5)
[![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![face-api.js](https://img.shields.io/badge/face--api.js-1A6C9B?style=for-the-badge)](https://github.com/justadudewhohacks/face-api.js)

A browser-based attendance system using real-time face recognition from your webcam.

---

## ✨ Key Features

* **Live Camera Feed:** Displays your webcam with a real-time face detection overlay.
* **User Enrollment:** Easily enroll new users by capturing their face and adding a name.
* **One-Click Attendance:** A dedicated "Attendance Portal" button instantly detects, recognizes, and marks a user's attendance.
* **Enrolled User List:** See a live-updating count and list of all users enrolled in the system.
* **Timestamped Attendance Log:** View a log of all successfully marked attendances, complete with date and time.
* **User-Friendly Feedback:** Provides clear toast notifications (e.g., "User enrolled," "Face not recognized") and status messages.

## 💡 How It Works

This application runs entirely in the user's web browser. The logic follows three simple steps:

1.  **Load Models:** On page load, it downloads pre-trained `face-api.js` models for face detection, landmark-finding, and recognition.
2.  **Enroll Face:** When you enroll a new user, it captures their face, computes a 128-point "face descriptor" (a unique mathematical representation), and saves it in memory associated with their name.
3.  **Mark Attendance:** When you click the "Attendance Portal" button, it captures a new face, computes its descriptor, and compares it against all enrolled descriptors to find the closest match.

## 🛠️ Tech Stack

* **HTML5:** Structures the web page.
* **Tailwind CSS (via CDN):** Used for all styling and the responsive layout.
* **JavaScript (ES6+):** Handles all application logic, event handling, and DOM manipulation.
* **face-api.js (via CDN):** Powers the core machine learning features.

## 🏁 Getting Started

### ⚠️ Important Prerequisite: Run on a Server

Because this project requires access to your webcam (`getUserMedia`), it **will not work** if you just open the `index.html` file in your browser. It **must** be run from a web server due to browser security policies.

### The Easiest Way: VS Code Live Server

This is the fastest and simplest method.

1.  **Install Live Server:**
    * In VS Code, go to the **Extensions** tab.
    * Search for and install [**Live Server**](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) by Ritwick Dey.

2.  **Run the Project:**
    * Right-click your `index.html` file in the file explorer.
    * Select **"Open with Live Server"**.

Your browser will automatically open to the correct address (e.g., `http://127.0.0.1:5500`).

## 💡 Usage

1.  **Load the Page:** Open the project using the "Live Server" method above.
2.  **Wait for Models:** Wait for the "Loading face detection models..." message to change to "✓ System Ready!".
3.  **Allow Camera:** Your browser will ask for permission to use your webcam. Click **Allow**.
4.  **Enroll a User:**
    * Type a name in the "Enter user name" field.
    * Position your face clearly in the camera.
    * Click the **"Enroll Face"** button.
5.  **Mark Attendance:**
    * Position your face clearly in the camera.
    * Click the large **"🎯 ATTENDANCE PORTAL"** button.
    * If you are recognized, you will get a "Welcome, [Your Name]!" message and be added to the "Attendance Log".

## 📄 License

This project is licensed under the **MIT License**.

## 👤 Author

* **Name:** Guruprasad Patil
* **GitHub:** [@GuruprasadPatil18](https://github.com/GuruprasadPatil18)