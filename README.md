# Interview-Wiz – AI-Powered Interview Preparation Platform

An AI-powered interview preparation platform designed to help candidates practice interviews, receive personalized questions, evaluate their responses, and improve their interview performance through real-time AI feedback.

Interview-Wiz uses **Google Gemini API** to generate tailored interview questions and evaluate candidate responses, while **Judge0 API** enables coding-question execution and evaluation.

## 📸 Application Preview

<img width="1906" height="908" alt="image" src="https://github.com/user-attachments/assets/d52ea919-1e74-48a4-9ee3-d806934dc0dc" />


*Interview-Wiz dashboard – Welcome page*

##  Key Features

- **Personalized Interview Questions:** Generates interview questions tailored to a candidate's resume and target job description.
- **AI-Powered Answer Evaluation:** Evaluates candidate responses using Google Gemini API.
- **Real-Time Feedback:** Provides actionable feedback to help candidates identify weaknesses and improve their answers.
- **Coding Question Evaluation:** Integrates Judge0 API to execute and evaluate coding submissions.
- **Performance Tracking:** Helps candidates monitor their interview preparation progress.
- **Session Management:** Stores interview sessions and historical records using MongoDB.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Node.js | Backend runtime environment |
| Express.js | Backend framework and API development |
| MongoDB | Database and interview session storage |
| Google Gemini API | AI-powered question generation and answer evaluation |
| Judge0 API | Coding-question execution and evaluation |

## 🏗️ System Architecture

Interview-Wiz follows a multi-step AI processing workflow with conditional tool routing.

```mermaid
flowchart TD
    A[Candidate] --> B[Interview-Wiz Application]
    B --> C[Backend - Node.js / Express]
    C --> D[Input Processing]
    D --> E[Gemini API]
    E --> F{Question Type}
    F -->|Technical / Behavioral| G[Question Generation]
    F -->|Coding| H[Judge0 API]
    G --> I[Candidate Response]
    H --> I
    I --> J[Gemini Answer Evaluation]
    J --> K[Feedback and Results]
    K --> L[(MongoDB)]
    L --> M[Session History and Performance]
```

## ⚙️ How It Works

1. **Candidate Input:** The candidate provides relevant information, including their resume and target job description.
2. **Question Generation:** The backend processes the input and uses Google Gemini API to generate personalized interview questions.
3. **Conditional Tool Routing:** Based on the question type, the system routes coding questions to Judge0 while handling other interview questions through the Gemini-powered workflow.
4. **Answer Evaluation:** Candidate responses are evaluated using Gemini to generate relevant feedback.
5. **Feedback Generation:** The platform provides feedback and actionable suggestions for improvement.
6. **Data Storage:** Interview sessions and historical information are stored in MongoDB for future reference.

## 🧠 AI Integration

The platform uses Google Gemini API for:

- Context-aware interview question generation.
- Resume and job-description-based personalization.
- Candidate answer evaluation.
- Feedback generation and improvement suggestions.

For coding-based questions, the platform integrates Judge0 API to execute submissions and retrieve evaluation results.

## 📂 Project Structure

The project uses a Node.js and Express backend with MongoDB for persistent storage.

*Add your actual folder structure here once finalized.*

## 🔧 Installation and Setup

### Prerequisites

- Node.js and npm
- MongoDB instance
- Google Gemini API key
- Judge0 API access

### 1. Clone the repository

```bash
git clone <YOUR_REPOSITORY_URL>
cd Interview-Wiz
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a `.env` file in the backend directory and configure the credentials required by your application.

```env
MONGODB_URI=your_mongodb_connection_string
GEMINI_API_KEY=your_gemini_api_key
JUDGE0_API_KEY=your
