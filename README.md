# AI Interview Preparation Platform

A full-stack MERN web application that uses the **Google Gemini API** to generate tailored interview preparation plans from a target job description and a candidate's resume or self-description—complete with automated PDF resume generation using **Puppeteer**.

**Live Demo:** [https://interview-ai-cyan-seven.vercel.app](https://interview-ai-cyan-seven.vercel.app)  
**Backend API:** [https://interview-ai-backend-8pq6.onrender.com](https://interview-ai-backend-8pq6.onrender.com)

> **Note:** The backend is hosted on Render's free tier, so the very first request after a period of inactivity typically takes ~50 seconds to wake up.

---

## Key Features

* **Personalized Interview Plans:** Paste a target job description and either upload a resume (PDF/DOCX, up to 5MB) or enter a quick self-description to generate a custom preparation strategy using the Google Gemini API.
* **Automated Resume PDF Generation:** Generates downloadable, formatted resume PDFs server-side using Puppeteer with a configured project-level Chrome cache (`.puppeteerrc.cjs`) for reliable cloud deployment.
* **Secure Cross-Domain Authentication:** JWT-based user registration, login, and logout using `httpOnly`, `secure`, and `sameSite: "none"` cookies for seamless cross-site communication between Vercel and Render, including token blacklisting on logout.
* **Modern Responsive UI:** Clean dark-themed React + Vite interface built for fast interaction and clear navigation.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React, Vite, CSS/SCSS, Axios |
| **Backend** | Node.js, Express.js |
| **Database** | MongoDB, Mongoose |
| **AI Integration** | Google Gemini API (`@google/genai`) |
| **PDF Generation** | Puppeteer (headless Chrome) |
| **Authentication** | JSON Web Tokens (JWT), bcryptjs, `httpOnly` Cookies |
| **Deployment** | Vercel (Frontend), Render (Backend) |

---

## Project Structure

```text
interview-ai/
├── Backend/
│   ├── src/
│   │   ├── config/          # Database & environment setup
│   │   ├── controllers/     # Auth & interview report controllers
│   │   ├── middlewares/     # JWT auth & file upload middlewares
│   │   ├── models/          # Mongoose schemas (User, Blacklist, etc.)
│   │   ├── routes/          # Express API routes
│   │   ├── services/        # Gemini AI & Puppeteer PDF services
│   │   └── app.js           # Express app & CORS configuration
│   ├── .puppeteerrc.cjs     # Puppeteer Chrome cache configuration for Render
│   ├── server.js            # Entry point
│   └── package.json
└── Frontend/                # React + Vite client application
