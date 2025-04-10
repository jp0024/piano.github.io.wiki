This app is an interactive training tool for learning to read sheet music quickly, supporting both treble and bass clefs. It is primarily aimed at musicians who want to improve their eye-hand coordination in music reading – especially when using a connected MIDI instrument like a digital piano or MIDI keyboard.

**! Currently the App is available in German only**

### ⚠️ Usage

Simply connect a USB device between your piano and reading device (e.g., iPad, Laptop, PC, etc.). In my case, I use a USB-B to USB-C cable to connect my e-piano to my iPad.

Any cable that supports MIDI transmission is compatible.

<video width="640" height="360" controls>
  <source src="https://github.com/jp0024/piano.github.io/blob/main/ScreenRecording_04-10-2025%2011-44-06_1.mp4?raw=true" type="video/mp4">
  Dein Browser unterstützt das Video-Tag nicht.
</video>


### 🔧 Features

- **MIDI Real-Time Detection:** Instant evaluation of played notes via MIDI interface.
- **Visual Feedback:** Notes are colored (green/yellow/red) based on correctness and timing.
- **Adaptive Learning System:** Frequently missed notes are repeated more often.
- **Range Training:** Practice in C, D, F, G and mixed clef ranges.
- **Motivation System:** Animated effects, encouragement text, and pause screens with trophies.
- **Trophy Wall:** Unlockable emoji trophies for performance (speed, accuracy, streaks, rhythm).
- **Break & Focus Phases:** Adaptive pause system when cognitive fatigue is detected.
- **Statistics Dashboard:** Tracks app time, error rate, streaks, and learning quality graph.
- **Dark Mode:** Eye-friendly display for low-light environments.
- **Desktop & Mobile Friendly.**
- **PWA Ready:** Installable on the home screen as a web app.

### 🔗 Resources & Libraries

- [VexFlow](https://github.com/0xfe/vexflow) – Sheet music rendering in the browser
- [Tone.js](https://github.com/Tonejs/Tone.js) – Audio synthesis (optional)
- [Canvas Confetti](https://github.com/catdad/canvas-confetti) – Visual celebration effects
- [Web MIDI API](https://developer.mozilla.org/en-US/docs/Web/API/MIDIAccess)
- [Web Bluetooth API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Bluetooth_API)

### 🤖 About Development

This app was developed with the assistance of **ChatGPT** (GPT o3 mini high) and was iteratively expanded and customized by the developer.

### 🛠️ ChangeLog

v.1.0.2
- ADDED Finger splitting Mode

v1.0.1
- ADDED Counter
- ADDED Session ETA
- ADDED Indicator Triangle
- ADDED Help-Page Button
- FIXED Counter-Pause-Problems
- REMOVED Save-Button

v.1.0.0
- ADDED Basic System