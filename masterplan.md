# Master Plan – AI-Powered Visual Assistance for the Visually Impaired

## 1. Project Title
**AI-Powered Visual Assistance for the Visually Impaired**

## 2. Vision
To build an intelligent, affordable, and accessible assistive system that acts as a **digital eye** for visually impaired users by enabling them to read printed text and identify Indian currency independently through real-time audio feedback.

## 3. Mission
Develop a practical AI-based solution using **Computer Vision**, **OCR**, **Deep Learning**, and **Text-to-Speech** that works offline, is easy to use, and follows an accessibility-first design.

## 4. Problem Statement
Visually impaired individuals often depend on others for daily tasks such as reading labels, documents, expiry dates, and identifying currency notes. Existing assistive tools may be expensive, internet-dependent, or difficult to use. This project aims to create a simple, low-cost, and reliable system that solves these problems using AI.

## 5. Core Goals
- Enable independent reading of printed text
- Recognize Indian currency notes accurately
- Provide instant voice-based output
- Support offline functionality
- Build a blind-friendly, gesture-based interface
- Improve safety, confidence, and social inclusion

## 6. Main Modules

### 6.1 Read Mode
Purpose: Extract text from captured images and read it aloud.

Functions:
- Capture image
- Preprocess image
- Detect and extract text using OCR
- Clean extracted text
- Convert text to speech

Use Cases:
- Reading documents
- Checking expiry dates
- Reading medicine labels
- Identifying food packaging text
- Reading signboards

### 6.2 Currency Mode
Purpose: Detect and identify Indian currency denominations.

Functions:
- Capture image of note
- Preprocess image
- Pass image to CNN model
- Predict denomination
- Speak output aloud

Use Cases:
- Safe money handling
- Avoiding confusion during transactions
- Helping users manage financial independence

## 7. Supporting Features
- Offline speech output
- Voice commands for mode selection
- Gesture-based controls
- Haptic/vibration feedback
- Low-light detection alert
- Accessibility support with TalkBack and VoiceOver
- Hindi and English support

## 8. Technology Stack

### Programming Language
- Python 3.8+

### Core Technologies
- Computer Vision
- OCR
- Deep Learning
- NLP
- Accessibility-first UI design

### Libraries and Frameworks
- OpenCV
- Tesseract OCR / EasyOCR
- TensorFlow / Keras
- NumPy
- Pandas
- pyttsx3

### Tools
- VS Code / PyCharm / Jupyter Notebook
- Android Studio / Flutter for mobile deployment

## 9. Development Phases

## Phase 1 – Research and Planning
### Objectives
- Understand user needs
- Study existing assistive technologies
- Define system requirements
- Finalize project scope

### Tasks
- Literature review
- Problem analysis
- Requirement gathering
- Dataset planning
- Technology selection

### Deliverables
- Project synopsis
- Requirement specification
- Initial workflow design

---

## Phase 2 – Prototype Development
### Objectives
Build the core desktop or laptop prototype for text reading and currency detection.

### Tasks
- Set up development environment
- Implement image capture
- Build preprocessing pipeline
- Integrate OCR engine
- Build text-to-speech output
- Train/test currency recognition model
- Combine both modules into one prototype

### Deliverables
- Working Python prototype
- OCR module
- Currency recognition module
- Voice output module

---

## Phase 3 – Testing and Improvement
### Objectives
Improve system performance, accuracy, and usability.

### Tasks
- Test OCR on different text samples
- Test currency recognition accuracy
- Handle low-light conditions
- Reduce noise in extracted text
- Improve speech clarity
- Optimize response time

### Deliverables
- Improved model accuracy
- Refined preprocessing
- Error handling mechanisms
- Performance evaluation report

---

## Phase 4 – Accessibility Enhancement
### Objectives
Make the system easier to use for visually impaired users.

### Tasks
- Add gesture-based controls
- Add vibration feedback
- Add voice commands
- Simplify interface
- Ensure large touch targets / full-screen interaction
- Design screen-reader-friendly workflow

