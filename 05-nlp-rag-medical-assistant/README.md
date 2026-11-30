# Project 5 — Medical Assistant: NLP with Generative AI (RAG)

**Problem:** Give clinicians fast, grounded answers to medical questions from a large reference manual.

**Approach:** Retrieval-Augmented Generation pipeline: load and chunk the PDF, embed the chunks, store them in a Chroma vector database, retrieve relevant context and answer with a quantized Mistral model run through llama.cpp. Compared plain LLM answers, prompt-engineered answers and RAG answers, with LLM-as-judge scoring for groundedness and relevance.

**Files**
- `medical_assistant_rag.ipynb` — pipeline notebook (outputs cleared, see below)
- `presentation.pdf` — business presentation

**Note:** The source medical manual is licensed course material, so it isn't included here. Notebook outputs were cleared because they quoted passages from it.
