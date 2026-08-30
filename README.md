# RAG Practice Project

A basic Retrieval-Augmented Generation (RAG) pipeline built while learning LLM APIs.
Loads a Wikipedia article, chunks it, embeds it using Gemini, and answers questions 
grounded in that content.

Built as a learning exercise — not a polished production project.

## What it does
- Fetches a Wikipedia article and cleans out reference/citation sections
- Chunks the content and embeds it using Gemini's embedding model
- Retrieves the most relevant chunks for a question using cosine similarity (top-k)
- Generates an answer using Gemini, grounded in retrieved context
- Interactive chat loop to ask questions

## What I learned 
- How embeddings + cosine similarity power semantic search
- Real-world RAG challenges: cleaning source data, top-k retrieval, strict vs. loose grounding
