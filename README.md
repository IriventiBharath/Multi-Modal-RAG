# Multimodal RAG System

## Why Multimodal RAG Matters

Traditional RAG systems only process text, missing crucial visual information in documents like charts, diagrams, and images. Multimodal RAG bridges this gap by enabling AI systems to understand and retrieve both textual and visual content, providing more comprehensive and accurate responses.

## Implementation

This project implements a multimodal RAG system that processes PDFs containing both text and images using:

### Key Components

- **CLIP Model**: Creates unified embeddings for both text and images in the same vector space
- **PDF Processing**: Extracts text chunks and images from PDF documents using PyMuPDF
- **Unified Vector Store**: FAISS index storing both text and image embeddings
- **Multimodal Retrieval**: Single query retrieves relevant text passages and images
- **LLM Integration**: Gemini 2.5 Flash processes retrieved context (text + images) to generate answers

### Workflow

1. **Document Processing**: PDF pages are processed to extract text chunks and images
2. **Embedding Generation**: CLIP creates embeddings for both text chunks and images
3. **Vector Storage**: All embeddings are stored in a unified FAISS vector store
4. **Query Processing**: User queries are embedded using CLIP text encoder
5. **Retrieval**: Most similar text and image content is retrieved based on embeddings
6. **Response Generation**: Retrieved context (text + base64 images) is sent to Gemini for final answer

The system enables queries like "Summarize the main findings" to retrieve and analyze both textual content and visual elements from the document.
