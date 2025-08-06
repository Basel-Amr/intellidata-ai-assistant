# IntelliData AI Assistant

## Overview
**IntelliData AI Assistant** is an AI-powered conversational data analyst built with **LangChain** and **LangGraph**. 
It allows users to:
- Upload any dataset (CSV/XLSX)
- Ask questions in natural language
- Automatically generate insights & interactive visualizations
- Optionally build simple machine learning models
- Interact via a web interface built with Streamlit
- Deployed on Hugging Face Spaces for public access

---

## Features
- **Natural Language Data Analysis**: Ask questions about your dataset without coding.
- **Automated Insights**: Summary statistics and key findings generated instantly.
- **Interactive Visualizations**: Get bar, line, scatter, and pie charts dynamically.
- **Optional Machine Learning**: Quick forecasting or regression analysis.
- **Easy Deployment**: Docker + Hugging Face Spaces.

---

## Tech Stack
- **LangChain & LangGraph** for AI orchestration
- **OpenAI (or LLaMA)** for natural language understanding
- **Pandas & Plotly** for analysis and visualization
- **Streamlit** for frontend
- **Docker & Hugging Face Spaces** for deployment

---

## Installation
```bash
# Clone repository
git clone https://github.com/yourusername/intellidata-ai-assistant.git
cd intellidata-ai-assistant
```
---

# Install dependencies
pip install -r requirements.txt

---

## Project Structure
```bash
intellidata-ai-assistant/
│
├── app/
│   ├── main.py                 # Streamlit app entry
│   ├── agent_orchestrator.py   # LangGraph workflow
│   ├── data_agent.py           # Data preprocessing agent
│   ├── insights_agent.py       # Analysis agent
│   ├── visualization_agent.py  # Visualization agent
│   ├── ml_agent.py             # Optional ML model agent
│   └── utils.py                # Helper functions
│
├── data/                       # Sample dataset(s)
│
├── requirements.txt
├── README.md
└── Dockerfile
```
---


