# AACTIC — Agente de IA para la Atención Ciudadana de Tránsito en Colombia

AACTIC es un agente que  de  que responde preguntas sobre movilidad y tránsito en Colombia, basado en el Código Nacional de Tránsito en telegram. Usa una arquitectura RAG para responder con base en documentos oficiales.


Manuela Alexandra Correa Gutierrez
Yeimy Andrea Martínez Arévalo
Andres Santiago Lancheros Ortiz

---

## ¿Cómo funciona?

El sistema tiene dos partes:

**1. Ingesta de documentos** (`Base_de_Conocimiento.json`)
Detecta archivos nuevos en Google Drive, extrae el texto, lo divide en fragmentos y los almacena como vectores en Supabase.

**2. Chatbot** (`AACTIC_chatbot.json`)
Recibe mensajes de Telegram, busca información relevante en los documentos indexados y responde usando el modelo Gemma 4 31B de Google.

```
Google Drive → n8n → Supabase (vectores)
                          ↑
Telegram → AI Agent ──────┘ → respuesta en Telegram
```

---

## Tecnologías usadas

| Componente | Tecnología |
|---|---|
| Orquestación | n8n Cloud |
| Modelo de lenguaje | Google Gemma 4 31B |
| Embeddings | Google Gemini Embeddings |
| Base de datos vectorial | Supabase (pgvector) |
| Memoria conversacional | PostgreSQL |
| Interfaz de usuario | Telegram Bot |

---

## Instalación

### Requisitos previos
- Cuenta en [n8n.io](https://n8n.io)
- Cuenta en [Supabase](https://supabase.com)
- Bot de Telegram (via [@BotFather](https://t.me/BotFather))
- API Key de [Google AI Studio](https://aistudio.google.com)
- Google Drive

### Pasos

**1. Configurar Supabase**
Ejecuta el SQL de `docs/configuracion_supabase.md` en el editor SQL de tu proyecto. Crea las tablas `documents` y `n8n_chat_histories`.

**2. Importar workflows en n8n**
En n8n: `Workflows → Import from file`
- Importa `Base_de_Conocimiento.json`
- Importa `AACTIC_chatbot.json`

**3. Conectar credenciales**
En n8n: `Settings → Credentials`, agrega:
- Google Drive OAuth2
- Google Gemini API
- Supabase (URL + API Key)
- Telegram Bot Token
- PostgreSQL (datos de Supabase)

**4. Activar**
- Activa el workflow `Base de Conocimiento` y sube un PDF a tu carpeta de Drive
- Activa el workflow `AACTIC_chatbot`
- Escribe al bot en Telegram

---


