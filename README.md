# Virtual Piano with Hand Tracking

An interactive web-based piano application that lets you play using your computer keyboard, mouse, or hand gestures. This project combines traditional web technologies with computer vision for a unique musical experience.

## 🎹 Features

- Play piano using your computer keyboard, mouse, or hand gestures
- Real-time hand tracking using MediaPipe
- Responsive design that works on both desktop and mobile devices
- Multiple octaves with realistic piano sounds
- Intuitive controls and user interface
- No installation required - runs directly in the browser
- Paper piano mode - play on printed piano layouts
- Air piano mode - play in the air with hand gestures
- Advanced sensitivity controls for fine-tuning your playing experience

## 🚀 Getting Started

### Prerequisites

- A modern web browser with WebRTC support (Chrome, Firefox, or Edge)
- Webcam (for hand tracking feature)
- (For local development) Python 3.x for running a local server

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/akashdeep45/major-project-virtual-piano.git
   cd major-project-virtual-piano
   ```

2. Navigate to the web version:
   ```bash
   cd web_version
   ```

3. Start a local server:
   ```bash
   # Windows
   run.bat
   
   # Linux/Mac
   chmod +x run.sh
   ./run.sh
   
   # Or manually with Python
   python -m http.server 8000
   ```

4. Open `http://localhost:8000/app.html` in your web browser

## Usage

- **Keyboard Mode**: Use your computer keyboard keys to play notes
- **Air Piano Mode**: Click "Play in the Air" and use hand gestures to play
- **Paper Piano Mode**: 
  1. Print the piano layout PDF
  2. Click "Play on Paper" to capture and process
  3. Click "Apply Mask" to detect piano keys
  4. Start playing!

## 🎨 UI Features

- Modern glassmorphism design
- Responsive layout for all devices
- Real-time visual feedback
- Adjustable sensitivity controls
- Professional color scheme and animations

## Deployment

This project can be easily deployed to any static web hosting service like Vercel, Netlify, or GitHub Pages.

### Netlify Deployment

The project includes a `netlify.toml` configuration file for easy deployment to Netlify.

## 📝 License

This project is licensed under the MIT License.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.
