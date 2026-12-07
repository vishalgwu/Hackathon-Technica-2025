# AI Finance Assistant

A multi-agent pipeline that reads receipts and statements, flags possible tax deductions and compliance issues, and summarises spending. Built at Technica 2025.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white) ![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square)

![Application screenshot](Image.png)

## How it works

```
receipts / PDFs -> extraction -> tax -> compliance -> summary
```

An `ExpenseOrchestrator` passes shared state through four agents:

| Agent | Role |
|---|---|
| Extraction | Pulls structured fields from documents and categorises each expense |
| Tax | Estimates deductions at a configurable marginal rate |
| Compliance | Scores risk and raises flags |
| Summary | Produces the report shown in the dashboard |

A retrieval layer (Chroma) answers follow-up questions about the ingested documents. FastAPI serves the backend and Streamlit the dashboard.

## Run locally

```bash
pip install -r req.txt
uvicorn src.backend.dispatcher:app --port 8000
streamlit run src/frontend/app.py
```

API keys are read from a local `.env` file.

> Hackathon prototype. Its output is not tax advice.

---

By [Vishal Fulsundar](https://github.com/vishalgwu) · [Portfolio](https://vishalgwu.github.io/vishal-portfolio/) · [LinkedIn](https://www.linkedin.com/in/vishalfulsundar/)
