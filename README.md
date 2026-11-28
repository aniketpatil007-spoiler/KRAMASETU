# KARMA SETU (कर्म सेतु)
> **India's AI-Powered Recruitment & Livelihood Marketplace for Organized & Unorganized Workers**

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)
[![Platform](https://img.shields.io/badge/Platform-Web%20%7C%20PWA%20%7C%20Mobile-blue.svg)]()
[![Status](https://img.shields.io/badge/Build-Production%20Ready-brightgreen.svg)]()
[![AI Engine](https://img.shields.io/badge/AI-Autonomous%20Match%20Scoring-orange.svg)]()

**KARMA SETU** bridges the divide between millions of skilled daily-wage tradespeople (electricians, plumbers, masons, delivery riders, technicians) and local businesses, homeowners, and contractors across India. 

Equipped with a **zero-commission worker model**, **natural language AI job posting**, **transparent distance/skill matching**, **instant AI resume generator**, and **multilingual voice navigation**, KARMA SETU empowers workers with dignity and enables businesses to hire in hours rather than weeks.

---

## 📑 Table of Contents
1. [📥 How to Download](#-how-to-download)
2. [🚀 How to Run & Work with It](#-how-to-run--work-with-it)
3. [⚙️ How It Works (Architecture & Core Features)](#️-how-it-works-architecture--core-features)
4. [🤖 AI Matching Algorithm](#-ai-matching-algorithm)
5. [📱 Mobile App Installation (PWA)](#-mobile-app-installation-pwa)
6. [🔑 Demo Credentials & Quick Test Accounts](#-demo-credentials--quick-test-accounts)
7. [📁 Project File Structure](#-project-file-structure)
8. [🛣️ Roadmap & Production Integration](#️-roadmap--production-integration)

---

## 📥 How to Download

You can obtain and run the complete KARMA SETU platform via any of the following methods:

### Option 1: Clone via Git (Recommended)
Open your terminal (PowerShell, Command Prompt, or Bash) and run:
```bash
# Clone the repository
git clone https://github.com/aniketpatil007-spoiler/KRAMASETU.git

# Navigate into the project directory
cd KRAMASETU
```

### Option 2: Download ZIP from GitHub
1. Visit the repository: [https://github.com/aniketpatil007-spoiler/KRAMASETU](https://github.com/aniketpatil007-spoiler/KRAMASETU)
2. Click the green **Code** button at the top right.
3. Select **Download ZIP**.
4. Extract the `.zip` file on your computer.

### Option 3: Download Single-File Offline Package
From within the running application, navigate to the **📱 Download & Guide** section or click **⬇️ Download Offline App** in the footer to download a standalone, zero-dependency offline package.

---

## 🚀 How to Run & Work with It

KARMA SETU is architected as a lightweight, zero-dependency single-page web app. You do **not** need complex build tools (`npm build`, `webpack`, or Docker) to start testing immediately.

### Method 1: Instant Browser Launch (Fastest)
- Simply double-click **`index.html`** in your file explorer.
- It will open immediately in your default browser (Google Chrome, Microsoft Edge, Brave, Firefox, or Safari).

### Method 2: Python HTTP Server
If you prefer running through a local web server:
```bash
# In the KRAMASETU directory
python -m http.server 8000
```
Then open your browser and navigate to:
```
http://localhost:8000
```

### Method 3: VS Code Live Server
1. Open the project folder in **Visual Studio Code**.
2. Install the **Live Server** extension (by Ritwick Dey).
3. Right-click on `index.html` and select **"Open with Live Server"**.

### Method 4: Node.js / `npx serve`
```bash
npx serve .
```

---

## ⚙️ How It Works (Architecture & Core Features)

KARMA SETU provides an integrated ecosystem tailored for three primary user roles:

### 1. 👷 Worker Experience
- **Hyperlocal Job Discovery**: Browse nearby vacancies ranked by transparent AI compatibility percentage.
- **1-Click Application**: Apply instantly without requiring a formal typed CV.
- **AI-Powered Resume Generator & Downloader**: Generates a standardized, verified trade resume in HTML/PDF ready to print or share.
- **Voice Search**: Speak your trade in your mother tongue (e.g., *"Electrician in Guntur"*).
- **Application Tracker**: Follow transparent stages: `Applied` ➔ `Under Review` ➔ `Shortlisted` ➔ `Interview` ➔ `Joined`.
- **Direct Messaging**: Chat directly with verified employers without disclosing private phone numbers initially.

### 2. 🏢 Employer & Contractor Experience
- **Natural Language AI Job Generator**: Type or speak simple requirements (e.g. *"Need 3 plumbers in Vijayawada, ₹700/day for 15 days"*), and the AI automatically extracts the title, daily wage, vacancies, city, and required skill tags.
- **Urgent Hiring Dispatch**: Flag emergency requirements to trigger instant alerts for nearby available tradespeople.
- **Candidate Discovery**: Search verified tradespeople with ratings, experience, daily wage rates, and radius distance.
- **Worker Management Ledger**: Track daily attendance, shift logs, and mark wage payouts digitally.

### 3. 🛡️ Admin & Moderation Panel
- **Anti-Exploitation & Fraud Watchdog**: Automated flagging of fraudulent listings (e.g., employers asking for registration fees or upfront deposits).
- **Platform Telemetry**: Real-time analytics on daily applications, hiring velocity, and category distributions.

---

## 🤖 AI Matching Algorithm

Every job card and candidate match displays a transparent **AI Match Score** (up to 98%), calculated using a balanced multi-criteria formula:

$$\text{Total Match Score} = (S \times 0.40) + (D \times 0.20) + (W \times 0.20) + (A \times 0.20)$$

Where:
* **$S$ (Skills Compatibility - 40%)**: Compares worker skills against job requirements using sub-string and trade ontology matching.
* **$D$ (Hyperlocal Distance - 20%)**: Proximity score decaying based on distance (km) from the employer’s site.
* **$W$ (Wage Fair-Fit - 20%)**: Compatibility between worker expected daily rate and employer offering.
* **$A$ (Availability & Urgency - 20%)**: Factor accounting for immediate availability, worker verification status, and platform trust score.

---

## 📱 Mobile App Installation (PWA)

KARMA SETU is built with Progressive Web App (PWA) standards, allowing it to function like a native mobile app without requiring the Google Play Store or Apple App Store:

### On Android (Chrome / Brave / Edge)
1. Open `index.html` or your hosted URL in Chrome.
2. Tap the three dots menu (**⋮**) in the top right corner.
3. Tap **"Install app"** or **"Add to Home screen"**.
4. The KARMA SETU icon will appear on your phone's home screen and app drawer.

### On iPhone / iPad (Safari)
1. Open the URL in Safari.
2. Tap the **Share** button (**⎋**) at the bottom.
3. Scroll down and tap **"Add to Home Screen"**.

---

## 🔑 Authentication Options & Demo Credentials

KARMA SETU supports three distinct authentication pathways:

### 1. 🌐 Google Sign-In Portal
Click **Sign in with Google** in the top bar or within the login dialog to open the Google Sign-In Portal. You can choose:
* **Pre-configured Accounts**: Quick sign-in as `Aniket Patil` (`aniketpradeeppatil07@gmail.com`), `Ramesh Kumar` (Worker), or `Sri Sai Constructions` (Employer).
* **Custom Google Account**: Enter any Google email to immediately authenticate with your custom identity.

### 2. 📱 Mobile Phone + SMS OTP (Primary for Workers)
Tailored for blue-collar and unorganized workers who do not use passwords:
* Enter any **10-digit mobile number** (e.g., `9876543210`).
* Click **Send OTP via SMS**.
* Enter 4-digit OTP: **`1234`** (or click **⚡ Auto-fill: 1234**).
* **Zero email required**: Automatically creates and initializes the worker profile.

### 3. 📧 Email & Password Demo Accounts
| Role | Email | Password | Pre-loaded Capabilities |
| :--- | :--- | :--- | :--- |
| **Worker** | `worker@demo.com` | `worker123` | Electrician profile, active applications, AI resume generator |
| **Employer** | `employer@demo.com` | `employer123` | Active job posts, candidate shortlist, attendance & wage ledger |
| **Admin** | `admin@demo.com` | `admin123` | Platform moderation, suspicious job flag queue, system metrics |

---

## 📁 Project File Structure

```
KRAMASETU/
│
├── index.html       # Complete single-page application:
│                    #  - Semantic HTML5 structure
│                    #  - Responsive CSS design system (Dark & Light themes)
│                    #  - AI Matching & Natural Language parsing logic
│                    #  - Interactive Geolocation Radius Map
│                    #  - LocalStorage state management
│                    #  - AI Resume Generator & Download Engine
│                    #  - Multilingual internationalization (EN, HI, TE, KN, TA, MR)
│
└── README.md        # Comprehensive setup, download, and architecture documentation
```

---

## 🛣️ Roadmap & Production Integration

For commercial production deployment, KARMA SETU is designed to easily integrate with:
- **Database & Auth**: Connect to [Supabase](https://supabase.com) or [Firebase](https://firebase.google.com) by replacing the `localStorage` DB functions with REST/GraphQL endpoints.
- **Maps API**: Connect [Google Maps Platform](https://developers.google.com/maps) or [Mapbox](https://www.mapbox.com) for real-time live GPS routing.
- **SMS & Voice Gateway**: Connect [Twilio](https://www.twilio.com) or [Fast2SMS](https://www.fast2sms.com) for vernacular IVR and automated SMS dispatch.
- **Payments & Escrow**: Integration with UPI / ONDC / Razorpay for daily wage milestone escrow payouts.

---

## 📄 License
This project is licensed under the [MIT License](LICENSE).

---
*Created with pride for India's workforce. Empowering skilled hands, building stronger bridges.*
