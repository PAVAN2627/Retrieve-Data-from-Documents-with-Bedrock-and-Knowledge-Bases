# Retrieve Data from Documents with Amazon Bedrock Knowledge Bases 🔎📄

This repository contains a complete implementation of **Workshop 2 — Retrieve Data from Documents with Amazon Bedrock Knowledge Bases**, as part of the AWS RAG (Retrieval-Augmented Generation) Workshop series.

It demonstrates how to:
- Upload documents (PDFs) into S3  
- Connect them as a Bedrock Knowledge Base data source  
- Ingest, chunk, embed, and index them into OpenSearch Serverless  
- Query the knowledge base using Bedrock's `retrieve` and `retrieve_and_generate` APIs  
- Build the foundation for a production-ready RAG pipeline  

---

## 🚀 Overview

Amazon Bedrock Knowledge Bases remove the complexity of building Retrieval-Augmented Generation systems by providing:
- Managed chunking  
- Managed embedding (Titan Embeddings V2)  
- Managed vector store (AOSS)  
- Built-in retrieval APIs  
- One-click ingestion pipelines  

This repository contains the **working notebook + one-cell ingestion code** used to retrieve insights from the **Amazon 2024 Annual Report PDF**.

---

## 📂 Repository Contents

### 📓 Notebooks

| File | Description |
|------|-------------|
| **`Workshop2_Retrieve_Data.ipynb`** | Main notebook for **Workshop 2** demonstrating end-to-end implementation. Covers:<br>- Setting up Bedrock Knowledge Base<br>- Uploading PDFs to S3<br>- Creating a knowledge base data source<br>- Ingesting and indexing documents into OpenSearch Serverless<br>- Querying using `retrieve` and `retrieve_and_generate` APIs<br>- Parsing and grounding responses with source citations |
| **`Building_Context_Aware_AI_Applications_with_RAG.ipynb`** | Advanced RAG concepts notebook covering:<br>- RAG fundamentals and architecture<br>- Retrieval strategies and optimization<br>- Embedding models and vector stores<br>- Query expansion and reranking techniques<br>- Building context-aware applications<br>- Real-world use cases and best practices |
| `README.md` | Comprehensive documentation for this repository. |

### 📁 Additional Files
- Sample PDFs (Amazon 2024 Annual Report or similar documents for testing)

---

## 🧩 Architecture

```
[ PDF Document ]
    │ Upload
    ▼
[ S3 Bucket ]
    │ Connected as Data Source
    ▼
[ Bedrock Knowledge Base ]
    │ Automatic pipeline:
    │ - Extract text
    │ - Chunk content
    │ - Generate embeddings
    │ - Index in AOSS
    ▼
[ OpenSearch Serverless Vector Store ]
    │
    ▼
Query → retrieve_and_generate → Grounded Answer
```

---

## ⚙️ Prerequisites

You must have:
- An AWS account  
- Bedrock model access enabled:  
  - **Titan Embeddings V2**  
  - **Claude 3 / Nova models**  
- IAM permissions for:  
  - S3  
  - Bedrock Agent Runtime  
  - Bedrock Knowledge Bases  
  - OpenSearch Serverless  

---

## 📝 How to Run This Project

### 1. Clone the repository
```bash
git clone https://github.com/PAVAN2627/Retrieve-Data-from-Documents-with-Bedrock-and-Knowledge-Bases.git
cd Retrieve-Data-from-Documents-with-Bedrock-and-Knowledge-Bases
```

### 2. Open the notebook
- Use SageMaker Studio / Jupyter / VSCode + AWS credentials

### 3. Update configuration fields
Replace with your values:

```python
AWS_REGION = "<your-region>"
KB_ID      = "<your-knowledge-base-id>"
DS_ID      = "<your-data-source-id>"
S3_BUCKET  = "<your-s3-bucket>"
```

### 4. Run the notebook
- Upload PDF → Start ingestion → Poll status → Query KB

### 5. Use the one-cell ingestion + query script
- Designed for fast testing.

---

## 🧪 Output Example

Sample answer retrieved from the Amazon Annual Report:

```
- Revenue grew 11% YoY
- AWS revenue increased 19%
- Operating income improved 86%
- Free cash flow increased from $35.5B to $36.2B
```

This confirms that the ingestion + retrieval + grounding pipeline works end-to-end.

---

## 📚 Workshop Modules Covered

This repo is connected to the full AWS RAG Workshop series, including:

- **Module 1** – RAG Concepts
- **Module 2** – Optimizing Accuracy
- **Module 3** – Responsible AI
- **Module 4** – Multi-Modal RAG
- **Module 5** – Structured RAG
- **Module 6** – Graph RAG

**Your implementation belongs to:**

✔ **Workshop 2: Retrieve Data from Documents with Bedrock Knowledge Bases**

---

## 🛠️ Technologies Used

- Amazon Bedrock
- Bedrock Knowledge Bases
- Titan Embeddings V2
- Claude 3 Models
- AWS S3
- OpenSearch Serverless (Vector Search)
- Python / Boto3
- Jupyter Notebook

---

## 📌 Folder Structure

```
Retrieve-Data-from-Documents-with-Bedrock-and-Knowledge-Bases/
│
├── Workshop2_Retrieve_Data.ipynb
├── Building_Context_Aware_AI_Applications_with_RAG.ipynb
├── README.md
└── (Any additional assets or PDFs)
```

---

## 🔮 Future Enhancements

- Add multi-modal ingestion (images, audio, scanned PDFs)
- Integrate Guardrails for safe responses
- Add metadata-based structured RAG filtering
- Implement hybrid vector + graph retrieval
- Build a Streamlit / React UI for querying the KB

---

## 📄 License

This project is open-source under the **MIT License**.
Feel free to fork, modify, and extend.

---

## ⭐ Show Your Support

If this repository helped you, please **star the repo ⭐** on GitHub — it motivates future improvements!

---

**Happy coding! 🚀**
