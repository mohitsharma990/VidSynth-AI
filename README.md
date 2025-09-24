# VidSynth AI 🎬🤖  
*A YouTube Content Synthesizer powered by RAG (LangChain + Gemini + ChromaDB)*  

[![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white)](https://streamlit.io/)  
[![LangChain](https://img.shields.io/badge/LangChain-0D9488?logo=python&logoColor=white)](https://www.langchain.com/)  
[![Google Gemini](https://img.shields.io/badge/Google-Gemini-blue?logo=google)](https://ai.google/)  
[![ChromaDB](https://img.shields.io/badge/VectorDB-Chroma-green)](https://www.trychroma.com/)  

---

## 📌 Overview
**VidSynth AI** is a Retrieval-Augmented Generation (RAG) application that transforms **any YouTube video** into:  
- 📑 **Structured notes & key topics** → concise, bulleted summaries for fast learning.  
- 💬 **Interactive Q&A chatbot** → ask natural-language questions about the video and get context-grounded answers.  

This project integrates **LangChain**, **Google Gemini (LLM + embeddings)**, and **ChromaDB** with a simple **Streamlit UI**.  

---

## 🚀 Features
- **Transcript Extraction**: Fetches transcripts directly from YouTube videos.  
- **Multi-language Support**: Auto-translates non-English transcripts into English using Gemini.  
- **Structured Notes**: Summarizes transcripts into well-organized bullet points with subheadings.  
- **Key Topics Extraction**: Identifies 5 major topics from the video.  
- **RAG-based Q&A**:  
  - Splits transcripts into overlapping chunks.  
  - Generates embeddings with Gemini.  
  - Stores/retrieves context with ChromaDB.  
  - Answers user questions strictly based on retrieved context.  
- **Interactive Streamlit UI**:  
  - Choose between “📑 Notes for You” or “💬 Chat with Video”.  
  - Multi-turn chat history preserved across queries.  

---

## 🏗️ System Architecture
```
YouTube URL + Language Code
            │
            ▼
     Transcript Fetch
            │
  ┌─────────┴─────────┐
  │ Translate (if non-en) │
  └─────────┬─────────┘
            ▼
       Chunk Transcript
            │
            ▼
 Generate Embeddings (Gemini)
            │
            ▼
     Store in ChromaDB
            │
   ┌────────┴─────────┐
   │                  │
 Notes Mode       Chat Mode
 (Gemini LLM)     (RAG Retrieval → Gemini)
```

---

## ⚙️ Tech Stack
- **Frontend/UI**: [Streamlit](https://streamlit.io/)  
- **LLM & Embeddings**: [Google Gemini](https://ai.google/) (via LangChain integration)  
- **Vector Store**: [ChromaDB](https://www.trychroma.com/)  
- **Orchestration**: [LangChain](https://www.langchain.com/)  
- **Transcript Fetch**: [youtube-transcript-api](https://pypi.org/project/youtube-transcript-api/)  
- **Language Translation, Notes, Topics**: Prompted Gemini models  

---

## 📂 Project Structure
```
VidSynth-AI/
│── app.py                   # Streamlit UI
│── supporting_functions.py  # Core ML pipeline (transcript, translation, RAG, notes)
│── requirements.txt         # Dependencies
│── README.md                # Project documentation
```

---

## 🛠️ Installation & Setup

### 1. Clone the repo
```bash
git clone https://github.com/mohitsharma990/VidSynth-AI.git
cd VidSynth-AI
```

### 2. Create virtual environment & install dependencies
```bash
python3 -m venv venv
source venv/bin/activate   # Mac/Linux
venv\Scripts\activate      # Windows

pip install -r requirements.txt
```

### 3. Set up environment variables
Create a `.env` file in the root folder with:
```
GEMINI_API_KEY=your_google_gemini_api_key
```

### 4. Run Streamlit app
```bash
streamlit run app.py
```

---

## 🎮 Usage
1. Enter a **YouTube video URL** in the sidebar.  
2. Provide the **video language code** (`en`, `hi`, `es`, `fr`, etc.).  
3. Select a mode:  
   - **Notes for You** → get important topics + structured notes.  
   - **Chat with Video** → ask any questions about the video.  
4. Enjoy interactive outputs!  

---

## 📊 Example Output
**Input Video**: A 20-min ML tutorial (Hindi)  
- **Notes for You** → auto-translated to English, then summarized into bulleted notes.  
- **Chat with Video** → ask: *“What’s explained at 12:30?”* → Answer grounded in transcript, citing relevant context.  

---

## 🔮 Future Improvements
- Add **timestamped citations** for answers.  
- Cache embeddings per video to reduce recomputation costs.  
- Integrate **Whisper ASR** when transcripts are unavailable.  
- Enable **export options** (Markdown/PDF notes).  
- Deploy on cloud (Docker + CI/CD).  

---

## 📜 License
MIT License — feel free to fork, modify, and build on top of this project.  

---

## 👨‍💻 Author
**Mohit Sharma**  
[GitHub](https://github.com/mohitsharma990) | [LinkedIn](https://www.linkedin.com/in/mohitsharma990)  
