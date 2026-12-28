# SignGlove — AI-Powered Wearable Sign Language Recognition System

**Every Gesture Deserves To Be Heard.**

## Overview

SignGlove is an AI-powered wearable sign language recognition system designed to make communication easier for people who are deaf or have speech difficulties.

The system uses a combination of flex sensors and an accelerometer to capture finger movements and hand orientation. Machine learning algorithms analyze the collected sensor data to recognize predefined sign language gestures and convert them into understandable text in Bangla and English.

The main goal of SignGlove is to reduce communication barriers and support more inclusive interaction through an affordable and wearable technology solution.

## Key Features

- **Finger Movement Detection:** Five flex sensors capture individual finger bending movements.
- **Hand Motion Detection:** An ADXL345 accelerometer measures hand movement and orientation.
- **AI-Based Gesture Recognition:** Machine learning algorithms classify predefined sign language gestures.
- **Bangla and English Output:** Recognized gestures are intended to be converted into text in both languages.
- **Wearable Design:** Designed as a glove-based communication assistance system.
- **Low-Cost Approach:** Uses accessible electronic components for an affordable prototype.

## Hardware Components

| Component | Purpose |
|---|---|
| Arduino Nano | Microcontroller |
| 5 Flex Sensors | Finger movement detection |
| GY-291 (ADXL345) | Hand acceleration and orientation |
| Glove | Wearable platform |
| Connecting Wires | Hardware connections |

## Software and Technologies

- Python
- Machine Learning
- Arduino IDE
- Processing
- NumPy
- Pandas
- Scikit-learn
- XGBoost
- LightGBM

## Machine Learning Algorithms

The following algorithms were evaluated for gesture classification:

- Support Vector Machine (SVM)
- Random Forest
- Extra Trees
- K-Nearest Neighbors (KNN)
- XGBoost
- LightGBM

## System Architecture

The SignGlove system follows a sensor-based gesture recognition architecture.

```mermaid
flowchart TD
    A[Hand Gestures] --> B[Five Flex Sensors]
    A --> C[GY-291 ADXL345]
    B --> D[Arduino Nano]
    C --> D
    D --> E[Sensor Data Processing]
    E --> F[Feature Extraction]
    F --> G[Machine Learning Model]
    G --> H[Gesture Prediction]
    H --> I[Bangla Text Output]
    H --> J[English Text Output]
```

## System Workflow

1. The user performs a predefined hand gesture using the wearable glove.
2. Five flex sensors detect individual finger bending movements.
3. The ADXL345 accelerometer captures hand acceleration and orientation.
4. Arduino Nano collects the sensor readings.
5. Sensor data is processed to extract meaningful features.
6. The extracted features are provided to the machine learning model.
7. The model predicts the corresponding gesture.
8. The recognized gesture is mapped to its corresponding Bangla or English text.

## Dataset

The project dataset contains:

- **Total Samples:** 4,164
- **Gesture Classes:** 10
- **Recording Sessions:** 101
- **Total Features:** 10

The features include five flex sensor measurements, three acceleration features, tilt angle, and acceleration magnitude.

## Project Objectives

- To develop an AI-based wearable sign language recognition system.
- To recognize predefined hand gestures using sensor data.
- To explore machine learning techniques for gesture classification.
- To support communication through Bangla and English text output.
- To contribute towards accessible and inclusive technology.

## Project Gallery

Project photographs, hardware implementation images, and dashboard screenshots will be added here.

| Project Element | Description |
|---|---|
| Wearable Prototype | SignGlove physical implementation |
| Hardware Setup | Arduino Nano, flex sensors and ADXL345 |
| Processing Dashboard | Sensor monitoring and gesture interface |
| System Demonstration | Prototype demonstration |

## Current Development Status

SignGlove has been developed as a research prototype incorporating sensor-based data collection and machine learning-based gesture classification.

Further improvements are planned to enhance recognition reliability, expand the gesture vocabulary, and support more diverse users.

## Future Improvements

- Expand the dataset with multiple participants.
- Recognize Bangla Sign Language alphabet (A–Z).
- Improve sensor calibration and accuracy.
- Explore deep learning models such as LSTM for dynamic gestures.
- Develop real-time continuous sign language recognition.
- Improve wearable design and user experience.

## Intellectual Property

SignGlove is an academic research and development project. This repository is maintained as project documentation and portfolio material. The source code, original datasets, and trained model files are maintained separately and are not included in this repository.

## Project Information

**Project Name:** SignGlove

**Category:** Artificial Intelligence | Machine Learning | IoT | Assistive Technology

**Developed By:** Sanjila Shahan Chowdhury

**Project Type:** Academic Research and Development

---

**Every Gesture Deserves To Be Heard.**
