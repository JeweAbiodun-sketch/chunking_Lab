# 🧩 Chunking Strategies Lab — Podcast vs PDF (Trustworthy AI)

A hands-on exploration of text chunking strategies for RAG (Retrieval-Augmented Generation) systems, comparing how different approaches perform on **podcast transcripts** versus **PDF documents** about Trustworthy AI.

---

## 📋 Project Overview

When building a RAG system, **how you chunk your text dramatically affects retrieval quality**. This lab implements and compares multiple chunking strategies on two very different content types to find the optimal approach for each.

### What's Inside
- ✂️ **4 chunking strategies** implemented and benchmarked
- 📊 **Visual comparisons** of chunk sizes, distributions, and boundary quality
- 📈 **Quantitative metrics** for sentence and paragraph preservation
- 📝 **Evidence-based recommendations** for each content type

---

## 🎯 Learning Objectives

- Implement multiple chunking strategies (fixed-size, semantic, recursive character)
- Compare chunking approaches for audio transcripts vs PDF documents
- Understand how chunk size and overlap affect retrieval quality
- Evaluate chunking results visually and quantitatively
- Make informed recommendations about chunking strategies for different content types

---

## 🗂️ Project Structure

```
chunking_lab/
├── chunking_strategies.ipynb   # Main notebook with all code & analysis
├── lab_summary.md              # Detailed findings and recommendations
├── README.md                   # This file
├── data/
│   ├── podcast.mp4             # Source podcast audio
│   ├── podcast_transcript.txt  # Whisper-generated transcript
│   └── trustworthy_ai.pdf      # Source PDF document
├── chunk_comparison.png        # Bar chart: chunks per strategy
├── chunk_distributions.png     # Histograms: chunk size distributions
├── quality_metrics.png         # Boundary preservation metrics
└── .gitignore                  # Privacy control
└── .env                        # API keys (not committed)
```

---

## ⚙️ Setup Instructions

### 1. Clone or download the repo
```bash
git clone <https://github.com/JeweAbiodun-sketch/Different_Ways_to_Chunk_Podcast_and_PDF.git>
cd chunking_lab
```

### 2. Create a virtual environment (recommended)
```bash
python -m venv venv
source venv/bin/activate          # On Windows: venv\Scripts\activate
```

### 3. Install dependencies
```bash
pip install langchain langchain-community langchain-text-splitters \
            pypdf2 python-dotenv openai tiktoken \
            matplotlib pandas seaborn

# Optional (for semantic chunking on Colab)
pip install sentence-transformers langchain-experimental
```

### 4. Add your OpenAI API key (only needed for transcription)
Create a `.env` file in the project root:
```
OPENAI_API_KEY=sk-your-key-here
```

### 5. Add your data files
Place your podcast and PDF files in the `data/` folder:
- `data/podcast.mp3` (or any audio format Whisper supports)
- `data/trustworthy_ai.pdf`

### 6. Open the notebook
```bash
jupyter notebook chunking_strategies.ipynb
```

---

## 🧪 Strategies Implemented

| # | Strategy | LangChain Class | Best For |
|---|----------|-----------------|----------|
| 1 | Fixed-Size Chunking | `CharacterTextSplitter` | Baseline / uniform content |
| 2 | Recursive Character | `RecursiveCharacterTextSplitter` | Structured documents (PDFs) |
| 3 | Token-Based | `TokenTextSplitter` | LLM context window alignment |
| 4 | Semantic (optional) | `SemanticChunker` | Conversational / nuanced text |

---

## 🚦 How to Run

The notebook is organized as a sequential walkthrough. Open `chunking_strategies.ipynb` and run cells in order:

1. **Step 1** — Setup, install packages, transcribe podcast, load PDF
2. **Step 2** — Fixed-size chunking with multiple sizes & overlaps
3. **Step 3** — Recursive character chunking
4. **Step 4** — Token-based chunking
5. **Step 5** — Semantic chunking *(optional, run on Google Colab)*
6. **Step 6** — Visualization of all strategies
7. **Step 7** — Quality analysis (boundary preservation)
8. **Step 8** — Recommendations and summary

> 💡 **Tip:** Use **Kernel → Restart & Run All** for a clean execution from top to bottom.

---

## 📊 Key Results at a Glance

- **Fixed-size chunking** breaks ~75–80% of chunk boundaries mid-sentence
- **Recursive chunking** preserves complete sentences at ~80–90% of chunk boundaries on the PDF
- **Token-based chunking** is the most predictable for LLM cost & context alignment
- **Semantic chunking** wins on conversational content but is the most expensive

### TL;DR Recommendations
- **PDF docs** → Recursive Character Splitting (1000 chars, 100–200 overlap)
- **Podcast transcripts** → Token-Based Chunking (500 tokens, 50–100 overlap), or Semantic if compute is available

See [`lab_summary.md`](./lab_summary.md) for full analysis and reasoning.

---

## 🛠️ Tools & Libraries

- **[LangChain](https://python.langchain.com/)** — Text splitters
- **[OpenAI Whisper](https://platform.openai.com/docs/guides/speech-to-text)** — Audio transcription
- **[tiktoken](https://github.com/openai/tiktoken)** — Token counting
- **[PyPDF2](https://pypdf2.readthedocs.io/)** — PDF text extraction
- **[Sentence Transformers](https://www.sbert.net/)** — Semantic embeddings (optional)
- **Matplotlib / Seaborn / Pandas** — Visualization & analysis

---

## 🔗 Useful References

- [LangChain Text Splitters Docs](https://docs.langchain.com/oss/python/integrations/splitters/index#text-splitters)
- [ChunkViz — Interactive Chunking Visualizer](https://chunkviz.up.railway.app/#explanation)
- [Recursive Text Splitter Guide](https://python.langchain.com/docs/modules/data_connection/document_transformers/text_splitters/recursive_text_splitter)

---

## ✅ Success Criteria Checklist

- [x] Successfully chunked both podcast and PDF using ≥ 2 different strategies
- [x] Visualized and compared chunk characteristics (size, overlap, boundaries)
- [x] Documented trade-offs between strategies
- [x] Made evidence-based recommendations for each content type
- [x] Code is well-commented and organized

---

## 👤 Author

Lab completed as part of a hands-on exploration of RAG chunking strategies.

## 📄 License

This project is for educational purposes.