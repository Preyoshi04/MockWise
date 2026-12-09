 <div align="center">

# 🤖 MockWise

### Your AI-Powered Interview Preparation Partner

**Practice. Improve. Get Interview-Ready.**

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&duration=2800&pause=900&color=8B5CF6&center=true&vCenter=true&width=650&lines=Practice+interviews+with+AI;Experience+real-time+voice+interviews;Get+AI-powered+feedback;Turn+your+weaknesses+into+strengths." alt="Typing SVG" />

<br/>

<a href="https://mock-wise-one.vercel.app/">
  <img src="https://img.shields.io/badge/🚀_LIVE_DEMO-Try_MockWise-8B5CF6?style=for-the-badge" />
</a>
<a href="https://github.com/Preyoshi04/MockWise">
  <img src="https://img.shields.io/badge/GitHub-Source_Code-181717?style=for-the-badge&logo=github" />
</a>

<br/><br/>

<img src="https://capsule-render.vercel.app/api?type=rect&height=3&color=gradient" width="80%" />

</div>

## 💡 About the Project

**MockWise** is an AI-powered mock interview platform designed to help candidates prepare for technical interviews through interactive, voice-based interview sessions.

Instead of simply reading interview questions, users can experience a more realistic interview environment by interacting with an AI interviewer. The platform uses AI to generate personalised feedback and evaluate interview performance, helping users identify areas where they can improve.

Whether you're preparing for your first technical interview or brushing up on your skills, MockWise makes interview practice more interactive and accessible.

## ✨ Key Features

<table>
<tr>
<td width="50%">

### 🎯 Personalised Interview Setup

Choose your preferred job role and technology stack to customise your interview experience.

</td>
<td width="50%">

### 🎙️ Voice-Based Interviews

Interact with an AI interviewer through voice, making practice sessions feel more like real interviews.

</td>
</tr>
<tr>
<td width="50%">

### 🧠 AI-Powered Feedback

Get AI-generated feedback based on your interview responses and performance.

</td>
<td width="50%">

### 📊 Performance Evaluation

Review your interview scores and feedback to understand your strengths and areas for improvement.

</td>
</tr>
<tr>
<td width="50%">

### 🔐 Authentication

Firebase Authentication provides user sign-in and account management.

</td>
<td width="50%">

### ☁️ Cloud Database

Firebase is used to manage and store application data.

</td>
</tr>
</table>

## 🔄 How It Works

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&height=2&color=8B5CF6" width="70%" />

**01 — Choose Your Interview**

Select your desired role and technology stack.

⬇️

**02 — Start the Interview**

Begin an interactive voice-based session with the AI interviewer.

⬇️

**03 — Answer the Questions**

Respond to interview questions naturally through voice interaction.

⬇️

**04 — Get AI Feedback**

Receive AI-generated feedback and performance evaluation.

⬇️

**05 — Learn & Improve**

Identify your strengths, work on weak areas and prepare for your next interview.

</div>

## 🛠️ Tech Stack

The technologies used to build MockWise:

<div align="center">

### Frontend
<img src="https://skillicons.dev/icons?i=nextjs,react,typescript,tailwind" />

### Backend & Database
<img src="https://skillicons.dev/icons?i=nodejs,firebase" />

### AI & Voice Integration

<img src="https://img.shields.io/badge/Google_Gemini-AI_Feedback-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white" />
<img src="https://img.shields.io/badge/Vapi-Voice_AI-7C3AED?style=for-the-badge" />

### UI & Deployment

<img src="https://skillicons.dev/icons?i=shadcn,vercel,git,github" />

</div>

## 🏗️ Application Architecture

```text
                 ┌──────────────────────┐
                 │       MockWise       │
                 │     Next.js App      │
                 └──────────┬───────────┘
                            │
                ┌───────────┴───────────┐
                │                       │
       ┌────────▼────────┐     ┌────────▼────────┐
       │ Firebase Auth   │     │ Interview Setup │
       │ & Database      │     │ Role + Tech Stack│
       └─────────────────┘     └────────┬────────┘
                                        │
                               ┌────────▼────────┐
                               │   Vapi Voice AI │
                               │ Interview Agent │
                               └────────┬────────┘
                                        │
                               ┌────────▼────────┐
                               │  Google Gemini  │
                               │ AI Feedback      │
                               └────────┬────────┘
                                        │
                               ┌────────▼────────┐
                               │ Score & Feedback │
                               │   Evaluation     │
                               └─────────────────┘
```

## 🚀 Getting Started

Want to explore or run MockWise locally? Follow these steps.

### Prerequisites

- Node.js
- npm
- Git
- Firebase project credentials
- Vapi API credentials
- Google Gemini API credentials

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/Preyoshi04/MockWise.git
```

**2. Navigate to the project directory**

```bash
cd MockWise
```

**3. Install dependencies**

```bash
npm install
```

**4. Configure environment variables**

Create a `.env.local` file in the root directory and add the credentials required by your Firebase, Vapi and Gemini integrations.

Use the environment variable names referenced in the project source code. Do not commit private API keys or credentials.

**5. Run the development server**

```bash
npm run dev
```

**6. Open in your browser**

```text
http://localhost:3000
```

## 🎯 Project Goals

MockWise was built to explore how AI can make technical interview preparation more interactive and personalised.

Through this project, I explored:

- Building a full-stack web application using Next.js.
- Integrating AI services into a real-world application.
- Implementing voice-based interactions.
- Managing authentication and application data using Firebase.
- Connecting frontend components with external services.
- Creating a responsive and user-friendly interface.

## 🔮 Future Improvements

Some features I'd love to explore next:

- [ ] More detailed interview performance analytics.
- [ ] Interview history and progress tracking.
- [ ] Multiple interview difficulty levels.
- [ ] More job roles and technology-specific question sets.
- [ ] Improved feedback and personalised learning recommendations.

## 🌐 Live Application

<div align="center">

### Ready to practise for your next interview?

<a href="https://mock-wise-one.vercel.app/">
  <img src="https://img.shields.io/badge/TRY_MOCKWISE-Launch_Application-8B5CF6?style=for-the-badge&logo=vercel&logoColor=white" />
</a>

<br/><br/>

**Built with ❤️ by Preyoshi Mondal**

<a href="https://github.com/Preyoshi04">GitHub</a> ·
<a href="https://linkedin.com/in/preyoshi-mondal-901a21263">LinkedIn</a> ·
<a href="https://preyoshi-portfolio.vercel.app">Portfolio</a>

<br/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=footer" width="100%" />

</div>
