# 24/7 AI Dental & Skin Clinic Receptionist Bot (n8n + Gemini + Google Sheets)

A plug-and-play **n8n AI Receptionist workflow** designed for dental clinics, skin clinics, and aesthetic centers.

## Features
- **24/7 Patient Inquiries:** Answers questions about clinic timings, treatments, and services in natural, polite language (**English, Hindi, and Marathi**).
- **Step-by-Step Appointment Booking:** Collects Patient Name, 10-digit Phone Number, Treatment/Issue, and Preferred Date & Time.
- **Live Google Sheets Sync:** Automatically logs every confirmed booking into Google Sheets in real time.
- **Conversation Memory:** Remembers patient context throughout the chat session.

## Quick Setup
1. Download `dental and skin clinic bot.json` from this repository.
2. Open your **n8n** instance → **Create Workflow** → **Import from File** → select `dental and skin clinic bot.json`.
3. Connect your **Google Gemini API** key and **Google Sheets** account (`Patient Name`, `Phone Number`, `Treatment / Service`, `Preferred Date`, `Preferred Time`, `Status`).
4. Customize the clinic name, timings, and rate card inside the **AI Agent** System Message and click **Publish**.
