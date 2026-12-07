# 🐱🎙️ Jarvis Overlay (a.k.a. Desktop Pet Jarvis)

A native macOS floating desktop companion powered by an ultra-low latency voice AI backend. Say **"Hey Jarvis"** and a custom hand-drawn cat with an Arc Reactor collar peeks onto your screen, listens to you, and walks across your desktop while talking back in real time.

> 🚧 **Work in Progress:** Currently connecting the macOS SwiftUI overlay and Lottie animations with the voice backend.

<!-- Uncomment once you record a quick screen capture of the cat walking on your Mac -->
<!-- ![Jarvis Overlay Demo](./assets/demo.gif) -->

---

## ✨ Key Features

* **Invisible Until Needed (macOS Overlay):** Runs quietly as a lightweight macOS Menu Bar app using a borderless, transparent floating `NSWindow` that stays above your active apps without cluttering the Dock.
* **Hand-Drawn Art & Lottie Animations:** Every frame and movable layer of the character was illustrated by hand in **Adobe Fresco** and animated with **LottieFiles** (`.json`) for crisp, lightweight transparent loops (peeking, listening, fake lip-sync, and walking).
* **Active Listening & Auto-Sleep:** Powered by **RealtimeSTT** with RMS volume/silence detection—wakes up on `"Hey Jarvis"`, stops recording automatically when you finish speaking, and goes back to sleep after prolonged silence.
* **Ultra-Fast Brain & Memory:** Uses the **Groq API** for rapid, personality-driven responses and stores short-term conversation context locally (`context.json`).
* **Real-Time Streaming Voice:** Integrates **Inworld AI** HTTP streaming with **PyAudio** and **multithreading** (decoupling network download from playback) to eliminate latency and audio clicking.

---

## 🏗️ Architecture

This project builds on my previous backend repository, **[`voice_ai_agent`](https://github.com/Nicki-28/voice_ai_agent)**, pairing it with a native macOS visual layer:

```text
[ Microphone ]
      │
      ▼
┌──────────────────────────────────────────┐
│  Python Backend (base: voice_ai_agent)   │
│  RealtimeSTT ──► Groq LLM ──► Inworld AI │
└───────────────────┬──────────────────────┘
                    │ Local State Bridge (WAKE / LISTENING / SPEAKING / SLEEP)
                    ▼
┌──────────────────────────────────────────┐
│  macOS Overlay (SwiftUI + NSWindow)      │
│  Renders Lottie (.json) + moves window   │
└──────────────────────────────────────────┘

---

#WORKING ON IT: So don't worry I'm planning to make the most of it, once a figure out how to animate something