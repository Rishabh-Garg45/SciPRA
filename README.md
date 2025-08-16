# Scientific Paper Research Agent

*Automating academic literature workflows with LangGraph, RAG, and LLMs*

## 📌 Overview

The **Intelligent Research Agent** is a LangGraph-powered system designed to **automate end-to-end academic literature review workflows**.
It integrates **CORE API**, **Retrieval-Augmented Generation (RAG)**, and **OpenAI LLMs** into a **multi-node pipeline** that streamlines paper discovery, text extraction, validation, and synthesis into **publication-ready research summaries**.

## ✨ Key Features

* 🔍 **Automated Paper Discovery** – fetches relevant academic papers via CORE API.
* 📄 **PDF Processing** – extracts and cleans text from downloaded papers.
* ✅ **Quality Validation** – filters irrelevant or low-quality papers.
* 🧩 **RAG Integration** – augments LLM responses with retrieved literature.
* 📝 **Research Synthesis** – generates structured, publication-ready content.

## 🏗️ Workflow Architecture

The system is built as a **5-node LangGraph workflow**:

1. **Paper Discovery Node** – queries CORE API for relevant literature.
2. **PDF Extraction Node** – processes full-text PDFs.
3. **Validation Node** – checks quality and relevance of content.
4. **RAG Node** – integrates with OpenAI LLMs for knowledge-grounded responses.
5. **Synthesis Node** – generates structured summaries and research outputs.

```
User Query → Paper Discovery → PDF Extraction → Validation → RAG → Synthesis → Final Output
```

## ⚙️ Tech Stack

* **LangGraph** – workflow orchestration
* **CORE API** – academic paper discovery
* **OpenAI LLMs** – language modeling & synthesis
* **RAG Pipeline** – retrieval-augmented generation
* **PyPDF2 / PDFPlumber** – PDF text extraction
* **Python** – glue code and orchestration

## 🚀 Example Usage

```python
from research_agent import ResearchAgent  

# Initialize agent with API keys
agent = ResearchAgent(core_api_key="YOUR_KEY", openai_api_key="YOUR_KEY")

# Run end-to-end literature workflow
query = "Applications of graph neural networks in drug discovery"
results = agent.run(query)

# Output synthesized research summary
print(results["summary"])
```
## 🔮 Future Work

* Add support for **multi-modal research (figures + tables)**.
* Expand to **cross-lingual academic literature search**.
* Integrate **citation management (BibTeX, Zotero APIs)**.
