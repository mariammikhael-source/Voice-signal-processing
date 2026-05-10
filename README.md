# Echo Generation & Cancellation Using MATLAB

This project explores the generation and cancellation of audio echoes using MATLAB and signal processing concepts. The implementation demonstrates both simple and infinite echo models using system equations and convolution techniques.

## Project Overview

The project focuses on:
- Echo Generation
- Echo Cancellation
- Convolution-Based Signal Processing
- Infinite Echo Modeling

The system was implemented and tested using MATLAB for audio signal analysis and processing.

---

## Simple Echo Model

### Echo Generation Using System Equation
Implemented using the LTI system equation:

\[
y[n] = x[n] + \alpha x[n-D]
\]

Features:
- Adjustable Delay
- Adjustable Attenuation Factor
- Audio Visualization
- Echoed Audio Playback

### Echo Generation Using Convolution
Implemented using the impulse response:

\[
h[n] = \delta[n] + \alpha \delta[n-D]
\]

Features:
- Impulse Response Generation
- Signal Convolution
- Echo Visualization
- Audio Playback

### Echo Cancellation
Implemented using cancellation filters and convolution techniques to remove delayed echoes from the signal.

Features:
- Echo Reduction
- Alternating Sign Impulse Response
- Audio Restoration
- Signal Comparison Visualization

---

## Infinite Echo Model

### Infinite Echo Generation
Implemented using:
- Convolution-Based Method
- System of Equations Method

Features:
- Multiple Echo Simulation
- Adjustable Echo Count
- Adjustable Delay & Attenuation
- Mono Signal Conversion
- Echoed Audio Export

### Infinite Echo Cancellation
Implemented using a cancellation filter designed to remove repeated delayed echoes.

Features:
- Echo Suppression
- Convolution Filtering
- Cleaned Audio Output
- Signal Visualization

---

## Concepts Used
- LTI Systems
- Convolution
- Impulse Response
- Echo Modeling
- Digital Signal Processing (DSP)

---

