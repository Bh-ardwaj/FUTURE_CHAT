# FutureChat 🤖

### A Lightweight, High-Performance Local AI Chat System

FutureChat is a lightweight and high-performance AI chat system designed to run entirely on local Large Language Models (LLMs) using Ollama. It provides an intelligent conversational experience with real-time WebSocket streaming, persistent conversational memory, Retrieval-Augmented Generation (RAG) for file-based intelligence, and natural text-to-speech responses.

FutureChat prioritizes **privacy, performance, and local AI execution**, allowing users to interact with AI models without relying on cloud-based APIs.

---

## ✨ Features

- **Local LLM Integration:** Run AI models locally using Ollama, including TinyDolphin, Phi-1.5, Phi-3 Mini, and other Ollama-supported models.
- **Real-Time Streaming:** WebSocket-based communication for fast, incremental AI responses.
- **Persistent Memory:** ChromaDB-powered memory to retain relevant conversational context.
- **File Upload Intelligence (RAG):** Upload documents and interact with their contents using Retrieval-Augmented Generation.
- **Text-to-Speech (TTS):** Convert AI-generated responses into natural speech.
- **Privacy-Focused:** Keep AI inference and data processing local.
- **Lightweight Architecture:** Designed for efficient execution with locally hosted models.

---

## 🧠 System Architecture

```mermaid
flowchart TD
    A[User Interface] --> B[FutureChat Backend]
    B --> C[WebSocket Streaming]
    B --> D[Ollama Local LLM]
    B --> E[ChromaDB Persistent Memory]
    B --> F[RAG File Processing]
    F --> G[Document Embeddings]
    G --> E
    D --> H[AI Response]
    E --> H
    H --> I[Text-to-Speech]
    I --> J[User]
```

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Ollama | Local LLM execution |
| TinyDolphin / Phi Models | Conversational AI |
| WebSockets | Real-time response streaming |
| ChromaDB | Persistent vector storage and memory |
| RAG | Document-based question answering |
| Text-to-Speech | Audio generation from AI responses |

---

## 🚀 Supported Models

FutureChat is designed to support models available through Ollama, including:

- TinyDolphin
- Phi-1.5
- Phi-3 Mini
- Other compatible Ollama models

Model performance depends on the hardware configuration and the selected model.

---

## 📂 Core Capabilities

### 1. Local AI Chat
Interact with locally hosted LLMs through a conversational interface without depending on external AI APIs.

### 2. Real-Time Streaming
Receive AI responses incrementally through WebSocket connections, improving responsiveness.

### 3. Persistent Conversational Memory
Use ChromaDB to store and retrieve relevant contextual information across conversations.

### 4. File Upload Intelligence
Upload documents and ask questions about their contents. RAG retrieves relevant information to provide context-aware responses.

### 5. Natural Text-to-Speech
Listen to AI-generated answers through text-to-speech functionality.

---

## ⚙️ Installation and Setup

### Prerequisites

- Python 3.10+
- Ollama
- Git
- Compatible local hardware for running LLMs

### Step 1: Install Ollama

Download and install Ollama:

https://ollama.com/

### Step 2: Download a Model

For example, pull Phi-3 Mini:

```bash
ollama pull phi3
```

Or pull TinyDolphin:

```bash
ollama pull tinydolphin
```

### Step 3: Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/FutureChat.git
cd FutureChat
```

### Step 4: Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment.

**Windows:**

```bash
venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

### Step 5: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 6: Run FutureChat

Start the Ollama service:

```bash
ollama serve
```

Then launch FutureChat using the appropriate startup command for the project.

> Note: Update the installation and execution commands according to the actual project structure and entry-point files.

---

## 🔒 Privacy and Security

FutureChat is designed with a local-first approach:

- Local model inference through Ollama.
- Local conversational memory storage using ChromaDB.
- Reduced dependency on third-party cloud AI services.
- Local document processing for RAG workflows.

Privacy also depends on the application's configuration and any external services used for speech processing.

---

## 🔮 Future Improvements

- Support for additional local LLM architectures.
- Improved memory retrieval and contextual summarization.
- Multimodal capabilities for images and documents.
- Advanced conversation management.
- Optimized inference for low-resource devices.
- Enhanced user interface and chat history management.
- Improved voice interaction with speech-to-text support.

---

## 🎯 Use Cases

- Private AI-powered personal assistant.
- Local document analysis and question answering.
- Offline or privacy-conscious AI chat.
- Conversational AI experimentation.
- Local knowledge management.
- Voice-enabled AI interaction.

---

## 👨‍💻 Author

**Tushar Bhardwaj**

AI / Machine Learning Engineer | M.Tech in Artificial Intelligence

---

## 📄 License

This project is intended for educational and research purposes. Add an appropriate open-source license, such as the MIT License, if you intend to distribute the project publicly.

---

⭐ If you find FutureChat useful, consider giving the repository a star!
