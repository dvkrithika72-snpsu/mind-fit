# mind-fit
FitMind is a mood-aware fitness platform that intelligently adapts workout recommendations to how users feel, helping them build healthier and more sustainable fitness habits.

# 🧠 MindFit — Mood-Based Fitness Recommender

> **Your mood. Your energy. Your workout.**

MindFit is an interactive, mood-aware fitness web application that recommends suitable workouts based on the user's **mood, stress level, sleep, resting heart rate, daily steps, available time, and workout preferences**.

Unlike traditional fitness applications that provide the same workout to everyone, MindFit adapts its recommendations to the user's current condition using a **rule-based recommendation engine**.

The application is completely client-side, requires **no backend or external server**, and stores user data locally in the browser.

---

## 🌟 Overview

MindFit is built around a simple idea:

> **Your workout should match how you feel.**

Users can select their current mood and provide wellness information such as stress level, sleep duration, heart rate, and daily steps. MindFit processes these inputs and recommends an appropriate workout from its built-in workout library.

### Example

| User Condition | Recommended Approach |
|---|---|
| 😟 Anxious + High Stress | Breathing & calming exercises |
| 😴 Tired + Low Sleep | Restorative workout |
| 😄 Very Happy + Low Stress | HIIT / Strength training |
| 😐 Neutral + Low Steps | Walking / Movement |
| 😊 Happy | Cardio / Fun workout |
| 😰 Moderate Stress | Cardio / Stress-relief activity |

---

## ✨ Features

### 🧠 Mood-Based Recommendations

Users can select from different emotional states:

- 🌟 Very Happy
- 😊 Happy
- 😐 Neutral
- 💤 Tired
- 🌊 Stressed
- 🕊️ Anxious

The selected mood influences workout intensity and workout style.

---

### 📊 Wellness-Based Personalization

MindFit considers multiple factors before recommending a workout:

- Current mood
- Stress level
- Hours of sleep
- Resting heart rate
- Daily step count
- Available workout time
- Low-intensity preference
- Guided workout preference
- Additional user context

This allows recommendations to consider more than mood alone.

---

## 🎯 Rule-Based Recommendation Engine

MindFit currently uses a **rule-based recommendation engine**, not a machine-learning model.

The recommendation rules are evaluated in priority order, with the first matching condition determining the workout.

```text
User Inputs
     │
     ├── Mood
     ├── Stress
     ├── Sleep
     ├── Heart Rate
     ├── Steps
     ├── Available Time
     └── Preferences
             │
             ▼
    Rule-Based Engine
             │
             ▼
   Personalized Workout
             │
             ▼
      Reason for Choice

EXAMPLE:
High Stress + Anxiety
        ↓
Breathing / Stress Relief

Tired + Low Sleep
        ↓
Restorative Workout

Very Happy + Low Stress
        ↓
HIIT / Strength

Low Daily Steps
        ↓
Walking / Energy Boost

10-Minute Time Limit
        ↓
Quick Workout

Moderate Stress
        ↓
Cardio / Stress Relief

Happy Mood
        ↓
Fun Cardio

Neutral Mood
        ↓
Balanced Strength / Core


Application Workflow

                 ┌──────────────┐
                 │     USER     │
                 └──────┬───────┘
                        │
                        ▼
                Select Current Mood
                        │
                        ▼
              Enter Wellness Details
                        │
          ┌─────────────┼─────────────┐
          ▼             ▼             ▼
       Stress          Sleep         Steps
          │             │             │
          └─────────────┼─────────────┘
                        │
                        ▼
             Rule-Based Recommendation
                        │
                        ▼
              Personalized Workout
                        │
               ┌────────┴────────┐
               ▼                 ▼
        View Recommendation   Guided Workout
                                  │
                                  ▼
                            Complete Workout
                                  │
                                  ▼
                            Save Session
                                  │
                    ┌─────────────┴─────────────┐
                    ▼                           ▼
              Mood Analytics              CSV Export


PROJECT WORKFLOW:
fitness-webapp.html
│
├── HTML
│   └── Application Structure
│
├── CSS
│   ├── Layout
│   ├── Components
│   ├── Responsive Design
│   ├── Light/Dark Theme
│   └── Accessibility
│
└── JavaScript
    ├── Application State
    ├── Workout Templates
    ├── Recommendation Engine
    ├── Guided Workout Timer
    ├── Voice Guidance
    ├── Workout History
    ├── CSV Export
    ├── Mood Chart
    ├── Simulation Mode
    ├── Theme Management
    └── Event Handlers



Future Improvements

The current architecture can be extended with additional features such as:

🤖 Machine-learning-based recommendations
👤 User authentication
☁️ Cloud synchronization
🗄️ Database integration
📱 Progressive Web App support
⌚ Wearable device integration
❤️ Real-time biometric integration
📈 Advanced fitness analytics
📅 Personalized weekly workout plans
🔔 Workout reminders
🏆 Achievements and challenges
👥 User profiles
