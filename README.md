# 🎧 MoodTune — Emotion-Based Music Recommender

### B.Tech Project | CSE (AIML) | Shiva Singh

---

## 📌 Project Overview

MoodTune is a real-time emotion-based music recommendation system that detects a user's facial expression using a webcam and suggests music accordingly.

The system uses deep learning-based facial emotion recognition to classify emotions and dynamically generate music playlists.

---

## 🚀 Features

- 🎥 Real-time face detection using webcam
- 😊 Emotion detection (Happy, Sad, Angry, Neutral, etc.)
- 🎶 Music recommendation based on detected emotion
- ⚡ Fast and responsive web interface
- 🧠 Deep learning powered (DeepFace)

---

## 🛠️ Tech Stack

- **Frontend:** HTML, CSS
- **Backend:** Flask (Python)
- **Libraries:**
  - OpenCV
  - DeepFace
  - NumPy

---

## 📁 Project Structure


moodtune/
│── app.py # Flask backend
│── requirements.txt # Dependencies
│── templates/
│ └── index.html # Frontend UI
│── README.md


---

## ⚙️ Installation & Setup

### Step 1: Clone the Repository

```bash
git clone <your-github-repo-link>
cd moodtune
Step 2: Install Dependencies
pip install -r requirements.txt
Step 3: Run the Application
python app.py
Step 4: Open in Browser
http://127.0.0.1:5000/
📸 How It Works
The webcam captures the user's face.
DeepFace analyzes facial expressions.
Emotion is detected.
Music is recommended based on mood.
🎯 Future Improvements
🎵 Integration with Spotify API
📱 Mobile responsiveness
🔐 User login system
📊 Emotion history tracking
👨‍💻 Author

Shiva Singh
B.Tech CSE (AIML)