### Deliverables
- Accessible interaction model
- Blind-first user interface
- Enhanced usability

---

## Phase 5 – Mobile Deployment
### Objectives
Convert the prototype into a mobile-friendly application.

### Tasks
- Port AI modules to Android/iOS
- Optimize models for mobile devices
- Integrate mobile TTS
- Connect camera input
- Add mobile gestures and haptic controls
- Ensure offline execution

### Deliverables
- Mobile application prototype
- Optimized on-device model
- Deployment-ready build

---

## Phase 6 – Documentation and Final Presentation
### Objectives
Prepare the project for submission, demonstration, and evaluation.

### Tasks
- Write project report
- Prepare README and GitHub repository
- Create presentation slides
- Record demo or screenshots
- Prepare viva questions and answers
- Final testing before submission

### Deliverables
- Final report
- PPT presentation
- Source code repository
- Demo-ready project

## 10. Methodology

### Step 1: Image Acquisition
Capture image from webcam or mobile camera.

### Step 2: Preprocessing
- Convert to grayscale
- Apply Gaussian Blur
- Use thresholding for OCR clarity
- Resize when needed

### Step 3A: OCR Pipeline
- Pass image to OCR engine
- Extract text
- Filter unnecessary symbols
- Format readable output

### Step 3B: Currency Recognition Pipeline
- Resize image to model input size
- Feed image into CNN
- Predict denomination
- Return highest confidence class

### Step 4: Output Generation
- Convert result to speech
- Provide vibration feedback if needed
- Alert for low-light or failed capture

## 11. Functional Requirements
- Read text from image
- Recognize Indian currency
- Speak results aloud
- Operate without internet
- Support gesture controls
- Provide accessibility feedback
- Warn in poor lighting conditions

## 12. Non-Functional Requirements
- Fast response time
- High usability
- Lightweight and efficient
- Accurate enough for daily use
- Reliable offline operation
- Easy to deploy on common devices

## 13. Hardware Requirements

### Minimum
- Intel i3 / Ryzen 3
- 4 GB RAM
- 720p camera
- 2 GB free storage
- Speaker output

### Recommended
- Intel i5 / Ryzen 5
- 8 GB RAM
- 1080p autofocus camera
- SSD storage
- Headphones

## 14. Software Requirements
- Windows / Linux / macOS
- Python 3.8+
- OpenCV
- Tesseract OCR or EasyOCR
- TensorFlow / Keras
- pyttsx3
- NumPy
- Pandas

## 15. Risks and Challenges
- OCR errors under poor lighting
- Blurry image capture
- Currency dataset limitations
- Mobile model optimization challenges
- Speech clarity in noisy environments
- Accessibility testing without real user feedback

## 16. Risk Mitigation
- Add low-light detection
- Improve preprocessing pipeline
- Collect diverse training images
- Use lightweight optimized models
- Add repeat output option
- Perform frequent testing with varied samples

## 17. Evaluation Metrics

### For Read Mode
- OCR accuracy
- Text clarity after preprocessing
- Speed of text-to-speech output

### For Currency Mode
- Classification accuracy
- Confidence score
- Prediction speed

### Overall System
- End-to-end response time
- Offline reliability
- User interaction simplicity
- Accessibility effectiveness

## 18. Future Enhancements
- Object detection
- Scene description
- Barcode/QR scanner
- Face recognition for known persons
- Multi-language expansion
- Real-time video assistance
- Smart document summarization

## 19. Expected Outcome
The final system should function as a reliable assistive tool that helps visually impaired users:
- Read printed content independently
- Identify Indian currency safely
- Interact through audio, gestures, and vibration
- Use the application without internet access

## 20. Conclusion
This project aims to deliver a socially impactful AI solution that combines accessibility and intelligence in a practical way. By focusing on two essential everyday tasks—reading text and identifying money—the system can significantly improve independence, safety, and confidence for visually impaired users.