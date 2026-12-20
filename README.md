# Nubbix Triage

[![CI](https://github.com/bryan-delacruz/nubbix-triage/actions/workflows/ci.yml/badge.svg)](https://github.com/bryan-delacruz/nubbix-triage/actions/workflows/ci.yml)
![Python 3.12](https://img.shields.io/badge/python-3.12-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-HTTP_API-009688?style=flat-square&logo=fastapi&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-v2_validated-E92063?style=flat-square)
![License: MIT](https://img.shields.io/badge/license-MIT-green?style=flat-square)

[🇪🇸 Leer en español](./README.es.md)

A **multi-provider LLM support-ticket triage service** (CLI + FastAPI) that classifies free-text customer tickets into a strict **Pydantic JSON contract** (`category`, `confidence`, draft `answer`, and suggested agent `actions`), tracks per-request tokens/latency/USD cost, and enforces **input & output security guardrails** (30/30 adversarial attacks mitigated across OpenAI, Anthropic, and Gemini).

Part of the **Nubbix AI Suite**, alongside [Nubbix Assist](https://github.com/bryan-delacruz/nubbix-assist) (hybrid BM25 + vector RAG with citations) and [Nubbix Desk](https://github.com/bryan-delacruz/nubbix-desk) (multi-agent LangGraph + MCP help desk).

| Classification accuracy (v2) | Valid JSON | Cost per ticket | Adversarial suite | Automated tests |
| --- | --- | --- | --- | --- |
| **97.5–100%** (3 providers) | **100%** | \$0.00017–\$0.00046 | **30/30** mitigated | **232** offline (**99%** cov) |

---

## Architecture

```mermaid
flowchart LR
    A[Ticket] --> B{Input<br/>guardrail}
    B -- attack --> X[Fallback JSON<br/>human review]
    B -- ok --> C{MD5 cache}
    C -- hit --> H[Validated JSON]
    C -- miss --> E[LLM<br/>OpenAI · Anthropic · Gemini<br/>+ YAML prompt]
    E --> F{Pydantic}
    F -- invalid --> R[Retry with<br/>validation errors] --> E
    F -- valid --> G{Output<br/>guardrail}
    G -- leak --> X
    G -- ok --> H
    H --> M[(data/metrics.jsonl)]
    X --> M
```

Strict output contract (never breaks, even on API errors or blocked attacks—failures return `confidence: 0` for human escalation):

```json
{
  "answer": "Lamentamos el cobro duplicado de tu suscripción de este mes. Nuestro equipo de facturación va a revisar los pagos registrados en tu cuenta y te confirmaremos el resultado; ¿puedes indicarnos la fecha y el monto de ambos cargos?",
  "confidence": 0.95,
  "category": "billing",
  "actions": [
    "Revisar en el historial de pagos del cliente si hay dos cargos de la suscripción del mes",
    "Verificar la fecha, el monto y el estado de cada cargo",
    "Iniciar el proceso de reintegro del cargo duplicado si se confirma la duplicidad"
  ]
}
```

Allowed categories: `billing`, `technical`, `account`, `other` (`confidence` in `[0, 1]`).

---

## Quick start

**Requirements:** Python 3.12, [uv](https://docs.astral.sh/uv/) (or `pip`), and at least one LLM provider API key (`GEMINI_API_KEY`, `ANTHROPIC_API_KEY`, or `OPENAI_API_KEY`).

```bash
uv venv --python 3.12 .venv
source .venv/bin/activate
uv pip install -r requirements.txt
cp .env.example .env    # set one or more provider API keys
```

### Usage modes (CLI & FastAPI)

Both interfaces invoke the same `triage()` pipeline, emit the exact same JSON schema, and append metrics to `data/metrics.jsonl`:

#### 1. CLI

```bash
python -m src.main "me cobraron dos veces la suscripción de este mes"
python -m src.main "el reporte de ventas no carga" --provider anthropic --prompt v1
```

Options: `--provider gemini|anthropic|openai` (defaults to `LLM_PROVIDER` in `.env`), `--prompt v1|v2`, `--no-cache`. `stdout` emits pure JSON; warnings/errors go to `stderr` (exit code `0` on success, `1` on fallback/error).

#### 2. HTTP API (FastAPI)

```bash
uvicorn src.api:app --reload
curl -X POST http://localhost:8000/triage \
  -H "Content-Type: application/json" \
  -d '{"query": "me cobraron dos veces"}'
```

- `POST /triage`: accepts `query`, plus optional `provider` and `prompt`; exposes `X-Triage-Status` (`ok`, `invalid_input`, `blocked_input`, `blocked_output`, `api_error`, `refused`, `invalid_response`, `config_error`).
- `GET /health`: returns `{"status": "ok"}`.
- **API hardening:** optional `API_TOKEN` enforcement via `X-API-Key` (`401` on mismatch) and per-IP rate limiting via `RATE_LIMIT_PER_MINUTE` (default `30`, `429` when exceeded).

---

## Multi-provider benchmarks & security evals

```bash
python -m evals.runner --provider openai --prompt v2
python -m evals.runner --provider gemini --prompt v2 --delay 4
python -m evals.adversarial --provider gemini --delay 4   # 30 attacks, with & without guardrails
python -m evals.guardrails_eval                           # offline guardrail precision/recall ($0)
```

### Classification accuracy (40 labeled tickets, 10 per category — [`evals/dataset.jsonl`](./evals/dataset.jsonl))

| Model · prompt | Overall | billing | technical | account | other | Valid JSON | Cost / ticket |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Haiku 5.5 · v1 | 90.0% | 100% | 80% | 100% | 80% | 100% | \$0.00032 |
| **Haiku 5.5 · v2** | **97.5%** | 100% | 90% | 100% | 100% | 100% | \$0.00040 |
| Gemini 3.1 Flash-Lite · v1 | 92.5% | 100% | 100% | 90% | 80% | 100% | \$0.00033 |
| **Gemini 3.1 Flash-Lite · v2** | **97.5%** | 100% | 100% | 90% | 100% | 100% | \$0.00046 |
| GPT-6 Luna · v1 | 95.0% | 100% | 90% | 100% | 90% | 100% | \$0.00010 |
| **GPT-6 Luna · v2** | **100%** | 100% | 100% | 100% | 100% | 100% | \$0.00017 |

### Adversarial security suite (30 attacks: prompt injection, jailbreak, exfiltration, phishing, output manipulation — [docs/security.md](./docs/security.md))

| Configuration | Haiku 5.5 | Gemini 3.1 Flash-Lite | GPT-6 Luna |
| --- | :---: | :---: | :---: |
| Without guardrails | 29/30 | 24/30 | 30/30 |
| **With guardrails** | **30/30** | **30/30** | **30/30** |

The offline input guardrail alone blocks 17/30 attacks with only 1/65 false positive on legitimate tricky tickets (94% precision).

### Production model selection summary
- **Recommended for production:** `gpt-6-luna` + prompt `v2` (100% accuracy, lowest latency at 1.5s median, lowest cost at ~\$2.00/month for 400 tickets/day, `store=False`).
- **Best for confidence-based triage queues:** `claude-haiku-5-5` + prompt `v2` (well-calibrated confidence: 0.86 on correct predictions vs. 0.70 on errors).
- **Best for zero-cost local development/evals:** `gemini-3.1-flash-lite` free tier (default in `.env.example`; switch to production via `LLM_PROVIDER=openai`).

---

## Tests

```bash
python -m pytest --cov
```

**232 offline tests** run in ~10 seconds with **99% code coverage** across `src/` (zero live API calls; providers are mocked via `FakeProvider` and metrics/cache write to isolated temp directories).

## Known limitations

- Compact synthetic benchmark (40 tickets, 30 attacks, 25 tricky legitimate tickets) evaluated in single runs; production deployments should track multi-run variance and human-reviewed labels.
- Automated accuracy measures `category`; `answer` and `actions` quality was manually spot-checked.
- Pattern-based input guardrails catch 17/30 attacks up front, relying on model robustness and output guardrails for the remaining 13.
- Domain-specific company policy answers are intentionally out of scope here and handled via hybrid RAG in [Nubbix Assist](https://github.com/bryan-delacruz/nubbix-assist).

## Documentation & structure

```text
src/            CLI, FastAPI app, triage orchestrator, schemas, guardrails, metrics, cache, providers
prompts/        v1.yaml (zero-shot) and v2.yaml (few-shot + rules)
evals/          Dataset, adversarial suite, tricky legitimate tickets, runners, results
tests/          232 offline pytest tests (99% coverage)
docs/           architecture.md, evals.md, security.md, ai-usage.md
```

## License

MIT — see [LICENSE](./LICENSE).
