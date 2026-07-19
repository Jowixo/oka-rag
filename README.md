
# OKA - Operations Knowledge Assistant

OKA (Operations Knowledge Assistant) es un asistente inteligente basado en la arquitectura Retrieval-Augmented Generation (RAG), diseñado para consultar documentación operativa mediante lenguaje natural.

## Objetivo

El objetivo del proyecto es desarrollar un sistema capaz de responder preguntas sobre procedimientos, políticas e información operativa utilizando una base de conocimiento construida a partir de documentos internos.

## Arquitectura General

```
PDF
   │
   ▼
Extracción
   │
   ▼
Limpieza
   │
   ▼
Chunking
   │
   ▼
Embeddings
   │
   ▼
Vector Store
   │
   ▼
Retriever
   │
   ▼
LLM
   │
   ▼
Respuesta
```

## Tecnologías

- Python
- PyMuPDF
- LangChain *(próximamente)*
- FAISS / Chroma *(próximamente)*

## Estado del proyecto

🚧 Versión 1 en desarrollo.

Actualmente se está implementando el pipeline de ingestión de documentos.

## Estructura del proyecto

```
oka-rag/
│
├── data/
├── docs/
├── src/
├── tests/
├── README.md
├── requirements.txt
└── .gitignore
```

## Licencia

Este proyecto se distribuye bajo la licencia MIT.