# ADR-0001 · Usar un stack 100 % local con FastAPI, React e IA en Ollama

- **Estado:** Aceptado
- **Fecha:** 2026-12-06 (registra decisiones tomadas en noviembre de 2026)
- **Decide:** PO (`@junior-0731`)
- **Issues relacionados:** #2, #3, #4, #6

## Contexto
La app es para uso diario personal y para portafolio. Debe correr solo en PC, sin costos de nube, con privacidad total de grabaciones y textos, y aprovechar una GPU NVIDIA RTX 4070 con 32 GB de RAM. El dueño quiere frontend en React y un backend rápido.

## Opciones consideradas
1. **Servicios de IA en la nube (APIs comerciales)** · mejor calidad del LLM, pero costo recurrente, dependencia de internet y datos del usuario fuera del equipo.
2. **Stack local con Ollama + faster-whisper + Piper** · gratis, privado y sin internet; calidad suficiente con modelos 7-8B cuantizados; requiere GPU para buena latencia.
3. **Backend en Node/Express** · un solo lenguaje con el frontend, pero el ecosistema de audio e IA es más maduro en Python.

## Decisión
- **Frontend:** React + TypeScript + Vite + Tailwind.
- **Backend:** FastAPI + SQLAlchemy 2 + Alembic + Pydantic Settings, PostgreSQL 16.
- **IA local:** Ollama (`qwen2.5:7b-instruct-q4_K_M` por defecto), faster-whisper `small`, Piper `en_US-lessac-medium` (acento americano).
- **Orquestación:** Docker Compose; publicación como repo + video demo, sin despliegue en la nube.

## Consecuencias
- Positivas: privacidad, costo cero, funciona sin internet, buen material de portafolio (IA aplicada local).
- Negativas: requisitos de hardware; la calidad del corrector depende del modelo local, por eso se exige evaluación con umbral (≥ 16/20).
- Cambiar de modelo requiere benchmark, evals y un ADR nuevo (decisión L1).

## Verificación
- `docker compose up` levanta todo en una máquina limpia (puerta v0.1.0).
- LLM < 3 s por respuesta corta y Whisper < 2 s por 10 s de audio con GPU.
