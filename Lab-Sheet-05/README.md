Lab Sheet 05 – RAG Architecture

Module Information

- Module:PUSL 3205 – Large Language Models and Generative AI
- Lab Sheet:05
- Topic:Retrieval-Augmented Generation (RAG) Architecture

Introduction

This practical focuses on developing a Retrieval-Augmented Generation (RAG) application using Python, LangChain, Ollama, ChromaDB, and Streamlit.

RAG combines information retrieval with Large Language Models (LLMs). It allows the model to retrieve relevant information from external documents and generate answers based on the retrieved content.

The application is designed to read university PDF documents and answer user questions using the information contained in those documents.

Objectives

- Understand the RAG architecture.
- Set up a Python virtual environment.
- Install and configure the required libraries.
- Run an LLM locally using Ollama.
- Use ChromaDB as a vector database.
- Build a document ingestion process.
- Develop a RAG pipeline.
- Create a chat interface using Streamlit.
- Allow users to upload PDF documents and ask questions.

Tools and Technologies

- Python 3.12
- LangChain
- Ollama
- Llama 3.2 3B
- Qwen3 Embedding 0.6B
- ChromaDB
- Streamlit
- PyMuPDF
- Sentence Transformers

Practical Activities

1. Set Up Python Environment

Create a project folder and navigate to it using the terminal.

Create a virtual environment:

bash
py -3.12 -m venv rag_env

Activate the virtual environment:

powershell
.\rag_env\Scripts\Activate.ps1

2. Install Required Libraries

Upgrade pip:

bash
python -m pip install --upgrade pip


Install the required libraries:

bash
pip install langchain langchain-community langchain-ollama langchain-chroma chromadb streamlit pymupdf python-docx sentence-transformers python-dotenv


3. Check ChromaDB Installation

Run the following command:

bash
python -c "import chromadb; print('ChromaDB installed successfully')"

Save the project dependencies:

bash
pip freeze > requirements.txt


4. Install and Configure Ollama

Install Ollama and download the required language model.

The practical uses:

- LLM:Llama 3.2 3B
- Embedding Model:Qwen3 Embedding 0.6B
- Vector Database:ChromaDB

Check whether the Ollama service is running:

text
http://localhost:11434


5. Build Document Ingestion

Create and run the `ingest.py` file.

The ingestion process reads PDF documents, extracts their text, splits the content into smaller chunks, generates embeddings, and stores them in ChromaDB.

6. Build the RAG Pipeline

Create and run the `rag_pipeline.py` file.

The RAG pipeline retrieves relevant document content from ChromaDB and provides it to the LLM to generate answers based on the retrieved information.

7. Create a Chat Interface

Build a small chat window using Streamlit.

The interface allows users to enter questions and receive answers generated from the uploaded or stored documents.

8. Modify the Application

Modify the application to support multiple PDF documents.

The improved application should:

- Read multiple PDF files.
- Allow users to upload their own PDF documents.
- Extract and process PDF content.
- Store document embeddings in ChromaDB.
- Answer questions using the uploaded documents.
- Provide relevant answers based on document content.

Group Activity

Project Title

From Naive RAG to Intelligent University Knowledge Retrieval

Background

A basic RAG application has been developed using Python, LangChain, ChromaDB, Ollama, and Streamlit.

However, the existing system uses fixed-size text chunking, dense vector retrieval, and top-k similarity search.

The group activity focuses on improving at least one limitation of the existing RAG system using an advanced RAG architecture.

Group Challenges

1. Group 1 – Hybrid Retrieval and Reranking
   - Implement BM25 and vector retrieval.
   - Apply rank fusion and reranking.
   - Compare Recall@5, MRR, answer correctness, and latency.

2. Group 2 – Context-Aware / Hierarchical RAG
   - Compare fixed-size chunking and section-based chunking.
   - Implement parent-child retrieval.
   - Evaluate retrieval for long academic documents.

3. Group 3 – Corrective and Evidence-Verified RAG
   - Develop a retrieval-quality checker.
   - Implement a retry mechanism.
   - Reduce unsupported answers and improve answer reliability.

4. Group 4 – Knowledge Graph RAG
   - Extract entities such as programmes, modules, prerequisites, and departments.
   - Build a knowledge graph.
   - Evaluate multi-hop academic questions.

5. Group 5 – Multilingual University RAG
   - Evaluate English, Sinhala, and Tamil questions.
   - Compare multilingual embeddings and translated queries.
   - Evaluate cross-lingual retrieval.

Expected Deliverables

- Working enhanced RAG application.
- Proposed architecture diagram.
- Source code and setup instructions.
- Evaluation dataset containing questions, reference answers, and supporting documents.
- Experimental results comparing baseline and proposed approaches.
- Technical report discussing methodology, findings, and limitations.
- Live demonstration.

Results and Screenshots

Add screenshots of the following:

1. Python environment setup.
2. Required library installation.
3. Ollama model configuration.
4. ChromaDB installation.
5. Document ingestion process.
6. RAG pipeline execution.
7. Streamlit chat interface.
8. PDF upload functionality.
9. Question-and-answer results.
10. Group activity implementation and evaluation.

Learning Outcomes

After completing this practical, students should be able to:

- Explain the RAG architecture.
- Develop document-based question-answering applications.
- Integrate LLMs with external documents.
- Use vector databases for information retrieval.
- Build applications using LangChain and Streamlit.
- Implement and evaluate advanced RAG architectures.
- Understand the trade-offs between retrieval quality, answer reliability, computational cost, and system complexity.

Conclusion

This practical demonstrates how Retrieval-Augmented Generation can be used to build intelligent document-based question-answering applications.

By integrating LangChain, Ollama, ChromaDB, and Streamlit, students gain practical experience in developing RAG systems. The group activity further explores advanced retrieval techniques to improve the performance and reliability of university knowledge assistants.
