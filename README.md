# 🤖 Simple RAG AI Chatbot

> A minimal Retrieval-Augmented Generation (RAG) chatbot that answers questions from your local knowledge base — no internet required.

---

## 🔍 Overview

**Simple RAG AI Chatbot** is a lightweight Python chatbot that uses RAG (Retrieval-Augmented Generation) to answer questions based on your own documents. Instead of relying on a generic AI, it reads from your local knowledge files (TXT, PDF) and provides accurate, context-aware answers.

This is a great starting point for building domain-specific AI assistants.

---

## ✨ Features

- 📂 **Local Knowledge Base** — Load custom `.txt` and `.pdf` files as your AI's knowledge source
- 💬 **Interactive Chatbot** — Ask questions in natural language and get relevant answers
- 🔍 **Semantic Search** — Finds the most relevant content chunks from your documents
- 🧩 **Minimal Setup** — Single Python file, no heavy infrastructure needed
- 📚 **Multi-format Support** — Supports plain text (`.txt`) and PDF (`.pdf`) files

---

## 🛠️ Technology Stack

| Layer | Technology |
|-------|-----------|
| Language | Python 3.10+ |
| AI / LLM | Google Gemini / OpenAI |
| RAG Engine | Custom (Embeddings + Similarity Search) |
| Data Files | TXT, PDF |
| Interface | Command-line Chat |

---

## 📁 Project Structure

```
small_rag_ai/
├── chatbot.py          # Main chatbot — RAG logic + chat loop
└── ai_data/            # Knowledge base directory
    ├── laravel.txt     # Laravel framework reference
    ├── python.txt      # Python reference
    ├── java.txt        # Java reference
    ├── meditation.txt  # Meditation & wellness content
    └── Laravel.pdf     # Laravel PDF documentation
```

---

## ⚙️ Installation

### Prerequisites

- Python 3.10+
- Google Gemini API Key or OpenAI API Key

### Steps

```bash
# 1. Clone the repository
git clone https://github.com/chiragkoshiya/simple-rag-chatbot.git
cd simple-rag-chatbot

# 2. Create a virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt
```

---

## 🔑 Environment Variables

Create a `.env` file:

```env
# Google Gemini API Key
GEMINI_API_KEY=your_google_gemini_api_key_here

# OR OpenAI
OPENAI_API_KEY=your_openai_api_key_here
```

---

## 🚀 Running the Chatbot

```bash
python chatbot.py
```

**Example interaction:**
```
You: What is dependency injection in Laravel?
Bot: Dependency injection in Laravel is a technique where...

You: Explain Python list comprehensions
Bot: List comprehensions provide a concise way to create lists...
```

---

## 📂 Adding Your Own Knowledge

Simply add `.txt` or `.pdf` files to the `ai_data/` directory:

```bash
cp your_document.pdf ai_data/
cp your_notes.txt ai_data/
python chatbot.py
```

The chatbot will automatically include your new files in its knowledge base.

---

## 📦 Dependencies

```txt
google-generativeai
python-dotenv
pypdf2
sentence-transformers
```

> Install via: `pip install -r requirements.txt`

---

## 🗺️ Future Improvements

- [ ] Web UI (Flask / Streamlit)
- [ ] Qdrant / ChromaDB vector store integration
- [ ] Multi-turn conversation memory
- [ ] Support for DOCX, CSV, and web URLs
- [ ] REST API endpoint

---

## 📄 License

This project is licensed under the **MIT License** — see [LICENSE](LICENSE) for details.

---

## 👤 Author

**Chirag Koshiya**
- GitHub: [@chiragkoshiya](https://github.com/chiragkoshiya)
- Email: [koshiyachirag0000@gmail.com](mailto:koshiyachirag0000@gmail.com)

---

> ⭐ Star this repo if it helped you!
