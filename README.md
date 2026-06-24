# 🎓 Full Stack Tutoring with AI

An intelligent, adaptive learning platform powered by AI that delivers personalized education through document analysis, automatic summarization, interactive quizzing, RAG-based chat, and performance-driven recommendations.

The platform pairs a high-performance **FastAPI** backend with a modern **React 19** frontend and uses **Groq's LLaMA-3** inference engine together with **Retrieval-Augmented Generation (RAG)** to turn any uploaded study material into an interactive learning experience.

---

## ✨ Features

- **📚 Multi-Format Document Upload** — Upload PDF, DOCX, PPTX, TXT, and image files (OCR-backed).
- **🤖 AI-Powered Summarization** — Automatic, length-adaptive summaries with extracted key points.
- **❓ Context-Aware Quiz Generation** — Generates MCQ and True/False questions grounded strictly in the uploaded content.
- **📊 Adaptive Learning** — Classifies performance (Struggling / Average / Advanced) and gives tailored recommendations.
- **💬 RAG-Powered Chat** — Ask free-form questions about your study materials and get source-aware answers.
- **📝 Homework Help** — Step-by-step solutions with progressive hints.
- **🧠 Exam Preparation** — Focused practice and revision flows.
- **👩‍🏫 Teacher & Student Roles** — Authentication with a teacher dashboard and student views.
- **🌓 Light / Dark Theme** — Smooth, customizable theme switching.

---

## 🛠️ Tech Stack

### Backend
- **Framework:** Python 3.12, FastAPI
- **AI / LLM:** Groq API (`llama-3.1-8b-instant`)
- **RAG / Vector Store:** ChromaDB
- **Embeddings:** HuggingFace `all-MiniLM-L6-v2` (384-dim)
- **Database:** SQLite (SQLAlchemy)
- **Document Processing:** PyMuPDF, python-docx, python-pptx, Tesseract OCR

### Frontend
- **Framework:** React 19, Vite 7
- **Routing:** React Router v7
- **Markdown Rendering:** react-markdown + remark-gfm
- **State Management:** React Context API
- **Styling:** CSS with CSS variables (theming)

---

## 🚀 Quick Start

### Prerequisites
- Python 3.12+
- Node.js 18+
- Tesseract OCR (required for image/scanned-document processing)
- A free [Groq API key](https://console.groq.com)

### 1. Clone the Repository
```bash
git clone https://github.com/sharanxox/full-stack-tutoring-ai.git
cd full-stack-tutoring-ai
```

### 2. Backend Setup
```bash
# Create and activate a virtual environment
python -m venv venv

# Windows
.\venv\Scripts\activate
# macOS / Linux
source venv/bin/activate

# Install backend dependencies
pip install -r backend/requirements.txt

# Configure environment variables
cp backend/.env.example backend/.env
# Then edit backend/.env and set your GROQ_API_KEY
```

### 3. Frontend Setup
```bash
cd frontend
npm install
```

---

## ▶️ Running the Application

### Start the Backend
```bash
# From the project root, with the virtual environment activated
uvicorn backend.main:app --reload
```
- API: `http://127.0.0.1:8000`
- Health check: `http://127.0.0.1:8000/health`
- Interactive API docs: `http://127.0.0.1:8000/docs`

### Start the Frontend
```bash
# In a separate terminal
cd frontend
npm run dev
```
- App: `http://localhost:5173`

---

## 📖 Usage

1. **Sign in** — Log in as a teacher or student.
2. **Upload documents** — Add your study materials on the upload page.
3. **Review the summary** — The AI generates a structured summary with key points.
4. **Take a quiz** — Test your knowledge with auto-generated questions.
5. **Get recommendations** — Receive a personalized learning path based on your score.
6. **Chat & get help** — Ask questions about your materials or request step-by-step homework help.

---

## 🔑 Environment Variables

Create `backend/.env` from the example and set:

```env
GROQ_API_KEY=your_groq_api_key_here

# Optional: enable the experimental v2 auth router
# ENABLE_NEW_AUTH=true
```

Get a free Groq API key at: https://console.groq.com

---

## 📁 Project Structure

```
full-stack-tutoring-ai/
├── backend/
│   ├── main.py                 # FastAPI app entry point
│   ├── rag.py                  # RAG & summarization logic
│   ├── db.py                   # Database configuration
│   ├── models.py               # SQLAlchemy models
│   ├── ingest_utils.py         # Document parsing & ingestion helpers
│   ├── teachers.py             # Teacher endpoints
│   ├── routers/                # API route modules
│   │   ├── auth.py
│   │   ├── auth_v2.py          # Optional (ENABLE_NEW_AUTH=true)
│   │   ├── content.py
│   │   ├── chat.py
│   │   ├── exam.py
│   │   ├── homework.py
│   │   ├── summarize.py
│   │   └── adaptive_learning.py
│   ├── requirements.txt
│   └── .env                    # Environment variables (not committed)
├── frontend/
│   ├── src/
│   │   ├── App.jsx             # Main app component
│   │   ├── components/         # FileUpload, LoadingSpinner, ThemeToggle, ...
│   │   ├── pages/              # Login, StudentUpload, StudentView,
│   │   │                       #   TeacherDashboard, ExamPrep, HomeworkHelp,
│   │   │                       #   AdaptiveLearning
│   │   ├── context/            # AppContext, ThemeContext
│   │   └── index.css           # Global styles & theme variables
│   └── package.json
├── chroma_db/                  # Vector database (generated, not committed)
├── uploads/                    # Uploaded files (generated)
└── README.md
```

---

## 🏗️ How It Works

1. **Ingestion** — Uploaded files are parsed by format (PyMuPDF, python-docx, python-pptx, Tesseract OCR).
2. **Chunking & Embedding** — Text is split with overlap and embedded via `all-MiniLM-L6-v2`.
3. **Vector Storage** — Embeddings are stored in ChromaDB with source metadata for filtered retrieval.
4. **Summarization & Quizzing** — The LLM synthesizes summaries and quizzes grounded strictly in the retrieved chunks.
5. **Adaptation** — Quiz scores classify the learner and drive tailored recommendations.
6. **RAG Chat** — Questions are answered using the most relevant chunks as context.

For a deeper dive, see [`PROJECT_DESCRIPTION.md`](PROJECT_DESCRIPTION.md) and [`DETAILED_METHODOLOGY.md`](DETAILED_METHODOLOGY.md).

---

## 🎨 Theming

Toggle light/dark mode with the 🌙 / ☀️ button. Theme colors are defined as CSS variables in `frontend/src/index.css` and can be customized.

---

## 🤝 Contributing

Contributions are welcome! Please open an issue to discuss a change, or submit a pull request.

## 📄 License

This project is licensed under the MIT License.

## 🙏 Acknowledgments

- **Groq** — fast LLM inference
- **HuggingFace** — embedding models
- **ChromaDB** — vector search

---

Built with ❤️ — Full Stack Tutoring with AI
