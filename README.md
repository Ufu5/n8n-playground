# n8n AI Automation Learning Hub

A hands-on workspace for building, testing and documenting AI workflows and agents using n8n

---

## Quick start

1. **Set up n8n:** Start an **n8n Cloud** instance or self-host the Community Edition (e.g., via Docker).
2. **Gather API credentials:** Create API keys or OAuth connections for your LLM provider and target apps (such as OpenAI/Gemini, Google Sheets, Slack, or Gmail).
3. **Import a workflow:** In n8n, go to **Workflows → Import from File** and load a `.json` workflow file.
4. **Wire credentials & test:** Attach your credentials to each node, run manual executions to inspect input/output JSON at every step, and adjust prompts or parameters.
5. **Activate:** Turn on the workflow once outputs are reliable and safe.

---

## Suggested learning path

1. **LLM Triage or Summarizer:** Trigger on an incoming email, form, or RSS/webhook item, classify or summarize it with an LLM, and write results to Google Sheets or Slack.
2. **RAG & Human-in-the-Loop:** Ground responses with documents/vector search and add approval or draft steps before external side effects (like sending emails or publishing).

---

## Repository Structure

```text
.
├── README.md
├── workflows/
│   ├── 01-ai-triage-and-summary.json
│   ├── 02-chat-agent-with-memory.json
│   └── 03-tool-enabled-agent.json
└── docs/
    └── credentials-and-env.md
