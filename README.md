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
        notebook["Research Notebook (X-API-Key)"]:::trigger
        restApi["REST v2 (api.ai-baseline.dev/baseline/sandp500/v2)"]:::ai
        openRouter["OpenRouter LLM (Grounded Note)"]:::success
        notebook -->|"POST /query"| restApi
        restApi -->|"Compacted evidence and citations"| openRouter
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
2. Extracts investment-relevant themes.
3. Retrieves supporting evidence from AI Baseline.
4. Generates a grounded research note using an OpenRouter-hosted model.
5. Exports the result as Markdown and, when PDF dependencies are available, PDF.

```mermaid
%% Flowchart: Financial research notebook pipeline and citation-preserving compaction
flowchart TD
    sourceDoc["Source Text or Markdown"]:::trigger
    themeExtract["Theme Extraction (OpenRouter LLM)"]:::ai
    baselineQuery["AI Baseline POST /query (agentic_research, high)"]:::primary
    compaction["Citation-Preserving Compaction"]:::decision
    noteGen["Grounded Note Synthesis (OpenRouter LLM)"]:::ai
    exports["Markdown and Optional PDF Output"]:::success

    sourceDoc --> themeExtract
    themeExtract -->|"Topic and follow-up queries"| baselineQuery
    baselineQuery -->|"agent_context, source_registry, notices"| compaction
    compaction -->|"Whole entries and verbatim links"| noteGen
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
