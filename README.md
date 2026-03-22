📄 RAG PDF Question Answering System

This project is a Retrieval-Augmented Generation (RAG) based application that allows users to upload a PDF and ask questions about its content.

It uses LLMs + Vector Database + FastAPI to provide intelligent answers from documents.

🚀 Features
📤 Upload PDF files
📚 Extract and split document content
🔍 Semantic search using embeddings
🤖 Generate answers using LLM
⚡ Fast API-based backend
💾 Local vector storage using FAISS
🛠️ Tech Stack
Backend: FastAPI
LLM Framework: LangChain
Embeddings: HuggingFace (all-MiniLM-L6-v2)
Vector DB: FAISS
LLM: HuggingFace (GPT-2)
Server: Uvicorn
📁 Project Structure
RAG_Project/
│── app.py              # FastAPI main app
│── rag_utils.py        # Core RAG logic
│── data/               # Uploaded PDFs
│── __pycache__/
⚙️ Installation
1. Clone repository
git clone <your-repo-link>
cd RAG_Project
2. Install dependencies
pip install fastapi uvicorn langchain langchain-community transformers sentence-transformers faiss-cpu
▶️ Run the Server
uvicorn app:app --reload

Open in browser:

http://127.0.0.1:8000/docs
📌 API Endpoints
🔹 Upload PDF
POST /upload/
Upload any PDF file
🔹 Ask Question
GET /ask/?query=your_question

Example:

What is AWS?
🧠 How It Works
Upload PDF
Extract text using PyPDFLoader
Split into chunks
Convert chunks into embeddings
Store in FAISS vector DB
Retrieve relevant chunks based on query
Pass context to LLM
Generate answer
⚠️ Important Notes
Only text-based PDFs are supported
Avoid scanned/image PDFs
First query may be slow (model loading)
Uses local LLM (GPT-2), so answers may be basic
🧪 Example Use Case

Upload:

AWS notes PDF

Ask:

What is AWS?

👉 System returns answer from your document

📚 What You Learn
RAG Architecture
Document Processing
Vector Databases
LLM Integration
API Development
Real-world debugging
🔮 Future Improvements
Use better LLM (OpenAI / Mistral)
Add chat UI
Support multiple PDFs
Improve answer accuracy
Add authentication
👨‍💻 Author

Ansh Patel
B.Tech Computer Engineering
