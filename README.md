# animantion_chain

## Loading Dots Animation

A simple Flutter widget that displays a **loading indicator with 3 animated dots**.  
Each dot **scales** and **fades** in sequence using `AnimationController`, `Tween`, and smooth curves for a modern loading effect.

---

## 🚀 Features
- 🔄 Continuous looping animation  
- 🎨 Smooth scaling and fading effects  
- ⚡ Uses `AnimationController` with proper disposal  
- 🟦 Customizable dots (color, size, spacing)  
- 📱 Works on all Flutter platforms  

---

## 📸 Demo
https://github.com/user-attachments/assets/1d664ebc-9bc4-47b2-985d-d1da6baefd10

---
## 🛠️ How It Works
1. An `AnimationController` runs a 2-second loop.
2. Each dot has:
   - A **scale animation** (`Tween<double>(0.5 → 1.2)`)
   - An **opacity animation** (`Tween<double>(0.3 → 1.0)`)
3. `Interval` staggers the animations, so the dots animate sequentially.
4. `AnimatedBuilder` rebuilds the dots smoothly on every frame.

---
