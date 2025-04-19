# Phase 2: Agent Components

## Tools and Libraries
The Phi4-Agent uses the following tools and libraries:
- `microsoft/phi-4` from Hugging Face for the RAG model.
- `MongoDB Atlas` for document retrieval.
- `sentence-transformers` for query embeddings.

## Environment Variables
Set up the following environment variables in a `.env` file:
- `HUGGINGFACE_API_KEY`
- `MONGODB_URI`
- `YOUTUBE_API_KEY`

## Model Loading
The RAG model is loaded using the `transformers` pipeline.