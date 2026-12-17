# AI Interview Preparation Platform

A full-stack AI-powered interview preparation platform that analyzes a candidate's PDF resume, self-description, and target job description to generate structured interview prep reports and tailored, downloadable PDF resumes.

## Features
- **Authentication:** JWT-based user registration, login, and protected routes with token blacklisting on logout.
- **Resume & JD Ingestion:** Drag-and-drop PDF resume upload with live file preview and character counting.
- **AI Interview Report Generation:** Uses the Google Gemini API with Zod schema validation to produce:
  - Profile-to-JD match score
  - Technical and behavioral interview questions (with interviewer intent and answer guides)
  - Skill gap analysis with severity levels
  - Day-wise preparation roadmap
- **Tailored Resume PDF Export:** Generates an ATS-friendly HTML resume tailored to the target job description and exports it to PDF using Puppeteer.

## Tech Stack
- **Frontend:** React, Vite, SCSS
- **Backend:** Node.js, Express.js, MongoDB (Mongoose)
- **AI & PDF:** Google Gemini API (`@google/genai`), Zod, Puppeteer, `multer`, `pdf-parse`

## Local Setup

### 1. Backend
```bash
cd Backend
npm install