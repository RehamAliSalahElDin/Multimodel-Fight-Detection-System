# Real-Time Multimodal Fight Detection System

## Overview
This project presents a real-time multimodal surveillance system designed to detect physical altercations (fights) by fusing Computer Vision (Video Analysis) and Digital Signal Processing (Audio Analysis). The system leverages deep learning for spatial-temporal video feature extraction alongside classical audio feature extraction to minimize false alarms and ensure high reliability.

## Motivation & Problem Statement
Traditional surveillance systems often rely solely on visual feeds, which can be limited by lighting, camera angles, or occlusions, leading to missed incidents or high false-positive rates. By integrating audio analysis (specifically targeting aggressive vocalizations and screams) with video-based violence detection, this system creates a robust, dual-verification mechanism to accurately identify critical security events.

## Methodology & Architecture
1. **Audio Pipeline (DSP):** 
   - Continuously captures audio streams to monitor acoustic characteristics in real-time.
   - Extracts key parameters including RMS Energy, Zero Crossing Rate (ZCR), Spectral Centroid, and Band Energy to detect potential screams or aggressive shouts.
2. **Video Pipeline (Deep Learning):** 
   - Utilizes a Convolutional Neural Network combined with Long Short-Term Memory networks (MobileNetV2 + LSTM / LRCN).
   - Processes sequential video frames to evaluate spatial-temporal dynamics and classify whether an ongoing action constitutes a fight.
3. **Multimodal Fusion & Hardware Action:**
   - Triggers an alert only when both modalities cross predefined sensitivity thresholds simultaneously.
   - Interfaces with an Arduino Nano microcontroller via a serial communication protocol to activate an external hardware alarm (Buzzer).
   - Includes a dynamic Tkinter-based control panel allowing real-time adjustment of system parameters and thresholds.

## Technology Stack (Tools & Frameworks)
- **Programming Language:** Python
- **Deep Learning & Frameworks:** TensorFlow, Keras, OpenCV (CV2)
- **Audio Processing:** PyAudio, NumPy
- **Hardware Integration:** Arduino Nano, PySerial, C++ (Arduino IDE)
- **GUI & Control:** Tkinter

## Results & Performance
- The integration of dual-modal verification significantly reduces false positives compared to single-modality systems.
- Real-time processing capability ensures low latency between event occurrence and hardware/visual alert activation.
- The interactive UI provides seamless runtime management and data tracking.
