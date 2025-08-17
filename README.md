"# naive-rag-together" 

# Naive RAG with Together AI

## 📌 Overview
This project demonstrates a **naive Retrieval-Augmented Generation (RAG) system** using:
- **Together AI** for embeddings and LLM completions
- **ChromaDB** for vector storage and semantic search
- **Text documents** loaded from a ZIP file

This is a **prototype implementation**, meaning it illustrates the basic RAG workflow but does **not include advanced retrieval optimizations, chunk reranking, or multi-step reasoning**.  

---

## ⚙️ Tools & Libraries Used
- **Together AI** – embeddings & LLM completions  
- **ChromaDB** – vector database for semantic search  
- **Python (Colab/Jupyter)** – development environment  
- **zipfile & os** – file extraction and management  

---

## 🚀 How It Works
1. **Extract ZIP Files**  
   - Load all text documents from a `.zip` archive.

2. **Split Documents**  
   - Break text into chunks (default: 1000 characters with 20 overlap) for embedding.

3. **Generate Embeddings**  
   - Use Together AI’s `BAAI/bge-base-en-v1.5` model to embed text chunks.

4. **Store in Vector Database**  
   - Store chunk embeddings and text in a persistent ChromaDB collection.

5. **Query & Generate Answers**  
   - Retrieve relevant chunks based on the user’s question.  
   - Generate concise answers using Together AI’s LLaMA model.  

> ⚠️ Note: This system is a **naive RAG prototype**. It works for demonstration purposes but lacks advanced features like chunk reranking, source tracking, or multi-step reasoning.

---

## ▶️ How to Run
1. Install dependencies:
   ```bash
   pip install together chromadb
