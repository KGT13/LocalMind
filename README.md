# LocalMind

## AI That Stays With You

**A privacy-first desktop AI knowledge assistant powered by local AI models.**

LocalMind enables users to build a personal knowledge base from their own documents and interact with them using locally hosted Large Language Models (LLMs). By combining Retrieval-Augmented Generation (RAG), semantic search, and offline AI processing, LocalMind delivers intelligent document insights while keeping all data securely on the user's computer.

Whether you're studying for an exam, researching technical material, comparing reports, or exploring large collections of documents, LocalMind helps you find answers quickly while maintaining complete privacy.

---

## Overview

Traditional AI assistants often require users to upload sensitive documents to cloud services. LocalMind was developed to provide a secure alternative by ensuring that document processing, vector storage, and AI inference remain on the user's local machine.

Whether you're studying for an exam, researching technical material, comparing reports, or exploring large collections of documents, LocalMind helps you find answers quickly while maintaining complete privacy.

---

## Project Demo

Watch the video for an overview of LocalMind's features:

[![LocalMind Features Video](https://img.youtube.com/vi/ylCTF_fCUiU/maxresdefault.jpg)](https://youtu.be/ylCTF_fCUiU?si=L6tW99qijrm38qnC)

**[Watch on YouTube](https://youtu.be/ylCTF_fCUiU?si=L6tW99qijrm38qnC)**

---

## Features

- 🔒 100% Local & Private AI Processing
- 📄 Upload PDF, DOCX, TXT, and Markdown documents
- 🧠 Build a searchable local knowledge base
- 💬 Ask questions about your documents
- 🔍 Semantic search using vector embeddings
- 📝 AI-generated document summaries
- 📊 Compare multiple documents
- 🎓 Generate AI-powered quizzes
- 🖥️ Cross-platform desktop application
- ⚡ FastAPI backend with streaming responses

---

## Technology Stack

### Frontend

- React
- TypeScript
- Vite
- Tailwind CSS

### Desktop

- Electron

### Backend

- Python
- FastAPI

### AI & Machine Learning

- Ollama
- LangChain
- ChromaDB
- Retrieval-Augmented Generation (RAG)

### Document Processing

- PyMuPDF
- python-docx

---

## Project Structure

```text
LocalMind/
│
├── backend/
├── electron-app/
├── frontend/
├── tests/
│
├── requirements.txt
├── package.json
├── setup.bat
├── setup.sh
└── README.md
```

---

## Installation

Clone the repository:

```bash
git clone https://github.com/KGT13/LocalMind.git
cd LocalMind
```

### Windows setup

Run the included setup script from the repository root:

```bat
setup.bat
```

The setup script installs the required Windows prerequisites, creates the Python virtual environment, installs backend dependencies, pulls the required Ollama models, and installs the frontend dependencies.

If new software is installed, close the terminal when prompted, open a fresh Command Prompt in the repository folder, and run `setup.bat` again.

### macOS / Linux setup

```bash
chmod +x setup.sh
./setup.sh
```

## Build the Windows installer

Before building the installer, use `setup.bat` once to create the Python virtual environment and install all dependencies.

From the repository root, open Command Prompt and run:

```bat
cd C:\Users\karel\LocalMind\frontend
npm install
npm run build:electron
```

This command performs the complete build:

1. Compiles the React/TypeScript frontend.
2. Builds the packaged Python backend with PyInstaller.
3. Packages the complete application with Electron Builder as an NSIS installer.

The installer is written to the `release` folder:

```text
C:\Users\karel\LocalMind\release\
```

For a reproducible build, `npm ci` can be used instead of `npm install` because the repository includes `frontend/package-lock.json`.

---

## Core Capabilities

LocalMind currently supports:

- Local document ingestion
- AI-powered question answering
- Semantic document search
- AI-generated document summaries
- Document comparison
- Knowledge quizzes
- Local vector database storage
- Offline AI processing

---

## Privacy First

LocalMind was designed with privacy as its highest priority.

- Your documents remain on your computer.
- AI models run locally through Ollama.
- No cloud storage is required.
- No document data is transmitted to external services.

Your knowledge stays with you.

---

## Future Enhancements

Future versions may include:

- Voice interaction
- OCR support for scanned documents
- Flashcard generation
- Citation visualization
- Knowledge graph exploration
- Multi-user knowledge libraries

---

## Development Team

### Rolando Aedo

- Project Lead
- UI/UX Design
- Documentation
- Product Vision
- Testing

### Karell Gonzalez

- Backend Development
- AI Integration
- Electron Desktop Application
- Retrieval-Augmented Generation (RAG)

---

## Academic Project

Developed as the Capstone Project for the

**Applied Artificial Intelligence Program**

**Miami Dade College**

Summer 2026

---

## Repository

https://github.com/KGT13/LocalMind

---

## License

This project is currently being developed for educational purposes.

License to be determined.
