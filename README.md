# AI Virtual Personal Fitness Coach Pro

An advanced AI-powered fitness web application that provides:

* Personalized workout plans
* Dynamic diet recommendations
* BMI and protein goal calculations
* Weekly fitness scheduling
* Real-time webcam-based workout tracking
* Bicep curl repetition counting using computer vision
* AI-generated automated fitness guidance via OpenRouter API

---

# Features

## AI Personalization

* Goal-based workout plans:

  * Weight Loss
  * Muscle Gain
  * Maintenance
* Diet chart generation
* Daily/weekly adaptive fitness schedules
* Automated responses using OpenRouter API

## Health Dashboard

* BMI calculator
* Protein intake goals
* User fitness profile summary
* Workout frequency recommendations

## Live Workout Tracker

* Real-time pose detection using MediaPipe
* Webcam integration
* Exercise repetition counter
* Posture monitoring
* Bicep curl stage detection

## Modern Web App

* Built with Streamlit
* Interactive UI/UX
* Sidebar profile controls
* Dynamic dashboard metrics

---

# Tech Stack

## Frontend

* Streamlit
* Custom CSS

## Backend

* Python
* Pandas
* NumPy
* Requests

## AI Integration

* OpenRouter API

## Computer Vision

* OpenCV
* MediaPipe
* Streamlit WebRTC

---

# Project Structure

```bash
AI-Fitness-Coach/
│
├── project1.py                  # Main Streamlit application
├── requirements.txt        # Required dependencies
├── README.md               # Project documentation


---

# Installation

## 1. Clone Repository

```bash
git clone https://github.com/yourusername/AI-Fitness-Coach.git
cd AI-Fitness-Coach
```

## 2. Install Dependencies

```bash
pip install -r requirements.txt
```

## 3. Add OpenRouter API Key

Inside `app.py`:

```python
OPENROUTER_API_KEY = "your_api_key_here"
```

---

# Run Project

```bash
streamlit run app.py
```

App opens at:

```bash
http://localhost:8501
```

---

# How It Works

## User Profile Input:

* Age
* Gender
* Height
* Weight
* Fitness goal
* Diet preference
* Workout location
* Workout level

## AI Generates:

* Weekly workout schedule
* Daily diet chart
* Fitness recommendations

## Live Tracking:

* Webcam detects body landmarks
* Calculates exercise angles
* Counts repetitions
* Displays real-time feedback

---

# Future Enhancements

* Push-up counter
* Squat tracker
* Yoga posture correction
* Voice coaching assistant
* Progress history dashboard
* PDF report export
* Mobile app deployment
* Wearable integration

---

# Use Cases

* Home fitness coaching
* Gym workout assistance
* Weight loss planning
* Muscle gain programs
* Health-tech projects
* Academic submissions
* Portfolio showcase

---

# Resume Value

This project demonstrates:

* Artificial Intelligence Integration
* API Automation
* Computer Vision
* Real-Time Pose Detection
* Web App Development
* Health-Tech Product Design

---

# Contributing

Contributions are welcome.

1. Fork repository
2. Create feature branch
3. Commit changes
4. Push updates
5. Open pull request

---

# License

This project is licensed under the MIT License.

---

# Author

Developed as an advanced AI fitness platform project for portfolio, internship, and health-tech innovation.
