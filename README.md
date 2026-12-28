# SignGlove: AI-Based Wearable Sign Language Recognition with Multilingual Voice Feedback

**Every Gesture Deserves To Be Heard.**

## Overview

SignGlove is a wearable, sensor-based system that recognizes isolated hand gestures using machine learning. Five flex sensors capture finger bending and a GY-291 (ADXL345) accelerometer captures hand motion and orientation. Recognized gestures are shown in **English and Bangla** and can be spoken aloud.

It is a proof-of-concept toward a low-cost, portable communication-assistance tool for deaf and hard-of-hearing people and those who do not know sign language.

## Highlights

- **10 gesture classes** recognized from 10 sensor-derived features
- **4,164 samples** from **5 signers** across **101 recording sessions**
- **99.57% out-of-fold accuracy** with SVM (RBF) under session-grouped cross-validation
- **Live recognition interface** with sensor readings, gesture history, and Bangla and English output
- **Voice feedback** through the laptop speaker using the browser Speech Synthesis API

## Hardware

![SignGlove hardware prototype](images/hardware-prototype.png)

| Component | Purpose |
|---|---|
| Arduino Nano | Sensor acquisition and feature calculation |
| 5 resistive flex sensors | Finger bending measurement |
| GY-291 (ADXL345) | Three-axis acceleration, connected over I2C |
| Glove | Wearable platform |
| USB cable | Serial communication with the computer (115200 baud) |

## Gesture Classes

![The 10 gesture classes](images/gesture-classes.png)

Hello, Yes, No, Thank You, Please, Good, Water, Stop, Help and Food.

## Methodology

![Project methodology flowchart](images/methodology-flowchart.png)

```mermaid
flowchart LR
    A[Flex Sensors and ADXL345] --> B[Arduino Nano]
    B -->|USB Serial| C[Feature Vector]
    C --> D[SVM RBF Classifier]
    D --> E[Bangla and English Text]
    D --> F[Voice Feedback]
```

## Dataset

| Property | Value |
|---|---|
| Total samples | 4,164 |
| Gesture classes | 10 |
| Participants | 5 |
| Recording sessions | 101 |
| Input features | 10 |

**Features:** five flex percentages, three acceleration components (X, Y, Z), acceleration magnitude and tilt angle.

## Evaluation

Six classifiers were compared using **Stratified Group 5-Fold Cross-Validation**, grouped by recording session, so that samples from one session never appear in both training and validation data. Scaling for SVM and KNN was fitted on the training folds only.

| Model | Accuracy (%) | Macro-F1 (%) |
|---|---|---|
| **SVM (RBF)** | **99.57** | **99.56** |
| **Extra Trees** | **99.57** | **99.56** |
| Random Forest | 99.45 | 99.44 |
| KNN | 99.45 | 99.44 |
| LightGBM | 98.63 | 98.62 |
| XGBoost | 98.46 | 98.45 |

**Selected model: SVM (RBF).** It matched Extra Trees in accuracy with lower fitting and prediction times.

Adding acceleration magnitude as a tenth feature improved accuracy for five of the six models.

**Session-level finding:** Most errors were concentrated in one FOOD recording session, where SVM (RBF) and Extra Trees correctly classified 25 of 41 samples (60.98%), mostly confusing FOOD with WATER.

> **Note:** These results describe performance on held-out recording sessions from the same five signers. They do not show how well the system works for new users.

## Live Demonstration

![Real-time gesture recognition](images/live-testing.png)

## Software and Tools

- Arduino IDE and Arduino C/C++
- Python
- NumPy and Pandas
- Scikit-learn, XGBoost and LightGBM
- Matplotlib and Seaborn

## Limitations

- Data was collected from only five participants.
- Only 10 isolated gestures are supported, with no continuous or sentence-level recognition.
- Sensor placement, calibration and glove fit can affect recognition.
- Audio comes from the laptop, as the glove has no built-in speaker.
- Communication is one-way, and real-world testing with users is still needed.

## Future Work

- Collect data from more signers.
- Add the Bangla Sign Language alphabet and more gestures.
- Improve sensor calibration.
- Explore sequence models such as LSTM for dynamic and continuous gestures.
- Add on-glove audio and a mobile or desktop application.
- Support two-way communication through speech-to-text and text-to-sign.

## Intellectual Property

SignGlove is an academic research and development project. This repository serves as project documentation and portfolio material. The source code, original datasets and trained model files are maintained separately and are not included here.

## Project Information

**Developed by:** Sanjila Shahan Chowdhury

**Supervisor:** Dr. Md. Akhtaruzzaman, Associate Professor and Head, Department of Robotics and Mechatronics Engineering

**Co-Supervisor:** Dr. Abdus Sattar, Associate Professor and Associate Head, Department of Computer Science and Engineering

**Institution:** Daffodil International University, Dhaka, Bangladesh

**Project type:** B.Sc. Final Year Design Project, Computer Science and Engineering
