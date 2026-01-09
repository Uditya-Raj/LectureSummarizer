# 📚 LectureSummarizer — AI-Powered Lecture Transcriber & Summarizer

**LectureSummarizer** is an AI-powered open-source tool that **transcribes lecture audio and generates concise summaries** to help students quickly review key points from recorded lectures and videos.



---

## 🚀 Project Overview

In today’s learning environment, students often struggle to take meaningful notes from long lectures or video sessions. **LectureSummarizer** solves this by providing automated, high-quality summaries using advanced speech recognition and text generation models.

Key features include:

- 🗣️ **Accurate Speech-to-Text Transcription** using OpenAI Whisper  
- 🤖 **Concise Summaries** using LLaMA 2 / Language Model  
- 🧠 **Interactive Gradio Interface** for uploading lectures and viewing results  
- 📥 Supports audio from local files or lecture recordings  
- 📌 Lightweight and Python-based — easy to customize and extend

This tool is ideal for students, educators, and self-learners who want to **save time on note-taking and focus on understanding** the core ideas.

---

## 🧠 How It Works

1. **Upload a lecture audio/video**  
2. Speech is transcribed into text with **OpenAI Whisper**  
3. The raw text is passed to a language model (e.g., **LLaMA 2**)  
4. A **concise summary** is generated automatically  
5. View results via an easy Gradio UI

> This project leverages OpenAI APIs and large language models to provide quality summaries with minimal user effort. :contentReference[oaicite:1]{index=1}

---

## 📦 Installation

```bash
git clone https://github.com/Uditya-Raj/LectureSummarizer.git
cd LectureSummarizer

# create environment
python -m venv venv
source venv/bin/activate     # macOS/Linux
venv\Scripts\activate        # Windows

# install dependencies
pip install -r requirements.txt
