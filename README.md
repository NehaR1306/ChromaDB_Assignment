# 📌 ChromaDB LLM Performance Comparison using RAG

## 📖 Overview

This project implements a **Retrieval-Augmented Generation (RAG)** system using **ChromaDB** to compare the performance of two local Large Language Models (LLMs) on resume data.

The system retrieves relevant resume content using semantic similarity search and generates answers using different LLMs. The models are evaluated based on response time and answer completeness.

---

## 🎯 Objective

To compare the performance of two local LLMs using:

- Vector-based semantic retrieval (ChromaDB)
- Resume dataset (PDF format)
- Retrieval-Augmented Generation (RAG)
- Performance metrics such as response time and output length

---

## 🏗️ Architecture

1. Resume PDFs → Text Extraction  
2. Text Chunking  
3. Embedding Generation (Sentence Transformers)  
4. Storage in ChromaDB (Vector Database)  
5. Query → Similarity Search  
6. Retrieved Context → LLM  
7. Generated Answer  
8. Performance Comparison  

---

## 🛠️ Technologies Used

- Python
- Google Colab
- LangChain
- ChromaDB
- Sentence Transformers (`all-MiniLM-L6-v2`)
- HuggingFace Transformers
- FLAN-T5 Small
- Tiny-T5
- Pandas

---

## 📂 Dataset

Resume PDFs were used as the dataset.  
Due to computational constraints, a subset of 30 resumes was used for embedding and indexing.

---

## ⚙️ Implementation Steps

### 1️⃣ Install Dependencies

```bash
pip install langchain langchain-community chromadb sentence-transformers transformers torch pandas numpy pypdf

2️⃣ Extract Resume Text

PDF resumes are converted into plain text

Saved as resumes.csv

3️⃣ Create Embeddings

Model: all-MiniLM-L6-v2

Text is chunked using RecursiveCharacterTextSplitter

4️⃣ Store in ChromaDB

Vector database created using embeddings

Similarity search enabled

5️⃣ Implement RAG

Retrieve top-k relevant chunks

Inject retrieved context into LLM prompt

Generate final answer

6️⃣ Compare LLMs

Models Compared:

FLAN-T5 Small

Tiny-T5

📊 Evaluation Metrics

Response Time (seconds)

Answer Length (proxy for completeness)

Contextual relevance

📈 Results

FLAN-T5 Small generated more detailed responses.

Tiny-T5 produced faster but shorter answers.

RAG significantly improved relevance by grounding responses in retrieved resume data.

🧠 What is RAG?

Retrieval-Augmented Generation (RAG) combines:

Retrieval: Fetching relevant documents from a vector database

Generation: Using an LLM to generate responses based on retrieved context

This reduces hallucination and improves factual accuracy.

🚀 How to Run

Upload resume dataset (ZIP or PDFs)

Extract text

Create embeddings and ChromaDB vector store

Run LLM comparison script

View results in results.csv

📌 Conclusion

This project demonstrates how RAG improves LLM performance by grounding model outputs in relevant document context. The comparison highlights the trade-off between model quality and computational efficiency.

👩‍💻 Author

Neha R
B.E. Information Science and Engineering


---

# ✅ What To Upload to GitHub

Upload:

- `chromadb_llm_rag_assignment.ipynb`
- `README.md`
- (Optional) `results.csv`

---

If you want, I can also give:

- ⭐ Professional GitHub description line
- 📌 Short LinkedIn project description
- 📝 Resume project bullet points
- 🎓 Viva explanation script

Tell me what you want next 😊
