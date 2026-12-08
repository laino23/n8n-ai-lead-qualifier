# AI Lead Qualifier – n8n + Ollama

Agente conversazionale costruito con **n8n** che qualifica i lead B2B in chat e restituisce uno **score 0–100**.
Gira interamente in locale con **Ollama** (nessun costo API, dati che non escono dal server).

*Conversational agent built with n8n that qualifies B2B leads in chat and returns a 0–100 score. Runs fully local with Ollama.*

## Come funziona

```
Chat Trigger → AI Agent ─┬─ Ollama Chat Model (llama3.1:8b)
                         └─ Memoria conversazione (10 messaggi)
```

1. Il lead scrive nella chat.
2. L'agente fa **una domanda alla volta**: azienda e settore, processo da automatizzare, urgenza, budget, email con consenso.
3. Alla fine restituisce un blocco `LEAD_JSON` con i dati raccolti e lo score.

### Regole di scoring

| Criterio | Punti |
|---|---|
| Bisogno chiaro | +30 |
| Urgenza alta / media | +25 / +15 |
| Budget indicato | +25 |
| Email con consenso al ricontatto | +20 |

## Installazione

1. In n8n: **Import from file** → `workflow/demo-lead-qualifier-agent.json`
2. Nodo *Ollama Chat Model*: credenziale con URL `http://localhost:11434`
3. `ollama pull llama3.1:8b`
4. **Open chat** e prova.

## Stack

n8n · Ollama · LLM locali · prompt engineering

## Prossimi passi

- Salvataggio dei lead qualificati su Google Sheets / Supabase
- Notifica Telegram per i lead con score ≥ 60
- Report PDF automatico (Gotenberg)

## Autore

**Andrii Kovalevush** – automazioni n8n e AI agent
