# Emotion Detector

**Final project: AI-based Emotion Detection web application**

An AI-based web application that detects the emotions expressed in a piece of text using the IBM Watson NLP Emotion Predict service, deployed with Flask.

## Features
- `EmotionDetection` package with an `emotion_detector()` function that calls Watson NLP
- Returns scores for anger, disgust, fear, joy and sadness, plus the dominant emotion
- Unit tests with `unittest`
- Flask web interface with error handling for blank input
- Static code analysis with PyLint (10/10)

## Run
```bash
python3.11 -m pip install requests flask
python3.11 server.py
```
Then open http://localhost:5000.

## Tests
```bash
python3.11 test_emotion_detection.py
pylint server.py
```
