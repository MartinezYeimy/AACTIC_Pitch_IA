# Arquitectura — AACTIC

AACTIC tiene dos pipelines que comparten la misma base de conocimiento en Supabase.

## Pipeline 1 — Ingesta de documentos

```
Google Drive → Edit Fields → Download → Extract texto → Supabase Vector Store
```

Cuando se sube un archivo a Google Drive, n8n lo descarga, extrae el texto, lo divide en fragmentos y los almacena como vectores usando Gemini Embeddings.

## Pipeline 2 — Chatbot

```
Telegram → AI Agent → respuesta en Telegram
               ↑
     Postgres (memoria) + Supabase (documentos)
```

El agente recibe el mensaje, busca fragmentos relevantes en Supabase y responde usando el modelo Gemma 4 31B. La memoria en PostgreSQL mantiene el contexto de la conversación.

## Tablas en Supabase

| Tabla | Uso |
|---|---|
| `documents` | Almacena los fragmentos vectorizados de los documentos |
| `n8n_chat_histories` | Guarda el historial de conversaciones |
