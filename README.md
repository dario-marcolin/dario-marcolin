<h1 align="center">Dario Marcolin</h1>

<p align="center">
  <b>Data Scientist & AI Engineer · Machine Learning, Agentic AI & RAG</b><br>
  MSc Econometrics & Data Science (Aix-Marseille) · MSc Data Analytics (Ca' Foscari Venice)
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/dariomarcolin"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:dario.marcolin16@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://mrcproduction.com"><img src="https://img.shields.io/badge/mrcproduction.com-111111?style=for-the-badge&logo=soundcloud&logoColor=white" alt="Website"></a>
</p>

---

I work where **statistics and machine learning** meet engineering: from econometric and predictive models
to deep learning, **multi-agent LLM pipelines** and **RAG applications** in Python.
What I care about is making them hold up: sound validation, evaluation against a baseline, structured outputs and tests.
Before data science I spent five years as a music producer, delivering 300+ tracks to 100+ clients,
which is also where the dataset for my MIDI Transformer comes from.

📍 Marseille · 🎯 Looking for a **6-month Data Science / ML / AI Engineering internship from April 2027**, open to relocation.

## 🚀 Featured projects

### 🧠 [PremortemAI](https://github.com/dario-marcolin/PremortemAI) &nbsp; <a href="https://premortemai.streamlit.app"><img src="https://img.shields.io/badge/Live_demo-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" alt="Live demo"></a>
**Multi-agent pipeline that turns an unstructured company document into a cited product launch plan.**

- Four LangGraph agents (ReAct Analyst with tool calling, Strategist, Creative, Validator) with **Pydantic structured outputs** and human-in-the-loop review
- Evaluated against a single-prompt baseline (LLM-as-judge + numeric checks): **93% vs 88% faithfulness**, at ~10× the token cost
- **179 unit tests** with pytest and mocked LLMs; Streamlit app with bring-your-own-key sessions

`LangGraph` `LangChain` `Pydantic` `Streamlit` `pytest`

### 📚 [Second Brain RAG](https://github.com/dario-marcolin/Obsidian_RAG_System)
**Hybrid RAG application over my personal Obsidian vault, served to a custom [Obsidian plugin](https://github.com/dario-marcolin/second-brain-rag-plugin).**

- Retrieval over **8,762 chunks** combining BM25, ChromaDB vectors and graph expansion through the vault's `[[wikilinks]]`
- **2.4s median / 4.5s p95** latency, LangGraph orchestration with persistent SQLite memory
- Exposed as a FastAPI REST API consumed by a TypeScript plugin

`LangGraph` `ChromaDB` `FastAPI` `SQLite` `TypeScript`

### 🎹 [MIDI Sequence Generator](https://github.com/dario-marcolin/MIDI_AI_Generator)
**Decoder-only Transformer built from scratch in PyTorch that writes MIDI conditioned on instrument category.**

- ~2.75M parameters: multi-head self-attention, sinusoidal positional encoding, pre-norm blocks, weight tying
- End-to-end data pipeline from raw Ableton Live projects to ~2.75M tokens, with local-LLM labelling guarded by deterministic rules
- Memory cut from **~17.5GB to ~5.3GB** on a 16GB laptop; validation perplexity **2.44** vs a uniform baseline of 399

`PyTorch` `NumPy` `pandas` `pretty_midi` `Ollama`

### 🎧 [mrcproduction.com](https://github.com/dario-marcolin/mrc-production-v2)
**Website of my music production business**, with a custom A/B audio player to compare mixes before and after,
plus an automated intake-to-payment flow (Tally, Make.com, Stripe).

`JavaScript` `HTML` `CSS`

## 🛠️ Tech stack

<p>
  <img src="https://skillicons.dev/icons?i=python,pytorch,sklearn,fastapi,sqlite,r,git,ts&theme=dark" alt="Core stack"><br><br>
  <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white" alt="LangGraph">
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white" alt="LangChain">
  <img src="https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white" alt="Pydantic">
  <img src="https://img.shields.io/badge/ChromaDB-FF6446?style=flat-square" alt="ChromaDB">
  <img src="https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white" alt="Ollama">
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" alt="Streamlit">
  <img src="https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white" alt="pytest">
  <img src="https://img.shields.io/badge/XGBoost-337AB7?style=flat-square" alt="XGBoost">
  <img src="https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white" alt="pandas">
  <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy">
</p>

**Focus areas:** machine learning · deep learning · time series · causal & interpretable ML · agentic AI pipelines · RAG · LLM evaluation

## 📜 Currently

- 🎓 IBM AI Engineering Professional Certificate (in progress): PyTorch, Transformers, RAG and LangChain agents completed
- 📖 Coursework in Time Series, Non-parametric Econometrics, Predictive Methods, Advanced ML, Interpretability and Causality in ML
