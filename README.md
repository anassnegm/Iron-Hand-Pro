# Iron Hand Pro: Real-Time ASL Recognition & Speech Synthesis Suite

> **Honors & Awards (AASTMT CCIT, Spring 2026)**
> - **Best Project Award: Introduction to Artificial Intelligence**

> **Source Code Notice:** Source code is kept private and is available for live technical walkthroughs during interviews.

---

## Overview
**Iron Hand Pro** is a fully offline assistive communication desktop suite that translates 26 A–Z American Sign Language (ASL) gestures into real-time text and offline speech using **MediaPipe Hands** 3D landmark extraction, **19 scale- and rotation-invariant geometric joint angles**, and a lightweight **Scikit-Learn `HistGradientBoostingClassifier`**, sustaining **20–25 FPS** on a standard laptop CPU with zero GPU or cloud dependency.

## Screenshots

| Live ASL Recognition HUD (`L` @ 99.8% Confidence) | Transcript Export & Offline Speech (`W` @ 100.0%) |
| :---: | :---: |
| ![Iron Hand Pro live ASL recognition HUD](screenshots/01-live-asl-recognition-hud.png) | ![Iron Hand Pro transcript save and speech synthesis](screenshots/02-transcript-and-speech-export.png) |
| *Real-time MediaPipe 21-point hand skeleton, corner viewfinder reticle, and 1.5s hold progress bar.* | *Committed text buffer with one-click offline speech synthesis and timestamped `.txt` transcript export.* |

| Real-Time 3D Hand Landmark Tracking (`V` @ 96.3%) |
| :---: |
| ![Iron Hand Pro 3D landmark tracking HUD](screenshots/03-realtime-3d-landmark-tracking.png) |
| *Scale- and rotation-invariant 19-angle inference running on a standard laptop CPU with zero cloud calls.* |

## Offline Machine Learning Pipeline

```mermaid
flowchart LR
    A["87,000 Raw ASL Images\nKaggle ASL Alphabet"]
    B["MediaPipe Hands\n21 3D Landmarks\n63,676 Detected -> 60,347 Clean A-Z"]
    C["Geometric Feature Engineering\n19 Joint Angles via Clipped\nVector Dot-Product arccos"]
    D["HistGradientBoostingClassifier\nJoblib · 6.50 MB (133.5x Smaller)\n97.67% Acc · 97.46% Macro F1"]
    E["CustomTkinter Desktop App\n1.5s Hold Stabilization · HUD\npyttsx3 TTS · .txt Transcripts\nPyAutoGUI Gesture Cursor"]

    A --> B --> C --> D --> E
```

## Verified Benchmarks & Model Evolution
| Metric | Verified Result |
| :--- | :--- |
| **Stratified Validation Accuracy (26 A–Z Classes)** | **97.67%** |
| **Macro F1-Score** | **97.46%** |
| **Cleaned Training / Eval Samples** | **60,347** A–Z rows (filtered from 63,676 detected hands / 87,000 raw images) |
| **Model Footprint Compression** | **6.50 MB** (`HistGradientBoostingClassifier`) vs. **867.5 MB** (500-tree Random Forest), **133.5× smaller** |
| **Real-Time Inference Throughput** | **20–25 FPS** on standard laptop CPU (zero GPU or cloud dependency) |

## Key Engineering Highlights
- **Scale- & Rotation-Invariant Geometry:** Computes 19 anatomical 3D joint angles via `arccos(clip((BA · BC) / (|BA||BC|), -1.0, 1.0))` so accuracy holds regardless of camera distance or hand orientation.
- **Flicker-Free Desktop UX:** Event-driven CustomTkinter + Pillow interface featuring a corner-bracket viewfinder HUD, live `predict_proba` confidence & FPS overlay, and 1.5-second temporal hold stabilization before committing letters.
- **Accessibility & Extras:** Offline Windows SAPI5 speech synthesis (`pyttsx3`), timestamped `.txt` session transcript export, multimodal keyboard/GUI controls, and an experimental `PyAutoGUI` fingertip cursor/pinch-click controller.

## Tech Stack
`Python 3.11` · `OpenCV` · `MediaPipe Hands` · `NumPy` · `Pandas` · `Scikit-Learn` (`HistGradientBoostingClassifier`, `RandomForestClassifier`) · `Joblib` · `CustomTkinter` · `Pillow` · `pyttsx3` · `PyAutoGUI`

---
**Contact:** `anasnegm7@gmail.com` · [Portfolio](https://anas-negm.vercel.app) · [LinkedIn](https://www.linkedin.com/in/anas-negm-691163349) · [GitHub](https://github.com/anassnegm)
