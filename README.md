<div align="center">

# 🧠 Dynamic Learning AI

### *An AI system that learns from new examples in real-time — without retraining the model.*

[![Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.110+-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![React](https://img.shields.io/badge/React-18+-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev)
[![Gemini](https://img.shields.io/badge/Google-Gemini_API-4285F4?style=for-the-badge&logo=google&logoColor=white)](https://ai.google.dev)
[![ChromaDB](https://img.shields.io/badge/ChromaDB-Vector_Store-FF6B6B?style=for-the-badge)](https://trychroma.com)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

<br/>

**Built with ❤️ for the next generation of adaptive AI applications.**

[Explore the Docs](#-quick-start) · [Report Bug](https://github.com/vishakha2121/-dynamic-learning-ai/issues) · [Request Feature](https://github.com/vishakha2121/-dynamic-learning-ai/issues)

</div>

---

## 📖 Table of Contents

- [Problem Statement](#-problem-statement)
- [The Solution: Dynamic Learning via RAG](#-the-solution-dynamic-learning-via-rag)
- [Why No Retraining?](#-why-no-retraining)
- [Key Features](#-key-features)
- [System Architecture](#-system-architecture)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Quick Start Guide](#-quick-start-guide)
- [Environment Variables](#-environment-variables)
- [API Documentation](#-api-documentation)
- [How the Learning Loop Works](#-how-the-learning-loop-works)
- [Dashboard & UI Preview](#-dashboard--ui-preview)
- [Roadmap / Future Scope](#-roadmap--future-scope)
- [Interview Pitch (For Recruiters)](#-interview-pitch-for-recruiters)
- [License](#-license)
- [Acknowledgments](#-acknowledgments)

---

## 🧩 Problem Statement

Traditional Large Language Models (LLMs) like GPT, Claude, or Gemini are trained on vast amounts of data up to a certain cutoff date. 

If you want to teach an AI model a **new piece of information** (e.g., your company's internal documentation, a new research paper, or a recent event), you have two traditional options:

1. **Fine-Tuning:** You take the base model and retrain it on your new data. This requires massive GPU clusters, costs thousands of dollars, and risks "catastrophic forgetting" (the model forgets what it already knew).
2. **In-Context Learning:** You paste the new information directly into the prompt every single time. This is limited by the model's context window and becomes expensive as data grows.

**Neither of these is practical for a dynamic, continuously evolving system.**

---

## 💡 The Solution: Dynamic Learning via RAG

**Dynamic Learning AI** solves this using **RAG (Retrieval-Augmented Generation)**.

Instead of changing the model's weights (which is expensive and slow), we separate the **"brain"** (the LLM) from the **"memory"** (the knowledge base).

### How it works in this project:
1. You add a new example, fact, or document via the UI.
2. The backend converts this text into a **Vector Embedding** (a mathematical representation of meaning) using Gemini's embedding model.
3. This embedding is stored in **ChromaDB** (a fast, local vector database).
4. When a user asks a question in the chat, the system embeds the question and searches ChromaDB for the most similar examples (Semantic Search).
5. The retrieved examples are passed as **context** to the Gemini LLM alongside the user's question.
6. Gemini generates an answer grounded in your newly added knowledge, complete with **source citations**.

**Result:** The system "learned" your new data instantly, with zero GPU time and zero retraining.

---

## ⚡ Why No Retraining?

| Feature | Traditional Fine-Tuning | Dynamic Learning (RAG) |
| :--- | :--- | :--- |
| **Time to learn** | Hours to Days | Milliseconds (Instant) |
| **Hardware Required** | Heavy GPU Clusters | CPU (Standard Laptop) |
| **Cost** | High ($$$) | Free / Minimal API cost |
| **Risk** | Catastrophic forgetting | Old knowledge is preserved |
| **Maintenance** | Complex MLOps pipeline | Simple DB inserts |
| **Transparency** | Black box | Traceable source citations |

---

## ✨ Key Features

- 🧩 **Incremental Knowledge Addition:** Add new facts, FAQs, or examples via a clean UI. Instantly queryable.
- 🔍 **Semantic Search:** Go beyond keyword matching. ChromaDB uses cosine similarity to find conceptually related information.
- 💬 **RAG-Powered Chat:** Gemini 1.5 Flash generates highly accurate answers grounded strictly in your provided knowledge.
- 📎 **Source Citations:** Every answer shows exactly which knowledge items were used to generate it (builds trust).
- 👍 **Feedback Loop:** Users can thumbs-up or thumbs-down an answer. Downvotes flag potentially bad knowledge, allowing for future re-ranking or manual review.
- 📊 **Learning Dashboard:** Visualize the growth of your AI (knowledge added per day, chat volume, feedback trends).
- 🔐 **JWT Authentication:** Secure user accounts, hashed passwords, and per-user data isolation.
- 🎨 **Modern UI:** React, TailwindCSS, and Framer Motion for a beautiful, responsive, dark-mode-first experience.
- 🖥️ **CPU-Friendly:** All heavy inference happens via the Gemini API. You can run this entire stack on a basic laptop.

---

## 🏗️ System Architecture

```text
┌────────────────────────────────────────────────────────────┐
│                    REACT FRONTEND (Vite)                   │
│  Chat Interface  │  Knowledge Manager  │  Dashboard        │
└──────────────────────────┬─────────────────────────────────┘
                           │ REST API (Axios + JWT)
                           ▼
┌────────────────────────────────────────────────────────────┐
│                    FASTAPI BACKEND                         │
│                                                            │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐    │
│  │   Auth   │  │Knowledge │  │   Chat   │  │ Feedback │    │
│  │  Router  │  │  Router  │  │  Router  │  │  Router  │    │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘    │
│       │             │             │             │          │
│       ▼             ▼             ▼             ▼          │
│  ┌──────────────────────────────────────────────────────┐  │
│  │                   SERVICE LAYER                      │  │
│  │  embedding_service │ gemini_service │ rag_service    │  │
│  │  learning_service  │ vector_store_service            │  │
│  └──────────────────────────────────────────────────────┘  │
└────────────┬───────────────────────────┬───────────────────┘
             │                           │
             ▼                           ▼
    ┌────────────────┐        ┌────────────────────┐
    │  SQLite DB     │        │   ChromaDB         │
    │  (Users, Chats │        │   (Vector Store)   │
    │  Feedback,     │        │                    │
    │  Metadata)     │        │                    │
    └────────────────┘        └────────────────────┘
             │
             ▼ (External API Call)
    ┌────────────────┐
    │  Gemini API    │
    │ (Embeddings +  │
    │  Chat Completion)
    └────────────────┘

    dynamic-learning-ai/
│
├── 📁 backend/
│   ├── 📁 app/
│   │   ├── 📁 core/          # Security, JWT, dependencies
│   │   ├── 📁 models/        # SQLAlchemy database models
│   │   ├── 📁 routers/       # API route handlers (auth, chat, knowledge)
│   │   ├── 📁 schemas/       # Pydantic validation models
│   │   ├── 📁 services/      # Business logic (Gemini, RAG, Embeddings)
│   │   ├── 📁 utils/         # Helper functions
│   │   ├── 📄 main.py        # FastAPI application entry point
│   │   ├── 📄 database.py    # DB connection setup
│   │   └── 📄 config.py      # Environment variable loader
│   ├── 📁 data/              # Local DB and Chroma storage (gitignored)
│   ├── 📄 requirements.txt
│   └── 📄 seed_data.py       # Script to add initial demo knowledge
│
├── 📁 frontend/
│   ├── 📁 src/
│   │   ├── 📁 api/           # Axios API call wrappers
│   │   ├── 📁 components/    # Reusable UI components (buttons, cards, chat)
│   │   ├── 📁 hooks/         # Custom React hooks
│   │   ├── 📁 pages/         # Page components (Dashboard, Chat, Login)
│   │   ├── 📁 store/         # Zustand state stores
│   │   ├── 📁 utils/         # Helper functions
│   │   ├── 📄 App.jsx        # Root component & routing
│   │   └── 📄 main.jsx       # React entry point
│   ├── 📄 package.json
│   ├── 📄 vite.config.js
│   └── 📄 tailwind.config.js
│
├── 📁 docs/                  # Extra documentation
├── 📄 .env.example           # Template for environment variables
├── 📄 .gitignore             # Files to ignore in Git
└── 📄 README.md              # This file

git clone https://github.com/vishakha2121/-dynamic-learning-ai.git
cd dynamic-learning-ai

cd backend

# Create and activate virtual environment
python -m venv venv
# On Windows:
venv\Scripts\activate
# On Mac/Linux:
# source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Setup Environment Variables
# Rename .env.example to .env and add your Gemini API key
# On Windows: copy .env.example .env
# On Mac/Linux: cp .env.example .env


# Open a new terminal window
cd frontend

# Install dependencies
npm install

# Setup Environment Variables
# On Windows: copy .env.example .env
# On Mac/Linux: cp .env.example .env

# Run the development server
npm run dev