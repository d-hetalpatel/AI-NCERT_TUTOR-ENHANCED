# AI-NCERT_TUTOR-ENHANCED
Enhanced version of AITUTOR
📘 NCERT AI Tutor: Retrieval-Augmented Generation for Education
NCERT AI Tutor is an intelligent RAG (Retrieval-Augmented Generation) application designed to provide grounded, textbook-accurate answers for Class 11 & 12 Humanities and Commerce subjects. By combining FAISS vector search with local LLM generation, it ensures students get answers directly from official NCERT sources.

🚀 Key Features
Deep PDF Parsing: Uses PyMuPDF with vertical banding to accurately extract text from complex textbook layouts (sidebars, boxes, and multi-column text).

Multi-Stage Retrieval: Implements HyDE (Hypothetical Document Embeddings) to improve search relevance and a Cross-Encoder Reranker to select the top 3 most relevant passages.

Automatic Context Detection: Automatically identifies the subject (Economics, Polity, etc.) and class level from the user's question.

Privacy-First: Designed to run locally using TinyLlama-1.1B, ensuring data stays on your machine.

Source Transparency: Every answer is accompanied by the exact textbook "snippets" used, including chapter and page context.

🛠️ Technical Architecture
The system follows a modular pipeline to move from a raw PDF to a synthesized answer:

Ingestion: Recursive ZIP extraction and PDF text cleaning.

Indexing: Text is split into 1800-character chunks and embedded using all-MiniLM-L6-v2.

Storage: Vectors are stored in a FAISS FlatIP index for sub-millisecond retrieval.

Generation: A grounded prompt is fed to TinyLlama to generate an answer based only on the retrieved context.

📈 Current Performance & Improvement Scope
The current version (v1.0) serves as a functional baseline. Internal testing shows a 30% hallucination rate—primarily due to the limited reasoning capabilities of the 1.1B parameter model.

Roadmap for v2.0
To reduce hallucinations to <5%, the following improvements are in scope:

Model Upgrade: Transition to Llama-3.2-3B or Gemma-2-2B for superior instruction following.

Self-Correction Loop: Implementing a "Critic" agent that verifies if the generated answer is supported by the source text before displaying it to the user.

Hybrid Search: Merging BM25 keyword search with semantic search to better handle specific academic terminology.

Parent Document Retrieval: Providing the LLM with broader context (surrounding paragraphs) while maintaining precise, small-chunk retrieval.

📦 Installation & Setup
Clone the repository:

Bash

git clone https://github.com/your-username/ncert-ai-tutor.git
cd ncert-ai-tutor
Install dependencies:

Bash

pip install streamlit torch transformers faiss-cpu sentence-transformers pymupdf gdown langchain-text-splitters
Run the Application:

Bash

streamlit run app.py
🛡️ Disclaimer
This tool is an AI research project and should be used as a study aid. Always verify important facts directly from the printed NCERT textbooks.
