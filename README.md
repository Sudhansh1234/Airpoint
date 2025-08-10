# AirPoint 🎯

AirPoint is an AI-powered hand-tracking application that turns your webcam into a touch-free mouse controller.  
Using **MediaPipe** and **OpenCV**, it detects your hand in real time and moves the cursor in the direction you point.

---

## ✨ Features
- **Point-based navigation** – Control your mouse by pointing in the air.
- **Gesture detection** – Click, scroll, and drag without touching a physical mouse.
- **Smooth motion** – Adaptive smoothing to reduce jitter.
- **Touch-free interaction** – Ideal for presentations, accessibility, and creative work.

---

## 🛠 Tech Stack
**Backend:** Python  
**AI/ML:** MediaPipe • OpenCV • NumPy  
**Automation:** PyAutoGUI  
**Frontend:** OpenCV GUI Window (Real-time feed)  

---

## 📦 Installation
```bash
# Clone the repository
git clone https://github.com/yourusername/airpoint.git
cd airpoint

# Create virtual environment (optional but recommended)
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
