# ⚖️ Japanese Lawyer Assistant — AI-Powered Legal Chatbot

Welcome to **Japanese Lawyer Assistant**, an intelligent LLM-powered application that can answer **Japanese legal questions** with precision and reasoning.  

Built using **LangChain**, **FAISS**, and **Hugging Face models**, this project demonstrates how retrieval-augmented generation (RAG) can be applied to domain-specific use cases — here, Japanese legal text.  

> 💡 You can also configure this project to use **OpenAI API** or **Ollama** for local/offline inference, making it highly adaptable.

---

## 🧭 Table of Contents

- Introduction  
- Installation  
- Create Knowledge Base  
- Hyperparameters  
- Inference  
- Demo  

---

## 🧩 Introduction

This LLM application is designed to answer any **Japanese legal question**.  
Once launched, you can interact in Japanese — the system retrieves relevant legal documents and produces concise, context-aware responses.

You can **customize the knowledge base** to turn the model into something completely different (e.g., a *teacher*, *doctor*, or *tax advisor*) simply by:
1. Providing your own text corpus in `.txt` format.  
2. Updating paths in `config.py`.  
3. Rebuilding the vector database using `create_vector_database.py`.  

---

## ⚙️ Installation

### Step 1: Install Conda

If you don’t have it, download and install Conda from the [official Anaconda website](https://www.anaconda.com/products/distribution).

### Step 2: Create the Environment

```bash
conda env create -f environment.yml
conda activate llm_module
```

---

## 🧠 Create Knowledge Base

To build the knowledge base (in this case, Japan’s full legal text):

1. Place all `.txt` legal files inside the `Legal Text` directory.  
2. Adjust the directory paths in `config.py`:  

```python
dir_path = '/path/to/Legal Text'
dataset_dir = '/path/to/Vector Database/db_jp_law'
```

3. Then run the following command:

```bash
python create_vector_database.py
```

This will process the text data, embed it, and save a **FAISS vector store** at your specified path.

---

## 🔧 Hyperparameters

Before running the app, you can tune various settings inside `config.py`:  

```python
vector_chunk_size = 512
vector_overlap = 20
vector_separator = '\n\n\n'

embed_model_path = 'intfloat/multilingual-e5-large'
llm_model_path = 'elyza/ELYZA-japanese-Llama-2-7b-fast-instruct'
generation_max_len = 512
temperature = 0
```

> 🧩 **Optional:**  
> You can also configure the project to use **OpenAI API** (like GPT-4) or **Ollama** for local model inference instead of Hugging Face models.  

---

## 💬 Inference

To launch the chatbot interface, simply run:

```bash
python app.py
```

Then open your browser and interact with the model in Japanese.  

---

## 🖼️ Demo

Here’s how the app looks in action:

![Demo Image](Demo/Screenshot_NSL_JP_LAWYER.png)

![Demo](Demo/Japanese_Lawyer.gif)

---

## 📁 Project Structure

```
├── app.py                      # Main Flask app
├── config.py                   # Configuration file (paths, model settings)
├── create_vector_database.py   # Script to generate FAISS vector store
├── environment.yml             # Conda environment dependencies
├── Legal Text/                 # Source text corpus for embeddings
├── Demo/                       # Demo images & GIFs
├── static/                     # Static assets for Flask UI
└── templates/                  # HTML templates for web interface
```
