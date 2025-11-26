# RAG in Azure ML Studio

## Solution approach
The RAG solution to address the business problem will consist of developing a pipeline in Azure cloud platform which will optimize the gpt-4o-mini with a domain-specific authoritative
knowledge base through the following steps:  
1. Splitting a domain-specific diagnoses and therapy manual with more than 4000
pages into small but coherent snippets of information which can be ''packed'' into
LLM prompts when asking for answers to user query related to the source document
using the **llm_rag_crack_and_chunk** utility.
2. Use **llm_rag_generate_embeddings** utility to generate the embeddings for the
chunks in the previous point to convert them into a numerical representation that
can be leveraged by the LLM based on the **all-mpnet-base-v2** embedding model.
3. Creating a similarity search index using a FAISS utility (**llm_rag_create_faiss_index**)
that can be leveraged by searching through the large set of vectors created in the
previous point.
4. Using **llm_rag_register_mlindex_asset** utility to register the FAISS index as yaml
MLindex asset for seamless integration with AzureML.
5. Using **LangChain** as the orchestrator for the following tasks:
    - Data retrieval leveraging the **MLindex asset** and according to the **all-mpnet-base-v2 embedding model**.
    - Using the **similarity search method** of the **LangChain** retriever to find the three most relevant chunks of information using a **natural language query** that will serve as the context for the LLM.
6. Setting the OpenAI gpt-4o-mini LLM as a **healthcare provider assistant that can
provide an authoritative knowledge, domain-based optimized response** based on
the similarity search context and the **user query**.

## Data overview
The *Merck Manual* [1] is a comprehensive yet concise medical reference organized by organ
systems, covering diagnosis, prognosis, and treatment of major diseases. Spanning about
4,000 pages, it emphasizes practical information for physicians and includes 24 medical
sections, a pharmacology guide, drug interactions, pill identifiers, clinical tools, videos,
quizzes, and case studies. Continuously updated by an editorial board and over 300 peer
reviewers, each edition undergoes rigorous revisions. This document serves as the domain-
specific authoritative knowledge base for the RAG solution from which relevant pieces of
information are passed as context to the LLM for an optimized response.  

[1]: Porter, R. S., & Kaplan, J. L. (Eds.). (2011). The Merck manual of diagnosis and therapy (19th ed.). Merck Sharp & Dohme Corp.

## Embedding model
**all-mpnet-base-v2** is a sentence-transformers model: It maps sentences and paragraphs to a
768-dimensional dense vector space and can be used for tasks like clustering or semantic
search. In addition to its semantic similarity tasks optimization this model from HuggingFace
was selected because performs well out-of-the-box without needing API calls or external
infrastructure; it offers a more stable and reusable solution since the model can be saved in a
local repository, ensuring future use given its open-source nature. Being able to inspect the
code provide transparency, trust, and easier debugging.

## RAG pipeline
![RAG pipeline succesfuly executed in Azure ML studio](image.png)