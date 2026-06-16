 Legal RAG Assistant — Indian Law AI
Retrieval-Augmented Generation (RAG) over Indian legal documents using FAISS vector search and open-source LLMs. Built and executed on Kaggle Notebooks.

📌 Overview

This project builds an AI-powered legal assistant that can answer queries about Indian laws by retrieving the most relevant legal sections from a vector database and generating grounded answers using a language model.

Instead of hallucinating answers, the system:


Searches a pre-built FAISS index of legal text chunks
Retrieves the top-K most semantically similar sections
Feeds them as context to an LLM for accurate, citation-grounded answers

📚 Laws Covered

LawFull NameBNSBharatiya Nyaya Sanhita, 2023BNSSBharatiya Nagarik Suraksha Sanhita, 2023BSABharatiya Sakshya Adhiniyam, 2023IPCIndian Penal Code


🏗️ Project Structure

Legal_Doc_RAG/
│
├── LegalLawAI/                   # Raw PDF files of Indian laws
│   ├── BNS.pdf
│   ├── BNSS.pdf
│   ├── BSA.pdf
│   └── IPC-1.pdf
│
├── pdf_to_text/
│   ├── Laws_structured.json      # Parsed legal text (Law → Chapter → Content)
│   ├── faiss_index.faiss         # Pre-built FAISS HNSW vector index
│   └── faiss_metadata.json       # Chunk metadata (id, law, chapter, text)
│
├── pdf_extraction.py             # Step 1 — Extract & structure text from PDFs
├── faiss_embeding.py             # Step 2 — Embed chunks & build FAISS index
├── app.py                        # Step 3 — RAG query pipeline (local, Ollama)
├── legal_rag_kaggle.ipynb        # ✅ Kaggle Notebook (Flan-T5, no Ollama needed)
└── requirements.txt


⚙️ Pipeline

PDF Files
   │
   ▼
pdf_extraction.py          ← PyMuPDF extracts text, regex parses chapters
   │
   ▼
Laws_structured.json       ← { "Law Name": { "CHAPTER I": "..text.." } }
   │
   ▼
faiss_embeding.py          ← Chunks text → encodes with all-MiniLM-L6-v2
   │                          → builds FAISS HNSW index (dim=384)
   ▼
faiss_index.faiss          ← Pre-built vector store (ready to query)
faiss_metadata.json
   │
   ▼
Query → Embed → FAISS Search → Retrieve Top-K Chunks → LLM → Answer


🚀 Run on Kaggle (Recommended)


No GPU or local setup needed. Run entirely free on Kaggle.



Step 1 — Upload Dataset


Go to kaggle.com/datasets → New Dataset
Upload Legal_Doc_RAG.zip
Set slug to legal-doc-rag


Step 2 — Import Notebook


Go to kaggle.com/code → New Notebook → Import
Upload legal_rag_kaggle.ipynb
In the right panel → Add Data → attach your legal-doc-rag dataset


Step 3 — Run All Cells

The notebook will:


Install dependencies (faiss-cpu, sentence-transformers, transformers)
Load the FAISS index and metadata
Load google/flan-t5-large from HuggingFace
Run sample legal queries
Launch an interactive query loop



💻 Run Locally

Prerequisites

bashpip install -r requirements.txt

Step 1 — Extract text from PDFs

bashpython pdf_extraction.py
# Output: pdf_to_text/Laws_structured.json

Step 2 — Build FAISS index

bashpython faiss_embeding.py
# Output: pdf_to_text/faiss_index.faiss
#         pdf_to_text/faiss_metadata.json

Step 3 — Run the assistant (requires Ollama)

bash# Install Ollama: https://ollama.com
ollama pull deepseek-r1:1.5b
python app.py


Note: The Kaggle notebook replaces Ollama with google/flan-t5-large so it runs without any local model setup.




🧠 Tech Stack

ComponentToolPDF ParsingPyMuPDF (fitz)Text ChunkingLangChain RecursiveCharacterTextSplitterEmbeddingssentence-transformers / all-MiniLM-L6-v2Vector StoreFAISS — IndexHNSWFlat (dim=384, M=32)LLM (local)Ollama — deepseek-r1:1.5bLLM (Kaggle)google/flan-t5-large (HuggingFace)NotebookKaggle Notebooks (free CPU/GPU)


💬 Example Queries

Q: What is the punishment for murder under BNS?
Q: What are the rights of an arrested person under BNSS?
Q: What constitutes theft under Indian law?
Q: Explain the provisions for bail in criminal proceedings.
Q: What are the definitions under the Bharatiya Sakshya Adhiniyam?


📊 Index Statistics

MetricValueEmbedding modelall-MiniLM-L6-v2Embedding dimension384Index typeFAISS HNSW (M=32)Chunk size200 wordsChunk overlap50 words


🔧 Configuration

ParameterDefaultDescriptiontop_k5Number of chunks retrieved per querychunk_size200Words per text chunkchunk_overlap50Overlap between consecutive chunksmax_new_tokens300LLM answer length limitLLM_MODEL_NAMEflan-t5-largeSwap for better models

Upgrade LLM on Kaggle (change one line in notebook):

pythonLLM_MODEL_NAME = "google/flan-t5-xl"        # Better, needs ~6 GB RAM
LLM_MODEL_NAME = "mistralai/Mistral-7B-Instruct-v0.2"  # Best (needs GPU)


📄 Requirements

torch
faiss-cpu
sentence-transformers
numpy
PyMuPDF
langchain
transformers
accelerate
ollama          # Only for local app.py


📝 License

This project is licensed under the MIT License.

FAISS by Meta AI
Sentence Transformers
HuggingFace Transformers
Ollama
Kaggle — for free notebook compute
