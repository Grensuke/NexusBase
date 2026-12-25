# NexusBase

**Find software by describing what you need it to do.**

> “I need to turn PDFs into Markdown on a machine that must stay offline.”

A PDF reader might match the keywords and still fail the task. NexusBase extracts requirements, retrieves candidates from a local catalog and checks whether a tool or combination of tools covers the required steps. The response includes matched capabilities, evidence and gaps for review.

[Run locally](#run-locally) · [Example response data](backend/e2e_results.json) · [Benchmark results](#benchmark-results) · [Engineering notes](docs/README.md)

## From question to recommendation

```mermaid
flowchart TD
    A[Problem description] --> B[Extract requirements with Ollama]
    B --> C[Rank catalog entries by weighted terms]
    D[Local capability catalog] --> C
    C --> E{Any candidates?}
    E -->|Yes| F[Assess evidence and check constraints]
    E -->|No| G[Return no suitable solution]
    F --> H[Report valid paths, gaps or failures]
```

| Stage | What the code does |
| --- | --- |
| [Interpret](backend/src/services/llmService.ts) | Extracts required capabilities and constraints through an OpenAI-compatible model endpoint. |
| [Retrieve](backend/src/services/retrievalService.ts) | Scores catalog terms. The [API](backend/src/index.ts) filters weak results and keeps at most four for evaluation. |
| [Compose](backend/src/services/compositionService.ts) | Checks requirements and compatibility when combining capabilities into a solution. |
| [Present](frontend/README.md) | Shows the interpreted problem, candidate evidence and solution paths in React. |

The current MVP reads a [JSON demo catalog](backend/src/services/nexusbase_demo_catalog.json) into memory. Database persistence and wider catalog coverage are planned.

## Run locally

Install a recent Node.js LTS release, npm and Ollama. Start Ollama locally and download the default model.

```bash
git clone https://github.com/Grensuke/NexusBase.git
cd NexusBase
ollama pull qwen3:8b
```

**API** · From the repository root, start the TypeScript service.

```bash
cd backend
npm ci
npx ts-node --transpile-only src/index.ts
```

The default model endpoint is `http://127.0.0.1:11434/v1/chat/completions`. Set `NEXUSBASE_LLM_BASE_URL` and `NEXUSBASE_LLM_MODEL` in the server environment to override it. Requests go to the configured model provider.

**Web app** · In another terminal at the repository root, run the following commands and open the address printed by Vite.

```bash
cd frontend
npm ci
npm run dev
```

### Try the API

```bash
curl http://localhost:3000/api/health
curl -X POST http://localhost:3000/api/discover \
  -H "Content-Type: application/json" \
  -d '{"problem":"Convert PDF files to Markdown locally without a cloud service."}'
```

A healthy HTTP server can still have an unavailable model. For discovery, inspect `status`, `problem_analysis`, `candidates` and `solution_paths`. A partial result highlights missing capabilities. An infrastructure error means the request could not be evaluated.

## Benchmark results

The [v0.2 validation report](validation/04_benchmark/reports/benchmark_v0.2_report.md) covers **10 evaluated scenarios out of 15**. Five had unavailable sources. Each metric uses its own denominator.

| Measure | Observed result |
| --- | ---: |
| Viable candidates retrieved | 4 of 14 (28.6%) |
| Required capabilities covered | 8 of 15 (53.3%) |
| Recommendations without supporting evidence | 0 of 16 |
| Valid solution paths | 1 of 6 (16.7%) |
| Correct handling of failure cases | 5 of 10 |

The system found evidence for the recommendations it made, but missed many viable candidates. Improving recall and verifying complete paths are the next priorities. This benchmark covers the validation pipeline and does not establish accuracy for every live API request.

## Developer checks

From `backend/` run `npx ts-node --transpile-only src/tests/runTests.ts` for the [retrieval and composition checks](backend/src/tests/runTests.ts). The package’s `npm test` script is still a placeholder. From `frontend/` use `npm run lint` and `npm run build`. See the [validation guide](validation/README.md) for research scripts and saved artifacts.
