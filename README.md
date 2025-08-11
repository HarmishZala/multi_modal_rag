# 📄 RAG Notebook — Multimodal Retrieval-Augmented Generation

&#x20;\[] \[] &#x20;

---

## 🌟 Introduction

**RAG Notebook** is a lightweight multimodal retrieval‑augmented generation pipeline built in a Jupyter notebook. It ingests PDFs and images, extracts text (PyMuPDF) and image features (CLIP), chunks and embeds content into a FAISS vector store, retrieves relevant chunks, optionally reranks them, and finally queries **GPT‑5** (via LangChain) to produce concise, sourced answers.

### **Key Highlights**

* 📄 PDF parsing via PyMuPDF
* 🖼️ Image encoding with CLIP
* 🧩 Chunking and embedding using LangChain utilities
* 🗄️ Vector search with FAISS
* 🧠 Optional reranking with cosine similarity
* 🤖 GPT‑5 integration for answer generation

---

## 🏗️ Workflow Diagram

```mermaid
flowchart TD
  A[📥 PDFs & Images] --> B[🔍 Extract: PyMuPDF / CLIP]
  B --> C[✂️ Chunk: RecursiveCharacterTextSplitter]
  C --> D[🔢 Embed: Chosen embedding model]
  D --> E[💾 Store: FAISS vector DB]
  E --> F[🔎 Retrieve: similarity search]
  F --> G[📊 Rerank: cosine_similarity (optional)]
  G --> H[🤖 Generate: GPT‑5 via LangChain]
  H --> I[📤 Output: Answer + sources]
```

---

## 🚀 Getting Started

### 1. **Clone the repo**

```bash
git clone <your-repo-url>
cd <your-repo-folder>
```

### 2. **Set up environment & install dependencies**

```bash
python -m venv .venv
source .venv/bin/activate  # macOS/Linux
.\.venv\Scripts\Activate.ps1  # Windows
pip install -r requirements.txt
```

### 3. **Create **\`\`** file**

```env
OPENAI_API_KEY=sk-...
OPENAI_MODEL=gpt-5
HF_API_TOKEN=...
DEVICE=cpu
```

### 4. **Prepare your data**

* Place PDFs in `./data/`
* Place images in `./images/`

### 5. **Run the notebook**

```bash
jupyter lab  # or jupyter notebook
```

---

## 📜 License

MIT License

```
MIT License

Copyright (c) 2025 Harmish Zala

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

**Acknowledgements**

* Powered by **GPT‑5** via LangChain.
* Libraries: LangChain, Hugging Face Transformers (CLIP), PyMuPDF, FAISS, scikit‑learn, Pillow, NumPy, PyTorch.
