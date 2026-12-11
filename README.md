
# 🤖 Intelligent PDF Question Answering System Using RAG

![Python](https://img.shields.io/badge/Python-3.11-blue)
![LangChain](https://img.shields.io/badge/LangChain-RAG-green)
![IBM](https://img.shields.io/badge/IBM-watsonx.ai-blue)
![ChromaDB](https://img.shields.io/badge/VectorDB-ChromaDB-orange)
![Gradio](https://img.shields.io/badge/UI-Gradio-yellow)
![Status](https://img.shields.io/badge/Status-Prototype-success)

## 📌 Project Overview

An intelligent document question-answering application built using Retrieval-Augmented Generation (RAG), LangChain, and IBM watsonx.ai.

The application enables users to upload PDF documents, ask natural language questions, and receive context-aware answers by combining semantic information retrieval with Large Language Models (LLMs).

This project demonstrates an end-to-end Generative AI pipeline integrating document processing, text chunking, vector embeddings, similarity search, and natural language generation through an interactive Gradio interface.

## 🎯 Project Objectives

- Build an end-to-end Retrieval-Augmented Generation pipeline.
- Extract and process textual information from PDF documents.
- Generate semantic embeddings using IBM Granite.
- Store and retrieve document embeddings using ChromaDB.
- Generate context-aware responses using a Mistral LLM.
- Develop an interactive web-based question-answering interface.

## ✨ Key Features

- PDF document upload and text extraction
- Recursive text chunking
- Multilingual vector embeddings
- Semantic similarity search
- Context-aware question answering
- Vector database integration
- Interactive Gradio interface
- End-to-end RAG workflow

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[PDF Document Upload] --> B[PyPDFLoader]
    B --> C[Text Splitting]
    C --> D[IBM Granite Embeddings]
    D --> E[ChromaDB Vector Store]
    F[User Question] --> G[LangChain Retriever]
    E --> G
    G --> H[Relevant Document Chunks]
    H --> I[RetrievalQA Chain]
    F --> I
    I --> J[Mistral LLM]
    J --> K[Generated Answer]
    K --> L[Gradio Interface]
```

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python 3.11 | Core programming language |
| LangChain | RAG pipeline orchestration |
| IBM watsonx.ai | Foundation model integration |
| Mistral Small 3.1 24B | Answer generation |
| IBM Granite Embedding 278M | Text embedding generation |
| ChromaDB | Vector storage and retrieval |
| PyPDFLoader | PDF document extraction |
| Gradio | Interactive user interface |
| NLP | Natural language processing |

## ⚙️ How It Works

### 1. Document Loading

PDF documents are uploaded through the Gradio interface and processed using LangChain's PyPDFLoader.

### 2. Text Splitting

The extracted document content is divided into smaller chunks using RecursiveCharacterTextSplitter.

- Chunk size: 1000 characters
- Chunk overlap: 200 characters

This helps preserve contextual information across document segments.

### 3. Embedding Generation

Text chunks are converted into numerical vector representations using the IBM Granite multilingual embedding model.

Model:

`ibm/granite-embedding-278m-multilingual`

### 4. Vector Database

The generated embeddings are stored in ChromaDB, enabling semantic similarity-based document retrieval.

### 5. Document Retrieval

The LangChain retriever identifies relevant document chunks based on the user's natural language question.

### 6. Answer Generation

The retrieved document context and user query are passed to the RetrievalQA chain.

The application uses the following foundation model:

`mistralai/mistral-small-3-1-24b-instruct-2503`

Model configuration:

- Temperature: 0.5
- Maximum new tokens: 256
- Chain type: stuff

### 7. User Interface

Gradio provides an interactive interface for uploading PDF documents, entering questions, and displaying generated answers.

## 📂 Recommended Project Structure

```text
rag-pdf-question-answering-chatbot/
│
├── qabot.py
├── requirements.txt
├── README.md
├── .gitignore
│
├── screenshots/
│   ├── pdf_loader.png
│   ├── code_splitter.png
│   ├── embedding.png
│   ├── vectordb.png
│   ├── retriever.png
│   └── QA_bot.png
│
└── sample_documents/
    └── RAG_Test_Document.pdf
```

## 🚀 Installation and Setup

### Prerequisites

- Python 3.11
- IBM watsonx.ai access
- Valid IBM Cloud credentials and project ID for execution outside Skills Network Labs

### Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/rag-pdf-question-answering-chatbot.git

cd rag-pdf-question-answering-chatbot
```

### Step 2: Create a Virtual Environment

```bash
python3.11 -m venv my_env
```

Activate the environment on macOS or Linux:

```bash
source my_env/bin/activate
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Configure IBM watsonx.ai

Configure valid IBM watsonx.ai credentials and a project ID before running the application outside the Skills Network environment.

Do not commit API keys or other sensitive credentials to GitHub.

### Step 5: Run the Application

```bash
python3.11 qabot.py
```

Open the application in your browser:

```text
http://localhost:7860
```

## 📸 Application Demo

### RAG Question Answering Interface

![QA Bot Interface](screenshots/QA_bot.png)

### Example Query

**Question:**

What is RAG?

**Generated Answer:**

Retrieval-Augmented Generation (RAG) is a framework that integrates external knowledge retrieval with generative models to improve factual accuracy and contextual relevance. It combines information retrieval with text generation, where a retriever finds relevant passages in a document, and a language model uses those passages to answer questions.

## 🧪 Testing and Results

| Test Case | Result |
|---|---|
| Application launch | Successful |
| PDF file upload | Successful |
| Small readable PDF processing | Successful |
| Question submission | Successful |
| Answer generation | Successful |
| Research paper question answering | Requires improvement |

The prototype successfully generated a relevant answer from a small, readable PDF document. Testing with a research paper revealed PDF parsing and retrieval limitations that require further investigation.

Formal retrieval accuracy, faithfulness, and latency benchmarks have not yet been conducted.

## 🌍 Potential Use Cases

- Research paper question answering
- Educational AI assistants
- Enterprise knowledge assistants
- Technical documentation assistants
- Customer support knowledge systems
- Academic document analysis

## ⚠️ Current Limitations

- Supports single PDF uploads.
- Performance depends on document quality and text extractability.
- Scanned PDFs may require OCR.
- Large or structurally complex PDFs may cause retrieval issues.
- Generated answers depend on the relevance of retrieved chunks.
- Requires access to IBM watsonx.ai services.

## 🔮 Future Enhancements

- [ ] Multi-document RAG
- [ ] OCR-based scanned PDF processing
- [ ] Hybrid search using BM25 and vector similarity
- [ ] Source citations and page references
- [ ] Advanced document reranking
- [ ] Conversational memory
- [ ] Agentic RAG using LangGraph
- [ ] RAG evaluation using RAGAS
- [ ] FastAPI backend integration
- [ ] LangSmith observability
- [ ] Docker containerization
- [ ] Cloud deployment

## 📚 Learning Outcomes

Through this project, I gained hands-on experience in:

- Generative AI application development
- Large Language Model integration
- Retrieval-Augmented Generation
- Semantic search and vector databases
- Document processing and text chunking
- Prompt-based question answering
- LangChain pipeline development
- Interactive AI application development

## 👩‍💻 Author

**Anuksha Karthik**

- M.Tech Data Science — SRM Institute of Science and Technology
- B.Tech Artificial Intelligence and Data Science
- Aspiring Generative AI and LLM Engineer

### Areas of Interest

Generative AI | Large Language Models | Agentic AI | Retrieval-Augmented Generation | Machine Learning | Deep Learning

---

⭐ If you find this project useful, consider starring the repository.
