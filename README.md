# COSMO CALC

**COSMO CALC** is a fully responsive, single-file scientific calculator featuring a cinematic deep-space aesthetic. Built with HTML, CSS, and Vanilla JavaScript, it offers advanced mathematical capabilities layered underneath a sleek, sci-fi inspired dashboard interface.

## 🚀 Features

### 💻 Core Calculator
*   **Standard & Scientific Math:** Supports basic arithmetic, trigonometry (`sin`, `cos`, `tan`, inverse), logarithms (`ln`, `log`, `log2`), exponentiation, roots, factorials (`!`), modulo, and constants (`π`, `e`, `φ`).
*   **Memory Operations:** Store and recall values using `M+`, `M-`, `MR`, `MC`.
*   **History Tracking:** All calculations are saved locally and persist between sessions using your browser's `localStorage`.
*   **Unit Converter:** Instantly convert values across Length, Mass, Temperature, Speed, Energy, and Data.
*   **Keyboard Support:** Full mapping for numpad/keyboard inputs, enabling quick typing without the mouse.

### ✨ Sci-Fi Aesthetics & UI
*   **Deep Space Theme:** Animated starfield canvas, glowing neon text, glassmorphism panels, floating symbols, and background shooting stars.
*   **Responsive Layout:** Automatically scales from a three-panel grid on desktop to a touch-friendly tabbed interface on mobile.
*   **Holographic Tooltips:** Every button includes a "Spaceship Briefing" cinematic tooltip on hover (desktop only). It features a targeting reticle design, soft audio feedback (Web Audio API), animated scan-lines, and detailed function explanations with examples.
*   **Mission Briefing Overlay:** A full-screen overlay guide detailing all operators, functions, constants, and memory keys. Accessible via the sticky `?` button at the bottom right.
*   **Easter Eggs:**
    *   Evaluating or typing `42` yields "The Answer to Everything."
    *   Inputting Pi (`3.1415926...`) triggers a subtle warp flare.
    *   Entering the **Konami Code** via keyboard simulates a hyper-speed jump!

## 🛠️ Usage

Simply open `index.html` in any modern web browser to launch the calculator!
*   **No build steps:** It has zero external dependencies (other than Google Fonts for `Orbitron` and `JetBrains Mono`).
*   **No server required:** Runs entirely client-side.

## 📱 Mobile Interaction
On mobile and touch devices, the interface elegantly compresses. Use the `SCI`, `CALC`, and `DATA` tabs to switch between the Scientific Keypad, Main Keypad, and History/Converter panels respectively. Swipe gestures are also supported to navigate between the main calculator panels. Hover tooltips are intentionally disabled on mobile to preserve a clean touch experience.

## ✨ Reduced Motion
If your operating system is set to prefer reduced motion, COSMO CALC automatically respects it. The animated starfield, floating equations, perspective grid, type-writer effect, and tooltip scan-lines will safely disable themselves to ensure a distraction-free environment.

## 📜 License
Open-sourced. Feel free to fork, expand, and utilize the code for your own intergalactic interfaces.
