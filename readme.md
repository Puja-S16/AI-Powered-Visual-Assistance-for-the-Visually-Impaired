# AI-Powered Visual Assistance for the Visually Impaired

An accessibility-focused AI project that acts as a **digital eye** for visually impaired users by reading printed text aloud and recognizing Indian currency notes in real time.

## Overview

Visual impairment can make everyday activities like reading documents, checking expiry dates, identifying product labels, and handling money difficult without assistance. This project is designed to reduce that dependency by combining **Computer Vision**, **OCR**, **Deep Learning**, and **Text-to-Speech** into one practical assistive solution.

The system provides two main modes:

- **Read Mode** – Extracts text from images and reads it aloud
- **Currency Mode** – Detects Indian currency denominations and announces the result through speech

The application is built with an accessibility-first approach and is designed to support **offline usage**, **voice interaction**, **gesture-based controls**, and **haptic feedback**.

## Problem Statement

Existing assistive tools are often expensive, cloud-dependent, or overloaded with features that may be difficult to use quickly. This project focuses on solving two high-priority daily needs for visually impaired users:

- Reading printed text independently
- Identifying Indian currency accurately

By focusing on these core tasks, the system aims to be simple, reliable, fast, and practical for real-world use.

## Objectives

- Help visually impaired users perform daily tasks independently
- Read printed English/Hindi text using OCR
- Recognize Indian currency using a CNN-based deep learning model
- Provide real-time voice output through offline Text-to-Speech
- Support accessibility features such as gesture control, voice commands, and vibration feedback
- Ensure the system works without internet connectivity

## Features

- OCR-based text extraction from:
  - Documents
  - Signboards
  - Food labels
  - Expiry dates
  - Packaged products

- Indian currency recognition for denominations such as:
  - ₹10
  - ₹20
  - ₹50
  - ₹100
  - ₹200
  - ₹500
  - ₹2000

- Offline voice feedback
- Voice-based mode selection
- Gesture-based interaction
- Low-light detection alert
- Haptic/vibration feedback
- Accessibility-first interface
- Compatible design for screen readers like **TalkBack** and **VoiceOver**

## System Modules

### 1. Read Mode
This mode captures an image, preprocesses it, extracts text using OCR, and converts the text into speech.

**Workflow:**
1. Capture image using camera
2. Convert image to grayscale
3. Apply blur and thresholding for clarity
4. Extract text using OCR
5. Clean the extracted text
6. Read the text aloud using TTS

### 2. Currency Mode
This mode identifies Indian currency notes using a trained Convolutional Neural Network (CNN) model.

**Workflow:**
1. Capture image of currency note
2. Resize image to model input size
3. Pass image to CNN model
4. Predict denomination
5. Announce result through speech

## Methodology

### Image Acquisition and Preprocessing
- Capture image using webcam or mobile camera
- Convert image to grayscale
- Apply Gaussian Blur to reduce noise
- Use adaptive thresholding for better OCR accuracy

### Text Recognition
- Use **Tesseract OCR** or **EasyOCR**
- Extract readable text from the processed image
- Apply post-processing to remove unwanted symbols and noise

### Currency Recognition
- Use a **CNN model** trained on Indian currency notes
- Preprocess images to fixed dimensions
- Predict the denomination with maximum probability

### Audio Feedback
- Convert text or prediction results into speech using **pyttsx3** or native mobile TTS
- Provide instant audio responses for accessibility

## Tech Stack

### Programming Language
- Python 3.8+

### Libraries and Frameworks
- OpenCV
- Tesseract OCR / EasyOCR
- TensorFlow / Keras
- NumPy
- Pandas
- pyttsx3

### Development Tools
- VS Code / PyCharm / Jupyter Notebook
- Android Studio / Flutter (for mobile deployment)

## Hardware Requirements

### Minimum
- Intel i3 / Ryzen 3
- 4 GB RAM
- 720p camera
- 2 GB free storage
- Built-in speakers

### Recommended
- Intel i5 / Ryzen 5
- 8 GB RAM
- 1080p autofocus camera
- SSD storage
- Headphones for private audio feedback

## Software Requirements

- Windows / Linux / macOS
- Python 3.8+
- OpenCV
- Tesseract OCR or EasyOCR
- TensorFlow / Keras
- pyttsx3
- NumPy and Pandas

## Accessibility Features

- Full-screen gesture-based controls
- Voice-first interaction
- Minimal visual dependency
- Haptic feedback for actions such as:
  - Mode switch
  - Image capture
  - Error alerts
  - Low-light warning

## Project Workflow

1. User opens the application
2. System prompts user to select mode
3. User chooses **Read Mode** or **Currency Mode**
4. Image is captured
5. AI model processes the image
6. Result is spoken aloud to the user

## Applications

- Reading printed documents
- Reading medicine labels
- Checking expiry dates
- Reading food packaging
- Identifying Indian currency during transactions
- Supporting elderly users with low vision

## Advantages

- Low-cost assistive solution
- Offline functionality
- User-friendly for visually impaired individuals
- Focused and simple interface
- Indian-centric use case
- Enhances independence and confidence

## Future Scope

- Mobile application deployment for Android/iOS
- Multilingual text reading support
- Object detection and scene description
- Face recognition for familiar people
- QR/barcode scanning
- Better low-light performance
- Real-time video-based assistance

## Project Status

This project is being developed as a **final year AIML engineering project** with the goal of creating a practical, affordable, and accessible assistive tool for visually impaired users.

## Repository Structure

```bash
AI-Powered-Visual-Assistance-for-the-Visually-Impaired/
│── dataset/
│── models/
│── src/
│   ├── read_mode.py
│   ├── currency_mode.py
│   ├── preprocess.py
│   ├── tts.py
│   └── main.py
│── requirements.txt
│── README.md