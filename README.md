# Krishi360 🌾 — Comprehensive Smart Farming Assistant

![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-B73BFE?style=flat&logo=vite&logoColor=FFD62E)
![Convex](https://img.shields.io/badge/Convex-000000?style=flat&logo=convex&logoColor=FF5252)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=flat&logo=tailwind-css&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=flat&logo=typescript&logoColor=white)

**Live Demo**: [https://krishi360-scr-project-dy7b.vercel.app/](https://krishi360-scr-project-dy7b.vercel.app/)

**Krishi360** is a full-stack, AI-powered agricultural web application designed to empower farmers with data-driven insights. It provides localized crop recommendations, tracks farming lifecycles, delivers dynamic weather and disease alerts, and features an integrated AI chatbot for specialized agricultural advice.

---

## 📑 Table of Contents
1. [Key Features](#-key-features)
2. [Architecture & Tech Stack](#-architecture--tech-stack)
3. [Database Schema](#-database-schema)
4. [Getting Started (Local Development)](#-getting-started-local-development)
5. [AI Assistant Setup](#-ai-assistant-setup)
6. [Contributing](#-contributing)
7. [License](#-license)

---

## ✨ Key Features

- **Personalized Crop Recommendations**: Evaluates a farmer's unique soil type, pH level, land size, and local climate to recommend the optimal crops using a custom **Crop Suitability Index (CSI)**.
- **Farm Progress Tracking**: Monitors the lifecycle of planted crops. Calculates **Growing Degree Days (GDD)** and generates automated watering and fertilizer schedules.
- **Dynamic Weather & Disease Alerts**: Provides location-based alerts regarding rain patterns, extreme temperatures, and pest/disease outbreak risks.
- **AI Chatbot Consultation**: A built-in LLM assistant specifically tuned to answer localized agricultural questions and provide immediate advice.
- **Historical Data & Yield Tracking**: Logs past harvests, yields, revenue, and buyer data to help farmers track long-term profitability.

---

## 🛠 Architecture & Tech Stack

Krishi360 uses a modern, real-time technology stack:

- **Frontend**: React 19 + Vite, fully styled with Tailwind CSS and Lucide React icons.
- **Backend**: [Convex](https://convex.dev/) — Provides a unified, real-time database, serverless backend functions, and CRON scheduling.
- **Authentication**: Convex Auth (configured for secure user onboarding and profile management).
- **AI Integration**: Connects seamlessly with local/hosted LLMs (e.g., Ollama / TinyLlama) for the AI Chatbot functionality.

---

## 🗄 Database Schema

The core knowledge representation is stored in Convex and includes highly-relational structures:
- `farmers`: User profiles, soil data, farm size, and climate context.
- `crops`: Master registry containing growth days, water requirements, disease risks, and market prices.
- `recommendations`: Dynamically generated matches linking farmers to suitable crops.
- `farmProgress`: Active crop lifecycles tracked against GDD and schedules.
- `weatherAlerts`: Push alerts for regional weather or pest anomalies.
- `chatHistory`: Log of the farmer's AI agricultural consultations.
- `pastCrops`: Archival data for previously harvested crops.

---

## 🚀 Getting Started (Local Development)

### Prerequisites
- Node.js 18+
- A Convex account (for backend deployment)

### 1. Clone & Install
```bash
git clone https://github.com/Kshitiz-Khandelwal/Krishi360--scr-project.git
cd Krishi360--scr-project
npm install
```

### 2. Configure the Convex Backend
Krishi360 relies on Convex for its database and API. Initialize your local Convex dev environment and configure authentication:
```bash
npx convex dev
```
*(This will prompt you to log into Convex in your browser. Once authenticated, Convex will automatically deploy the backend schema and generate a `.env.local` file with your `VITE_CONVEX_URL`.)*

**Important for Auth**: Since Krishi360 uses `@convex-dev/auth`, you must generate authentication keys for the backend:
```bash
npx @convex-dev/auth
```
*(Follow the CLI prompts and select default options to automatically inject `JWT_PRIVATE_KEY` and `JWKS` into your Convex deployment).*

### 3. Start the Frontend
In a new terminal window:
```bash
npm run dev:frontend
```
The application will be available at `http://localhost:5173`.

---

## 🤖 AI Assistant Setup

The AI chatbot feature defaults to expecting a local LLM API (like Ollama running on port `11434`). 

To test the AI functionality locally:
1. Ensure Ollama is installed and running on your machine.
2. Pull a lightweight model (e.g., `tinyllama` or `llama3`).
3. You can verify the API connection by running:
   ```bash
   node .test_ollama.js
   ```

---

## 🤝 Contributing

We welcome contributions to make farming smarter! 
1. Fork the repository.
2. Create your feature branch (`git checkout -b feature/AmazingFeature`).
3. Ensure backend types are secure (use Convex validators like `v.string()`, `v.number()`).
4. Commit your changes (`git commit -m 'Add some AmazingFeature'`).
5. Push to the branch (`git push origin feature/AmazingFeature`).
6. Open a Pull Request.

---

*Built for a smarter, data-driven agricultural future.*
