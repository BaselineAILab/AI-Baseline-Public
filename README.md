# AI Baseline Public

This repository hosts public AI Baseline artifacts, examples, and reference workflows. It is intended as a lightweight distribution point for materials that help users evaluate or integrate with AI Baseline products, including notebooks and reference outputs.

The contents of this repository may change over time as additional examples and public artifacts are released.

## Public Integration Paths

```mermaid
%% Flowchart: Verified public integration paths to AI Baseline S&P 500
flowchart TD
    subgraph RemoteMCP["Remote MCP (Recommended for Chat Clients)"]
        direction LR
        chatClient["Claude or MCP Client"]:::trigger
        mcpConnect["Browser Sign-In (/connect)"]:::primary
        mcpServer["Remote MCP (mcp.ai-baseline.dev/baseline/sandp500)"]:::ai
        chatClient --> mcpConnect
        mcpConnect -->|"OAuth grant"| mcpServer
    end

    subgraph NotebookFlow["REST v2 Example Workflow"]
        direction LR
        restApi["REST v2 (api.ai-baseline.dev/baseline/sandp500/v2)"]:::ai
        notebook["Research Notebook (Local Compaction & Credentials)"]:::trigger
        openRouter["OpenRouter LLM (Themes, Audit & Grounded Note)"]:::success
        notebook -->|"POST /query (X-API-Key)"| restApi
        restApi -->|"Evidence, source_registry & notices"| notebook
        notebook -->|"OpenRouter API key: audit & compacted context"| openRouter
        openRouter -->|"Themes, follow-up queries & note"| notebook
    end

    RemoteMCP ~~~ NotebookFlow

    classDef trigger fill:#fed7aa,stroke:#c2410c,color:#374151
    classDef primary fill:#3b82f6,stroke:#1e3a5f,color:#ffffff
    classDef ai fill:#ddd6fe,stroke:#6d28d9,color:#374151
    classDef success fill:#a7f3d0,stroke:#047857,color:#374151
```

## Repository Contents

| Path | Description |
| --- | --- |
| `Claude/ai-baseline.mcpb` | Archived MCPB 0.1.3 Desktop extension retained for compatibility reproduction. |
| `Claude/ai-baseline-skill.zip` | Archived skill retained for historical reproduction. |
| `Notebooks/financial_research_pipeline.ipynb` | Example text-to-research notebook that extracts investment themes from source text, queries AI Baseline, and produces a grounded investment note. |
| `Notebooks/podcast_transcript.md` | Sample source transcript used as example input for the financial research notebook. |
| `Notebooks/investment_note.pdf` | Historical example output; it does not demonstrate the current citation workflow. |
| `Notebooks/.env.example` | Environment variable template for local API credentials used by the notebook. |
| `tests/test_notebook_citations.py` | Offline unit tests verifying answer-stage citation and context compaction invariants. |

## Claude remote MCP connection

Open [Connect AI Baseline S&P 500](https://mcp.ai-baseline.dev/baseline/sandp500/connect)
and follow the remote connection instructions for your client. Authentication uses
the browser sign-in flow. The canonical MCP URL is
`https://mcp.ai-baseline.dev/baseline/sandp500`.

The packaged files under `Claude/` are historical artifacts. The supported setup
uses the remote connection; it does not require installing a local MCP server or
releasing a separate Claude skill.

## Notebook Example

The notebook targets `https://api.ai-baseline.dev/baseline/sandp500/v2` and uses your
existing AI Baseline API key.

The `Notebooks` directory contains a self-contained research workflow that:

1. Loads a text or Markdown source file.
2. Extracts investment-relevant themes using OpenRouter.
3. Retrieves initial supporting evidence from AI Baseline (`POST /query`).
4. When `ENABLE_AI_BASELINE_FOLLOWUPS = True` (the default), runs a notebook-side coverage audit (`plan_ai_baseline_followups()`) that sends up to 30,000 characters of uncompacted initial retrieval context to OpenRouter and optionally issues up to two follow-up AI Baseline queries.
5. Compacts the combined evidence locally (`compact_ai_baseline_context()`), preserving attribution units and verbatim citation links, then sends the compacted context to OpenRouter (`openrouter_text()`) to generate a grounded research note.
6. Exports the result as Markdown and, when PDF dependencies are available, PDF.

```mermaid
%% Flowchart: Financial research notebook pipeline with pre-compaction follow-up audit and local compaction
flowchart TD
    sourceDoc["Source Text or Markdown"]:::trigger
    themeExtract["Theme Extraction (OpenRouter LLM)"]:::ai
    baselineQuery["Initial AI Baseline POST /query (agentic_research, high)"]:::primary
    followupAudit["Pre-Compaction Follow-Up Audit (OpenRouter LLM, default on, up to 30,000 uncompacted chars)"]:::ai
    followupQuery["Optional Follow-Up POST /query (up to 2 queries)"]:::primary
    compaction["Notebook-Side Citation-Preserving Compaction"]:::decision
    noteGen["Grounded Note Synthesis (OpenRouter LLM)"]:::ai
    exports["Markdown and Optional PDF Output"]:::success

    sourceDoc --> themeExtract
    themeExtract -->|"Initial topic queries"| baselineQuery
    baselineQuery -->|"ENABLE_AI_BASELINE_FOLLOWUPS = True (default)"| followupAudit
    baselineQuery -->|"Follow-ups disabled"| compaction
    followupAudit -->|"Planned gap queries"| followupQuery
    followupAudit -->|"No follow-ups needed"| compaction
    followupQuery -->|"Combined initial & follow-up context"| compaction
    compaction -->|"Whole entries, source_registry & verbatim links"| noteGen
    noteGen --> exports

    classDef trigger fill:#fed7aa,stroke:#c2410c,color:#374151
    classDef primary fill:#3b82f6,stroke:#1e3a5f,color:#ffffff
    classDef ai fill:#ddd6fe,stroke:#6d28d9,color:#374151
    classDef decision fill:#fef3c7,stroke:#b45309,color:#374151
    classDef success fill:#a7f3d0,stroke:#047857,color:#374151
```

To run the notebook locally:

```bash
cd Notebooks
cp .env.example .env
```

Then add local values for:

```bash
OPENROUTER_API_KEY=
AI_BASELINE_API_KEY=
```

Open `financial_research_pipeline.ipynb` in Jupyter or another compatible notebook environment and run the cells from top to bottom. The notebook installs missing Python packages when configured to do so, and writes run artifacts under `Notebooks/ai_baseline_research_output/`.

The answer-stage compaction preserves provider instructions and notices, complete
evidence entries and their citation records, and all source metadata needed by
retained entries. Entries that cannot fit are omitted whole with an explicit notice.
Offline regression checks do not run the notebook or make model/API calls:

```bash
python3 tests/test_notebook_citations.py
```

The retained example PDF is archival. Generate a new answer through your authorized
connection to obtain fresh links; do not reuse URLs from saved output after expiry.

## Credentials

Credentials are intentionally not included in this repository. Keep real API keys in local environment variables or local `.env` files only. The provided `.env.example` file is a template and should not contain secrets.

## Intended Audience

This repository is for users, partners, and evaluators who need public AI Baseline examples or packaged integration artifacts. It is not the primary product source tree for AI Baseline services.

## Support

For AI Baseline documentation and support resources, visit:

- https://www.ai-baseline.com
- https://docs.ai-baseline.com

## License

See [LICENSE](LICENSE) for the terms that apply to company-owned material.
