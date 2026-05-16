# Multimodal RAG Pipeline for Document Analysis

This project implements a sophisticated Retrieval-Augmented Generation (RAG) pipeline designed to process and understand complex documents containing text, tables, and images. It leverages state-of-the-art AI models to create rich, searchable summaries of content and generate precise answers to user queries based on the document's multimodal information.

## 🚀 Key Features

- **Multimodal Document Processing**: Ingests PDF documents and intelligently extracts text, tables, and images.
- **AI-Enhanced Summarization**: Uses a vision-capable Large Language Model (LLM) to generate detailed, searchable descriptions of document chunks, even those with mixed content types.
- **Advanced Retrieval**: Employs a hybrid retrieval strategy, combining dense vector search (ChromaDB with HuggingFace embeddings) with keyword-based search (BM25) for robust and accurate information retrieval.
- **Precise Answer Generation**: Generates context-aware answers by feeding the retrieved multimodal content (text, tables, and images) into an LLM, ensuring answers are grounded in the provided documents.
- **Modular Pipeline**: The entire process is broken down into a clear, step-by-step ingestion and querying pipeline, making it easy to understand, customize, and maintain.

## 🔧 Setup and Installation

1.  **Clone the repository:**
    ```bash
    git clone <your-repo-url>
    cd <your-repo-name>
    ```

2.  **Create a virtual environment:**
    ```bash
    python -m venv venv
    source venv/bin/activate  # On Windows, use `venv\Scripts\activate`
    ```

3.  **Install dependencies:**
    This project requires specific libraries for document processing, AI model interaction, and vector storage. Install them using the following command:
    ```bash
    pip install "unstructured[pdf,easy-paddle-ocr]" langchain langchain-huggingface langchain-ollama langchain-community langchain-core langchain-chroma python-dotenv rank_bm25
    ```

4.  **Set up environment variables:**
    Create a `.env` file in the root directory and add any necessary API keys or configuration, such as for Hugging Face or other services if you adapt the models.

## 📈 Pipeline Overview

The RAG pipeline is divided into two main phases: **Ingestion** and **Querying**.

### Ingestion Pipeline

The ingestion process takes a raw PDF document, processes it, and stores it in a searchable vector database.

```mermaid
graph TD
    A[📄 PDF Document] --> B{1. Partition Document};
    B --> C{2. Chunk by Title};
    C --> D{3. AI-Enhanced Summarization};
    D --> E{4. Create Vector Store};
    E --> F[💾 ChromaDB];
```

1.  **Partition Document**: The PDF is parsed using `unstructured` to extract all elements, including text, tables, and images, into a structured format.
2.  **Chunk by Title**: The extracted elements are intelligently grouped into larger chunks based on document titles and sections.
3.  **AI-Enhanced Summarization**: Each chunk is analyzed. If it contains tables or images, a multimodal LLM generates a rich, descriptive summary. Otherwise, the raw text is used. This summary becomes the content that will be embedded and searched.
4.  **Create Vector Store**: The AI-enhanced summaries are converted into vector embeddings using a Hugging Face model and stored in a ChromaDB vector store for efficient similarity search.

### Querying Pipeline

The querying process takes a user's question, retrieves relevant information from the vector store, and generates a final, precise answer.

```mermaid
graph TD
    subgraph Querying
        Q[❓ User Query] --> R{1. Retrieve Chunks};
        R --> G{2. Generate Final Answer};
        G --> ANS[🎯 Precise Answer];
    end

    subgraph Retrieval
        R --> DB[💾 ChromaDB];
    end

    subgraph Generation
        G --> LLM[🧠 Multimodal LLM];
        RC[<br>Retrieved<br>Text, Tables, Images] --> G;
    end

    DB --> RC;
```

1.  **Retrieve Chunks**: The user's query is used to search the ChromaDB vector store. The retriever fetches the most relevant document chunks based on semantic similarity.
2.  **Generate Final Answer**: The retrieved chunks—including the original text, tables, and images—are passed to a multimodal LLM along with the user's query. The LLM analyzes all the provided information to construct a precise, fact-based answer, citing the source document or table.

## 💻 Usage

To run the complete pipeline, you can execute the cells in the `multi_model_rag.ipynb` notebook.

1.  **Run the Ingestion Pipeline**:
    Place your PDF in the `docs/` directory and update the file path in the notebook. Then, run the ingestion cells to process the document and create the vector store.

2.  **Query Your Document**:
    Modify the `query` variable with your question and run the querying cells. The final answer, generated from your document, will be printed as the output.
