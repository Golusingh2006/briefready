# BriefReady — AI-Powered Project Brief & Feasibility Platform

**Live Demo:** https://briefready-teal-eta.vercel.app/

**Repository:** [github.com/priince-69/briefready](https://github.com/priince-69/briefready)

**Author:** Prince Kumar ([@priince-69](https://github.com/priince-69)) && **Golu Kumar** ([@Golusingh2006](https://github.com/golusingh2006))

**How to use :** https://docs.google.com/presentation/d/1SAeQ7zRjhQ44nIbem_E6l5vDp52niI89/edit?usp=sharing&ouid=105009681874906963471&rtpof=true&sd=true


BriefReady is a full-stack AI-powered project analysis platform designed to help users transform project ideas into structured briefs, evaluate project feasibility, improve their ideas with AI-powered suggestions, and generate downloadable reports.

---

## Reviewer Guide

Follow the steps below to access and explore the BriefReady application.

### 1. Access the Application
- **Live Application:** https://briefready-teal-eta.vercel.app/
- **Source Code:** [BriefReady GitHub Repository](https://github.com/priince-69/briefready)
  

### 2. Create a New Account
1. Open the BriefReady application.
2. Navigate to the **Login / Get Started** page.
3. Enter your name, email address, and password.
4. Complete the registration process.
5. Once registered, proceed to the login page.
   

### 3. Log In
1. Open the **Login** page.
2. Enter your registered email address.
3. Enter your password.
4. Click the **Login** button to access your account.
   

### 4. Alternative: Use Demo Accounts
If you encounter any issues while creating a new account or logging into your account, you can use the following demo credentials to access the application.

Demo Account 1

Email: demo1@example.com
Password:Briefready@2026

Demo Account 2

Email: demo2@example.com
Password: Briefready@2026

Note: These demo accounts are provided for reviewer access only. Please do not change their credentials or modify their account settings.





### 5. Explore the Application
After successfully logging in, you can explore BriefReady's features and functionality.

Feel free to navigate through the available sections and test the application's features.

### Reviewer Notes
- Reviewers can create their own accounts; no predefined demo credentials are required.
- Please use a valid email address during registration.
- If you encounter any issues while registering or logging in, please refer to the application's GitHub repository.

**Thank you for reviewing BriefReady!**


---
## Reviewer Quick Access

- **Live Application:** https://briefready-teal-eta.vercel.app/
- **Source Code:** [https://github.com/priince-69/briefready](https://github.com/priince-69/briefready)
- **Demo Account:** Register a new account to explore the application.

---

## Key Highlights

- **Full-Stack Application Architecture:** Built with a React frontend and Node.js/Express REST API, supported by MongoDB.
- **AI-Powered Project Analysis:** Uses Google Gemini AI to analyze project ideas and generate structured insights.
- **Project Feasibility Evaluation:** Helps evaluate project feasibility, identify potential challenges, and organize project requirements.
- **AI-Based Brief Improvement:** Allows users to refine and improve project briefs with AI-generated suggestions.
- **Secure Authentication & Session Management:** JWT-based authentication with refresh token rotation, session handling, and protected routes.
- **Project History & Dashboard:** Maintains previous analyses and provides project-related insights.
- **PDF Report Generation:** Generates downloadable project feasibility reports.
- **Responsive User Experience:** Designed to provide a clean and intuitive project analysis workflow.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React, TypeScript, Vite |
| **Backend** | Node.js, Express.js, TypeScript |
| **Database** | MongoDB, Mongoose |
| **AI Integration** | Google Gemini API |
| **Authentication** | JWT, Refresh Tokens, Session Management |
| **API Communication** | Axios, RESTful APIs |
| **Security** | Helmet, CORS, Rate Limiting, Request Validation |
| **PDF Generation** | jsPDF |
| **Development Tools** | npm, Git, GitHub |

---

## Core Features

1. **Secure User Authentication**
   - User registration and login.
   - JWT-based authentication.
   - Refresh token rotation and session management.
   - Secure logout and session revocation.

2. **AI-Powered Project Analysis**
   - Analyze project ideas using Google Gemini AI.
   - Generate structured project briefs.
   - Evaluate project feasibility and identify important considerations.

3. **Interactive Brief Editing & Improvement**
   - Edit generated project brief sections.
   - Improve project descriptions with AI.
   - Maintain improvement and version history.

4. **Project Dashboard & Analysis History**
   - View previous project analyses.
   - Manage saved analysis records.
   - Access dashboard analytics and project insights.

5. **PDF Feasibility Reports**
   - Generate structured feasibility reports.
   - Download reports as PDF documents.

---

## System Architecture

```text
┌──────────────────────┐       HTTP / JSON        ┌─────────────────────────┐
│    React Frontend    │ ◄──────────────────────► │   Express.js REST API   │
│  (UI, State, Auth)   │                           │ (Auth, Analysis, APIs)  │
└──────────────────────┘                           └───────────┬─────────────┘
                                                               │
                                        ┌──────────────────────┴──────────────────────┐
                                        ▼                                             ▼
                          ┌───────────────────────────┐                 ┌───────────────────────────┐
                          │       MongoDB Atlas       │                 │      Google Gemini AI     │
                          │ (Users, Projects, History)│                │ (Analysis & Improvements) │
                          └───────────────────────────┘                 └───────────────────────────┘
```

---

## Local Setup & Installation

### Prerequisites

- Node.js
- npm
- MongoDB Atlas account or MongoDB connection URI
- Google Gemini API Key

### 1. Clone the Repository

```bash
git clone https://github.com/priince-69/briefready.git
cd briefready
```

### 2. Configure Backend Environment Variables

Create a `.env` file inside the `server` directory:

```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
GEMINI_API_KEY=your_gemini_api_key
GEMINI_MODEL=gemini-3.5-flash-lite
```

### 3. Install Dependencies & Run Backend

```bash
cd server
npm install
npm run dev
```

### 4. Configure Frontend Environment Variables

Create a `.env` file inside the `client` directory:

```env
VITE_API_URL=http://localhost:5000
```

### 5. Install Dependencies & Run Frontend

Open a new terminal:

```bash
cd client
npm install
npm run dev
```

The application will typically be available at:

- **Frontend:** http://localhost:5173
- **Backend:** http://localhost:5000

---

## Security

BriefReady implements multiple backend security measures:

- JWT access token expiration.
- Hashed refresh token storage.
- Refresh token rotation and replay protection.
- Session revocation on password changes.
- Login and registration rate limiting.
- Helmet security headers.
- CORS configuration.
- Request body size limits.
- Centralized error handling.
- Password validation.

---

## Future Roadmap

- [ ] Email verification during registration.
- [ ] More advanced AI-powered feasibility insights.
- [ ] Enhanced project collaboration features.
- [ ] Additional report customization options.
- [ ] Cloud deployment and production monitoring.

---

## Connect with Me

- **GitHub:** [github.com/priince-69](https://github.com/priince-69)
- **Project Repository:** [BriefReady](https://github.com/priince-69/briefready)

---

**Built with passion by Prince Kumar and Golu Kumar**
