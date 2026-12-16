# Checkpoint 1 — AI Automation Avanzado (CoderHouse)

**Agente de Triaje de Consultas Contables para Sucursales**

Primera versión del Proyecto Integrador del curso. Agente autónomo en n8n
(modo Tools Agent) que clasifica consultas entrantes del circuito contable
interno de Bancor, las registra en una planilla centralizada y notifica al
responsable humano.

## Stack
- **Orquestador**: n8n
- **Chat Model**: Groq (`openai/gpt-oss-120b`)
- **Tool**: Google Sheets (registro de consultas)
- **Observabilidad**: Gmail (log de ejecución)

## Guardrails
- Max iterations: 7
- System Prompt con alcance acotado y reglas de escalamiento
- Description semántica extensa en la tool para evitar activaciones indebidas

## Archivo
- `checkpoint1_mariano_luna.json` — workflow exportado desde n8n
