# 🩺 AI Medical ChatBot (RAG)

A **Retrieval-Augmented Generation (RAG)** chatbot that answers health questions from a medical knowledge base. Describe your symptoms (for example *"I have redness, itching, watery discharge, swollen eyelids"*) and the chatbot finds the relevant passages in its knowledge PDF. It then uses the **Mistral** model, running locally through **Ollama**, to suggest:

- the **possible disease**
- **possible treatments**
- **prevention methods**

Everything runs **on your own computer**. No OpenAI key or paid API is needed.

> ⚠️ **Medical disclaimer:** This is an educational project. It is **not** a substitute for a doctor. Its answers come from a small sample PDF and an AI model, so they can be wrong or incomplete. Always consult a qualified healthcare professional before taking any medicine.

---

## 📁 What's in This Repository

The project is uploaded as **`medical_rag.zip`**. After you extract it:

```text
medical_rag/
│
├── rag.py                     # Main app: builds the RAG pipeline + Streamlit web UI
├── prompts.py                 # Custom medical prompt template given to the LLM
├── requirements.txt           # Python packages (pinned versions)
├── knowledge/
│   └── Common Diseases in Daily Life.pdf   # Knowledge base the bot answers from
├── Documentation.pdf          # Project documentation (DFD, HLD, LLD, tech stack)
└── demo.MP4                   # Short screen recording of the chatbot in action
```

| File | Purpose |
|---|---|
| `rag.py` | Loads the PDF, splits it into chunks, creates embeddings, builds the search index, and runs the Streamlit chat page |
| `prompts.py` | Tells the model to act as a medical assistant and answer **only from the retrieved context**, with Disease Name, Possible Treatments and Prevention Methods |
| `knowledge/` | The bot's "memory". Put more PDFs here to teach it more diseases |
| `Documentation.pdf` | Data flow diagrams, high-level and low-level design |
| `demo.MP4` | A 22-second demo |

### 📚 Diseases covered by the knowledge base

