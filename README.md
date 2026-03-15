# 🤖 AI Document Analyzer

> 🔒 **Source code is private.** This repository is a project showcase only. For inquiries, visit [my portfolio](https://geosta-engineer.github.io/gs-portfolio/) or contact giorgos.stavaras@gmail.com

![React](https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.110-009688?style=flat-square&logo=fastapi&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-API-412991?style=flat-square&logo=openai&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-24-2496ED?style=flat-square&logo=docker&logoColor=white)

## Overview

An AI-powered document processing platform that transforms static PDF and Word files into structured, queryable knowledge. Uploaded documents are parsed and chunked, then passed through the OpenAI API for key information extraction, summarization, and natural language Q&A. A React frontend provides a clean upload interface, document library, and interactive chat panel. Results are persisted in PostgreSQL, enabling retrieval and report generation without re-processing. The full stack is containerized with Docker for straightforward self-hosted deployment.

## Tech Stack

- **React 18** — document upload UI, library view, Q&A chat interface
- **FastAPI 0.110** — async Python API with background task processing
- **Python 3.11** — document parsing (PyMuPDF, python-docx), chunking, orchestration
- **OpenAI API (GPT-4o)** — extraction, summarization, and Q&A over document context
- **PostgreSQL 15** — document metadata, extracted fields, and chat history storage
- **Docker 24 / Docker Compose** — containerized frontend, backend, and database

## Key Features

- PDF and Word (.docx) file upload with drag-and-drop interface
- Key information extraction: names, dates, amounts, entities, clauses
- Document summarization at configurable length (brief / detailed)
- Natural language Q&A — ask any question about uploaded document content
- Structured report generation exported as PDF or JSON
- Document library with search, tagging, and version history
- Async processing pipeline — large documents handled via background tasks

## Architecture

```
┌──────────────────────────────────────────────────┐
│                  React 18 SPA                    │
│   Upload │ Document Library │ Chat / Q&A Panel   │
└─────────────────────┬────────────────────────────┘
                      │ HTTP / multipart
                      ▼
┌──────────────────────────────────────────────────┐
│              FastAPI (Python 3.11)               │
│                                                  │
│  ┌─────────────────────────────────────────────┐ │
│  │           Document Pipeline                 │ │
│  │  Upload → Parse → Chunk → Embed/Index       │ │
│  │  (PyMuPDF / python-docx / tiktoken)         │ │
│  └───────────────────┬─────────────────────────┘ │
│                      │ chunks + prompts           │
│  ┌───────────────────▼─────────────────────────┐ │
│  │            OpenAI API (GPT-4o)              │ │
│  │   extraction / summarize / Q&A / report     │ │
│  └───────────────────┬─────────────────────────┘ │
│                      │ structured results         │
│  ┌───────────────────▼─────────────────────────┐ │
│  │           PostgreSQL 15                     │ │
│  │   documents | extractions | chat_history    │ │
│  └─────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────┘
         Docker Compose (frontend + api + db)
```

## 📬 Contact

Built by [Giorgos Stavaras](https://geosta-engineer.github.io/gs-portfolio/)
