# DiaLife AI 🌿
**Personalized Lifestyle Coaching Agent for Diabetes Prevention**
*Your Health, Your Habit, Your Loop.*

🔗 **Live Demo:** https://25bcilnf9u8bkibmuohvtp.streamlit.app/ (may take ~30 seconds to wake up)

## Overview
DiaLife AI turns health checkup and body composition results into personalized daily and weekly goals for sleep, exercise, steps, and nutrition, then closes the loop with feedback, smart alerts, and weekly re-evaluation.

## Key Features
- **AI Coach (OpenAI API):** streams personalized feedback that quotes only app-computed numbers, with conversation memory
- **AI meal photo analysis:** estimates foods and macros, saved only after user review
- **Goal-based nutrition engine:** adjusts energy targets by goal, with safety floors and hold conditions
- **Exercise intensity from heart-rate reserve (HRR):** workout type from watch records, confirm-before-save
- **iPhone Shortcuts → local HTTP receiver → app** data pipeline, validated with synthetic data
- **Rule-based in-app smart alerts** across 9 trigger domains
- **8 synthetic user profiles** for live demos and automated QA tests

## Responsible AI by Design
- All calculations run in Python; the AI only explains
- Safety holds and user approval before saving
- No diagnosis, prescription, or disease risk prediction
- Users can enter and edit their own records, while all development, testing, and demos used synthetic data

## Tech Stack
Python · Streamlit · OpenAI API (structured outputs, vision, streaming) · pandas · SQLite · iOS Shortcuts · Streamlit Community Cloud

## Try the Demo
1. Open the Live Demo link
2. Turn on **Simulation mode** in the sidebar
3. Choose a user type under **👥 시연 사용자 유형** and click **이 사용자로 시연 시작**

> ⚠️ Educational research prototype. Not a medical device.
