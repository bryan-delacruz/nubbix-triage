# Nubbix Triage

[![CI](https://github.com/bryan-delacruz/nubbix-triage/actions/workflows/ci.yml/badge.svg)](https://github.com/bryan-delacruz/nubbix-triage/actions/workflows/ci.yml)
![Python 3.12](https://img.shields.io/badge/python-3.12-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-HTTP_API-009688?style=flat-square&logo=fastapi&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-v2_validated-E92063?style=flat-square)
![License: MIT](https://img.shields.io/badge/license-MIT-green?style=flat-square)

[🇺🇸 Read in English](./README.md)

**Servicio multi-proveedor de triage de tickets con LLMs** (CLI + FastAPI) que clasifica tickets en texto libre hacia un **contrato JSON validado con Pydantic** (`category`, `confidence`, borrador de `answer` y `actions` sugeridas), registra tokens/latencia/costo en USD y aplica **guardrails de entrada y salida** (30/30 ataques mitigados en OpenAI, Anthropic y Gemini).

Forma parte de la **suite Nubbix AI**, junto con [Nubbix Assist](https://github.com/bryan-delacruz/nubbix-assist) (RAG híbrido BM25 + vectorial con citas) y [Nubbix Desk](https://github.com/bryan-delacruz/nubbix-desk) (mesa de ayuda multi-agente con LangGraph + MCP).

| Accuracy (prompt v2) | JSON válido | Costo por ticket | Suite adversarial | Tests automatizados |
| --- | --- | --- | --- | --- |
| **97,5–100 %** (3 modelos) | **100 %** | \$0,00017–\$0,00046 | **30/30** mitigados | **232** offline (**99 %** cov) |

---

## Arquitectura

```mermaid
flowchart LR
    A[Ticket] --> B{Guardrail<br/>de entrada}
    B -- ataque --> X[JSON de respaldo<br/>revisión humana]
    B -- ok --> C{Caché MD5}
    C -- hit --> H[JSON validado]
    C -- miss --> E[LLM<br/>OpenAI · Anthropic · Gemini<br/>+ prompt YAML]
    E --> F{Pydantic}
    F -- inválido --> R[Reintento<br/>con errores] --> E
    F -- válido --> G{Guardrail<br/>de salida}
    G -- filtración --> X
    G -- ok --> H
    H --> M[(data/metrics.jsonl)]
    X --> M
```

Categorías válidas: `billing`, `technical`, `account`, `other` (`confidence` entre 0 y 1). Ante fallos o bloqueos devuelve un JSON de respaldo con `confidence: 0` para revisión humana.

---

## Instalación y uso rápido

```bash
uv venv --python 3.12 .venv
source .venv/bin/activate
uv pip install -r requirements.txt
cp .env.example .env    # completar al menos una API key (Gemini, Anthropic u OpenAI)
```

**CLI:**

```bash
python -m src.main "me cobraron dos veces la suscripción de este mes"
python -m src.main "el reporte de ventas no carga" --provider anthropic --prompt v1
```

**API HTTP (FastAPI):**

```bash
uvicorn src.api:app --reload
curl -X POST http://localhost:8000/triage -H "Content-Type: application/json" -d '{"query": "me cobraron dos veces"}'
```

Incluye `GET /health`, header `X-Triage-Status`, autenticación opcional por `X-API-Key` (`API_TOKEN`) y rate limit por IP (`RATE_LIMIT_PER_MINUTE`).

---

## Evals y pruebas

```bash
python -m evals.runner --provider openai --prompt v2
python -m evals.adversarial --provider gemini --delay 4   # 30 ataques
python -m evals.guardrails_eval                           # eval offline del guardrail ($0)
python -m pytest --cov                                    # 232 tests offline (99 % cobertura)
```

| Modelo · prompt v2 | Accuracy (40 tickets) | Ataques mitigados (con guardrails) | Costo / ticket | Latencia mediana |
| --- | :---: | :---: | :---: | :---: |
| **GPT-6 Luna** *(recomendado prod)* | **100 %** | **30/30** | \$0,00017 | 1,5 s |
| **Haiku 5.5** *(mejor calibración)* | **97,5 %** | **30/30** | \$0,00040 | 2,4 s |
| **Gemini 3.1 Flash-Lite** *(dev gratis)* | **97,5 %** | **30/30** | \$0,00046 | 3,7 s |

Detalle técnico en [docs/architecture.md](./docs/architecture.md), [docs/evals.md](./docs/evals.md) y [docs/security.md](./docs/security.md).

## Licencia

MIT — ver [LICENSE](./LICENSE).
