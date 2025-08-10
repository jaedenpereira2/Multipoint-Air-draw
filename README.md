cat <<'EOF' > README.md
# AirDraw — Multi-Hand, Velocity Brush, Gesture Color Switch

AirDraw is a **web-based interactive drawing app** that lets you draw in the air using **hand tracking**, without touching the screen or using a mouse.  
It uses your **webcam**, detects your hands in real-time, and allows **pinch gestures** to draw, change colors with gestures, and dynamically adjust brush size based on your drawing speed.

---

## ✨ Features
- **Multi-hand drawing** — Track and draw with **two different fingertips simultaneously**.
- **Velocity-based brush size** — The faster you move your finger, the thicker the brush stroke.
- **Gesture color switch** — Pinch and spread fingers to randomly change brush color.
- **Multi-hand support** — Use one or both hands for drawing.
- **Custom brush settings** — Choose brush color and base size manually.
- **Clear canvas** — Easily erase all drawings with one click.

---

## 🛠️ Technologies Used
- **HTML5 & CSS3** — UI structure and styling.
- **JavaScript (Vanilla)** — Logic for gesture detection, brush control, and drawing.
- **[MediaPipe Hands](https://developers.google.com/mediapipe/solutions/vision/hand_landmarker)** — Real-time hand tracking & landmark detection.
- **MediaPipe Camera Utils** — Easy webcam streaming integration.
- **Canvas API** — Rendering live video feed and drawing strokes.

---

## ⚙️ How It Works
1. **Webcam Feed**  
   The browser accesses your camera and streams it into a `<video>` element.
   
2. **Hand Tracking with MediaPipe**  
   MediaPipe Hands detects **21 landmarks** on each hand in real-time.

3. **Pinch Detection**  
   - A **pinch** is detected when the **index fingertip** and **thumb tip** are close together.  
   - If pinching, the app draws a line from the previous position to the current fingertip position.

4. **Velocity-Based Brush Size**  
   - The app calculates finger speed (`distance / time`) and adjusts the brush size dynamically.

5. **Gesture Color Change**  
   - While pinching, if there’s a large gap between **middle finger tip** and **ring finger tip**, the brush color changes to a random one.

---

## 🚀 Getting Started

### 1️⃣ Requirements
- A device with a **webcam**.
- A modern browser (**Chrome**, **Edge**, or **Firefox**) that supports \`getUserMedia()\`.

### 2️⃣ Installation
No installation required — simply save the code as \`index.html\` and open it in your browser.

### 3️⃣ Usage
1. **Open the page** — Allow camera access when prompted.
2. **Draw** — Use any fingertip as a brush; two different fingers can draw at once too.
3. **Speed Drawing** — Move faster to make the brush stroke thicker.
3. **Change Color** — While drawing, extend your ring finger away from your middle finger.
4. **Adjust Brush** — Use the **color picker** and **size slider** to set your preferences.
5. **Clear Canvas** — Click **Clear** to erase all drawings.

---

## 📂 File Structure
\`\`\`
index.html      # Main application file (HTML, CSS, JavaScript combined)
\`\`\`

---

## 📄 License
This project is open-source and available under the **MIT License**.
EOF
