# SignGlove
AI-Powered Wearable Sign Language Recognition System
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

## System Workflow

1. Flex sensors collect finger bending measurements.
2. The ADXL345 accelerometer captures hand movement information.
3. Sensor readings are collected and processed.
4. Extracted features are provided to the trained machine learning model.
5. The model predicts the corresponding predefined gesture.
6. The recognized gesture can be represented as text in Bangla or English.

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

## Current Development Status

SignGlove has been developed as a working research prototype with sensor-based data collection and machine learning-based gesture classification.

Further improvements are planned to enhance recognition reliability, expand the gesture vocabulary, and support more diverse users.

## Future Improvements

- Expand the dataset with multiple participants.
- Recognize Bangla Sign Language alphabet (A–Z).
- Improve sensor calibration and accuracy.
- Explore deep learning models such as LSTM for dynamic gestures.
- Develop real-time continuous sign language recognition.
- Improve wearable design and user experience.

## Project Information

**Project Name:** SignGlove

**Category:** Artificial Intelligence | Machine Learning | IoT | Assistive Technology

**Developed By:** Sanjila Shahan Chowdhury

**Project Type:** Academic Research and Development

---

**Every Gesture Deserves To Be Heard.** ❤️