| Area | Diseases |
|---|---|
| Skin | Acne, Eczema, Fungal Infections (Ringworm, Athlete's Foot), Psoriasis, Hives |
| Eye | Conjunctivitis (Pink Eye), Dry Eye Syndrome |
| Throat | Sore Throat (Pharyngitis), Tonsillitis |
| Stomach | Acid Reflux (GERD), Food Poisoning |
| Nose | Common Cold, Sinusitis |
| Chronic | Hypertension, Type 2 Diabetes |
| Aches & Pains | Headache |

Each entry lists **symptoms, treatment (with typical medicines and doses), and prevention**.

---

## ⚙️ How It Works

```text
           ┌──────────────────────────────┐
           │ knowledge/*.pdf              │
           └──────────────┬───────────────┘
                          │ 1. Load (SimpleDirectoryReader)
                          ▼
                 Split into text chunks (nodes)
                          │ 2. Embed (all-MiniLM-L6-v2)
                          ▼
                 Vector index (LlamaIndex)
                          │
 User question ──► 3. Embed question ──► 4. Find most similar chunks
                                                  │
                                                  ▼
                        5. Prompt = medical template + chunks + question
                                                  │
                                                  ▼
                        6. Mistral (via Ollama) writes the answer
                                                  │
                                                  ▼
                              7. Answer shown in Streamlit
```

1. **Load:** `SimpleDirectoryReader` reads every file in the `knowledge/` folder.
2. **Chunk:** `MarkdownNodeParser` splits the text into small pieces called *nodes*.
3. **Embed:** each chunk becomes a vector using the HuggingFace model `sentence-transformers/all-MiniLM-L6-v2`. The vectors are also saved to a local **LanceDB** table (`./lancedb/medical_embeddings`).
4. **Index:** LlamaIndex builds a `VectorStoreIndex` over the chunks.
5. **Retrieve:** when you ask a question, it is embedded the same way and the closest chunks are found.
6. **Generate:** the chunks and your question are inserted into the prompt from `prompts.py` and sent to **Mistral** (temperature 0, so answers stay consistent).
7. **Display:** the answer appears on the Streamlit page.

### 🧰 Tech Stack

| Component | Technology |
|---|---|
| Language | Python |
| RAG framework | LlamaIndex |
| LLM | Mistral 7B via Ollama (runs locally) |
| Embeddings | `sentence-transformers/all-MiniLM-L6-v2` (HuggingFace) |
| Vector store | LanceDB |
| Web UI | Streamlit |

---

## 🚀 How to Run

### Prerequisites
- **Python 3.10 – 3.12** (3.11 recommended)
- **[Ollama](https://ollama.com/download)** installed
- About **5 GB of free disk space** (Mistral is ~4 GB) and **8 GB+ RAM**

### Step 1: Download and extract the project

```bash
git clone https://github.com/PrajeetDesai/AI-MedicalChatBot.git
cd AI-MedicalChatBot
```

Extract **`medical_rag.zip`** (right-click → *Extract All* on Windows, or `unzip medical_rag.zip` on Mac/Linux), then go into the folder:

```bash
cd medical_rag
```

### Step 2: Install Ollama and download the Mistral model

After installing Ollama, open a terminal and run:

```bash
ollama pull mistral
```

Ollama runs in the background on `http://localhost:11434`. If it isn't running, start it with `ollama serve`.

### Step 3: Create a virtual environment

**Windows (PowerShell):**
```bash
python -m venv .venv
.venv\Scripts\activate
```

**Mac / Linux:**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

### Step 4: Install the Python packages

**Mac / Linux:**
```bash
pip install -r requirements.txt
```

**Windows:** `requirements.txt` includes `uvloop`, which doesn't install on Windows. Install only the packages the app needs instead:
```bash
pip install llama-index-core llama-index-llms-ollama llama-index-embeddings-huggingface llama-index-readers-file sentence-transformers lancedb pyarrow streamlit pypdf
```

### Step 5: Fix the knowledge-folder path ⚠️

`rag.py` currently points to a folder on the original developer's Mac:

```python
path = "/Users/dhruvshah/Desktop/projects/knowledge"
```

Change it to the `knowledge` folder inside the project:

```python
path = "./knowledge"
```

### Step 6: Start the chatbot

```bash
streamlit run rag.py
```

Your browser opens at **http://localhost:8501**.
The **first start is slow** (1–2 minutes) while the embedding model downloads and the knowledge base is indexed. Later starts are faster.

---

## 💬 How to Use

1. Type your symptoms or a question in **"Ask a medical question"**.
2. Click **Get Answer**.
3. The bot replies with the likely disease, treatments and prevention tips from the knowledge base.

**Try these example questions:**
- `I have redness, itching, watery discharge, swollen eyelids.` → Conjunctivitis
- `I have pimples, blackheads and redness on my face.` → Acne
- `I feel heartburn and a burning feeling in my chest after meals.` → Acid Reflux (GERD)
- `How can I prevent the common cold?`

### ➕ Add your own medical knowledge
1. Put extra `.pdf`, `.txt` or `.md` files into the `knowledge/` folder.
2. Delete the `lancedb/` folder so the stored embeddings are rebuilt.
3. Restart the app with `streamlit run rag.py`.

---

## 🧯 Troubleshooting

| Problem | Fix |
|---|---|
| `ValueError: Directory ... does not exist` | You skipped Step 5. Set `path = "./knowledge"` in `rag.py`. |
| `Connection refused` / Ollama error | Ollama isn't running. Start it (`ollama serve`) and check `ollama list` shows `mistral`. |
| `model "mistral" not found` | Run `ollama pull mistral`. |
| `ReadTimeout` on the first question | Mistral is still loading into memory. Wait a moment and ask again, or raise `request_timeout=60` in `rag.py`. |
| `uvloop` fails to install (Windows) | Use the Windows install command in Step 4. |
| Answers are slow | Normal on a CPU-only machine. A GPU, or a smaller model such as `ollama pull phi3` (then change `model="mistral"` in `rag.py`), will be faster. |

---

## 📌 Notes and Limitations

- The knowledge base is a **short 6-page sample PDF** covering 16 common conditions. Questions outside it will get weak or no answers.
- The app saves embeddings to LanceDB, but answers are currently retrieved from LlamaIndex's **in-memory** index, which is rebuilt on every run.
- Streamlit re-runs the whole script on each interaction, so the index is rebuilt every time you click. Wrapping the setup in `@st.cache_resource` would make it much faster.
- This is a single question-and-answer app with no chat memory: each question is answered on its own.

---

## 👤 Author

**Prajeet G Desai** · GitHub: [@PrajeetDesai](https://github.com/PrajeetDesai)

If you found this project helpful, consider giving it a ⭐!
