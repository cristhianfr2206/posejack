# 🤸 PoseJack - AI Jumping Jack Counter

A real-time browser-based computer vision app that uses TensorFlow.js MoveNet to detect body keypoints and count jumping jacks using your webcam.

## ✨ Features

- **Real-time Pose Detection**: Uses MoveNet to track 17 body keypoints at 30+ FPS
- **Jumping Jack Recognition**: Automatically detects OPEN and CLOSE phases
- **Live Statistics**: Displays reps count, current phase, and FPS
- **Interactive Controls**: Start, Pause, Reset, and Snapshot capture
- **Visual Toggles**: Show/hide keypoints and skeleton overlay
- **Smoothing Control**: Adjust sensitivity to prevent false counts
- **Camera Selection**: Choose from multiple connected cameras
- **Snapshot Gallery**: Capture and view recent workout frames
- **Dark Theme**: Modern UI with glowing accents and smooth animations

## 🚀 Quick Start

### Local Testing

1. **Option A - Live Server (Recommended)**
   - Install the Live Server extension in VS Code
   - Right-click `index.html` and select "Open with Live Server"
   - The app will open at `http://localhost:5500`

2. **Option B - Python Server**
   ```bash
   cd posejack
   python -m http.server 8000
   ```
   - Open `http://localhost:8000` in your browser

3. **Option C - Node.js Server**
   ```bash
   npx http-server posejack -p 8000
   ```
   - Open `http://localhost:8000` in your browser

### Netlify Deployment

1. Go to [Netlify](https://app.netlify.com)
2. Drag and drop the `posejack` folder to the deploy zone
3. Wait for deployment to complete
4. Use the HTTPS link (required for camera permissions)

**Important**: Browsers require HTTPS for webcam access. Netlify provides HTTPS by default.

## 📖 How to Use

1. **Allow Camera Access**: When prompted, grant camera permissions
2. **Position Yourself**: Stand in front of the camera with full body visible
3. **Click Start**: Begin the pose detection
4. **Perform Jumping Jacks**: 
   - **OPEN**: Jump with hands above head and feet apart
   - **CLOSE**: Return to standing position with hands down
5. **Monitor Stats**: Watch your reps count increase
6. **Capture Snapshots**: Save key moments with overlayed skeleton
7. **Adjust Settings**: Toggle keypoints/skeleton, adjust smoothing, or switch cameras

## 🎯 Detection Logic

### OPEN Phase
- Both wrists are above shoulders (hands up)
- Ankles are far apart (feet distance > 30% of frame width)

### CLOSE Phase
- Both wrists are below shoulders (hands down)
- Ankles are close together (feet distance < 20% of frame width)

### Rep Counting
- One rep is counted for each **OPEN → CLOSE** transition
- Smoothing prevents false counts from minor jitter

## 🛠 Technical Stack

- **TensorFlow.js**: Machine learning framework
- **MoveNet**: Lightweight pose estimation model
- **WebGL Backend**: GPU-accelerated inference
- **Canvas API**: Skeleton and keypoint rendering
- **MediaDevices API**: Webcam access

## 📊 Computer Vision Concepts

This project demonstrates:
- Real-time video processing
- Pose estimation and keypoint tracking
- Spatial relationship analysis
- State machine implementation
- Gesture recognition
- Feature extraction
- Visual overlay rendering

## 🔧 Customization

Edit the `index.html` file to customize:
- Detection thresholds (lines 440-450)
- Color scheme (CSS variables)
- Keypoint connections (skeleton pairs)
- UI layout and styling

## 📝 Browser Compatibility

- ✅ Chrome/Edge (Recommended)
- ✅ Firefox
- ✅ Safari
- ❌ Internet Explorer (not supported)

Requires:
- WebGL support
- Webcam access
- Modern ES6+ JavaScript

## 🐛 Troubleshooting

**Camera not working?**
- Ensure HTTPS is enabled (required by browsers)
- Check browser permissions
- Try a different camera from the dropdown

**Low FPS?**
- Close other tabs/applications
- Use a device with better GPU
- Reduce video resolution

**False counts?**
- Increase smoothing slider
- Ensure full body is visible
- Improve lighting conditions

## 📄 License

MIT License - Free to use and modify

## 🙏 Credits

Built with TensorFlow.js and MoveNet by Google Research
