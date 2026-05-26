# Configuración Supabase — AACTIC

Ejecutar  scripts en el **SQL Editor** del proyecto Supabase.

## 1. Habilitar pgvector

```sql
CREATE EXTENSION IF NOT EXISTS vector;
```

## 2. Crear tabla de documentos

```sql
CREATE TABLE IF NOT EXISTS documents (
  id        bigserial PRIMARY KEY,
  content   text,
  metadata  jsonb,
  embedding vector(768)
);
```

## 3. Crear función de búsqueda

```sql
CREATE OR REPLACE FUNCTION match_documents (
  query_embedding vector(768),
  match_count     int DEFAULT 5,
  filter          jsonb DEFAULT '{}'
)
RETURNS TABLE (id bigint, content text, metadata jsonb, similarity float)
LANGUAGE plpgsql AS $$
BEGIN
  RETURN QUERY
  SELECT documents.id, documents.content, documents.metadata,
         1 - (documents.embedding <=> query_embedding) AS similarity
  FROM documents
  WHERE metadata @> filter
  ORDER BY documents.embedding <=> query_embedding
  LIMIT match_count;
END;
$$;
```

## 4. Crear tabla de historial

```sql
CREATE TABLE IF NOT EXISTS n8n_chat_histories (
  id         bigserial PRIMARY KEY,
  session_id text NOT NULL,
  message    jsonb NOT NULL,
  created_at timestamptz DEFAULT now()
);
```
