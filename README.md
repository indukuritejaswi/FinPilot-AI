# FinPilot AI – Agentic Personal Finance Assistant

An AI-powered personal finance application designed to help users manage income records and interact with an intelligent finance assistant.

## Live Demo

[Try FinPilot AI](https://my-personal-finance-agent.streamlit.app/)

## About the Project

FinPilot AI is a full-stack personal finance application built using Streamlit and FastAPI. It integrates an LLM-powered agent workflow to support finance-related interactions and provides features for managing personal income records.

The application uses Supabase for data storage and combines LangGraph, Groq, MCP tool calling and BM25 retrieval to support its AI workflow.

## Key Features

- User registration and login.
- Income record management with source, amount and date.
- Supabase integration for storing and retrieving financial records.
- LLM-powered finance assistant using Groq.
- Agent workflow orchestration using LangGraph.
- MCP-based tool integration.
- BM25 keyword-based retrieval.
- Guardrails to keep AI responses controlled and relevant.

## Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Frontend | Streamlit |
| Backend | FastAPI |
| Agent Framework | LangGraph |
| LLM | Groq API |
| Tool Integration | MCP |
| Retrieval | BM25 |
| Database | Supabase |
| AI Safety | Guardrails |

## Application Workflow

1. Users register or log in to the application.
2. Users access the finance dashboard.
3. Income details can be entered and stored in Supabase.
4. The AI assistant processes finance-related requests through its agent workflow.
5. LangGraph coordinates the workflow, while the integrated AI components support relevant responses.

## Project Structure

- `frontend/` – Streamlit application.
- `backend/` – FastAPI backend and related application logic.
- `pages/` – Streamlit application pages.
- `requirements.txt` – Python dependencies.

## Project Status

The application includes user authentication, income management and an AI-powered assistant workflow.
