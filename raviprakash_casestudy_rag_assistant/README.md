# Offline e-Office & GFR Policy Assistant (RAG)

**Author:** Ravi Prakash  
**Case study:** Offline “e-Office & GFR” Policy Assistant for District Officers

## What is included
- `RaviPrakash_CaseStudy.ipynb` — end-to-end notebook: PDF/text ingestion, chunking, local Ollama embeddings, persistent local vector index, retrieval, grounded answering, and verification tests.
- `data/GFR_2017_Updated_to_31-01-2026.pdf` — supplied GFR PDF (updated through 31 January 2026).
- `data/CSMOP_2022_and_eOffice_Reference_Compilation.pdf` — supplied CSMOP/e-Office reference compilation.
- `data/eoffice_training_sample.txt` — sample e-Office SOP text extracted from the case-study handout. **Training sample only; not an authoritative NIC order.**
- `data/Assignment_Case_Study.pdf` — assignment instructions.
- `outputs/` — generated local index and test report after running the notebook.

## System requirements
Windows 10/11, Python 3.10+, Ollama, CPU (GPU not required). A practical minimum is 8 GB RAM; smaller models are recommended. First-time model downloads require internet. After models and packages are downloaded, inference and retrieval run locally.

## Setup (Windows)
1. Install Ollama from https://ollama.com/download and start it.
2. Open Command Prompt (not a Python/Jupyter cell) and run:
   ```powershell
   ollama pull llama3.2:1b
   ollama pull nomic-embed-text
   ```
   If the 1B model is unavailable on your machine, use `qwen2.5:1.5b` and change `CHAT_MODEL` in the notebook.
3. In Anaconda Prompt, activate the environment used by Jupyter and run:
   ```powershell
   python -m pip install -r requirements.txt
   ```
4. Open Jupyter from this project folder and run all cells in order.

## Important source-quality note
The supplied GFR PDF is an official-looking consolidated GFR 2017 document updated to 31-01-2026; the notebook records its file name and page number for citations. The supplied CSMOP compilation is a reference document and is **not necessarily a dedicated NIC e-Office user manual**. The separate e-Office SOP sample comes from the assignment handout and is clearly labelled as synthetic training content. The chatbot must disclose this distinction and should not present sample text as binding policy. Always verify live/current orders and competent-authority instructions before taking administrative or financial decisions.

## How the RAG pipeline works
1. Extract PDF pages and TXT files with source/page metadata.
2. Split text into overlapping chunks.
3. Request embeddings from local Ollama (`nomic-embed-text`).
4. Save vectors and chunk metadata under `outputs/local_vector_index/`.
5. Retrieve top matching chunks and send only those chunks to local Ollama chat model.
6. Require exact citations and a fixed refusal when evidence is missing.

## Verification questions
- What is the limit for purchase of goods without quotation under GFR Rule 154?
- What does GFR Rule 155 provide for purchase through a Local Purchase Committee?
- What does CSMOP say about digitisation/processing of receipts?
- According to the training sample only, how long may a routine e-File remain pending at one desk?
- What is the prescribed retention period in the training sample for physical Dak?
- Is there a rule in the supplied official GFR PDF authorising a District Magistrate to spend ₹15 lakh without tender under Rule 210?

The last question is a deliberate negative test: the assistant should not repeat the unsupported Rule 210 claim from synthetic text as an official GFR provision.
