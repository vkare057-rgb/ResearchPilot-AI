# ResearchPilot-AI
AI-powered research paper assistant with PDF question answering
# ResearchPilot AI

A local AI-powered research PDF question-answering assistant.

## Overview
Upload a research PDF, ask a question, and receive an
answer based on relevant document excerpts with page references.

## Features
- PDF upload and text extraction
- Text chunking and keyword-based retrieval
- Question answering using a local LLM
- Page references for checking answers
- Interactive Streamlit interface

## Tech Stack
- Python
- Streamlit
- PyPDF
- Ollama
- Qwen 2.5 7B
- Requests

## How to Run Locally

### Prerequisites
- Python
- Ollama installed and running

### Setup
1. Clone this repository and open the project folder.
2. Install dependencies:
   `pip install -r requirements.txt`
3. Download the model:
   `ollama pull qwen2.5:7b`
4. Start the application:
   `streamlit run app_local.py`
5. Upload a text-based PDF and ask a question.

## Limitations
- Scanned PDFs may require OCR.
- Keyword retrieval may miss relevant passages.
- AI-generated answers should be verified against the PDF.
- Local inference speed depends on hardware.

## Future Improvements
- Semantic retrieval using embeddings
- Cloud deployment
- Answer quality evaluation
Project Demo

Watch the ResearchPilot AI demo video:

"▶ Watch Project Demo on YouTube" (https://youtu.be/bst2ATOexGM)

