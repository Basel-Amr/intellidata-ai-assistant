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
│   ├── __init__.py
│   ├── main.py                 # FastAPI entry point
│   ├── routes/
│   │   ├── __init__.py
│   │   ├── health.py           # Health check endpoint
│   │   ├── dataset.py          # Upload & process dataset
│   │   └── query.py            # Run queries
│   ├── agents/
│   │   ├── __init__.py
│   │   ├── orchestrator.py     # LangGraph workflow
│   │   ├── data_agent.py       # Data processing
│   │   ├── insights_agent.py   # Insights generation
│   │   ├── visualization_agent.py # Visualization
│   │   └── ml_agent.py         # ML modeling
│   └── utils.py
│
├── frontend/
│   ├── streamlit_app.py        # Optional frontend
│
├── data/
│   └── .gitkeep
│
├── requirements.txt
├── Dockerfile
├── README.md
└── .env.example                # For API keys
---


