# Skill: GST Case Law Research

A highly robust, modular CLI tool to research Goods and Services Tax (GST) case laws, judgments, and official CBIC circulars/notifications in India. Specifically designed to support larger plugins, agents, and appeal drafting engines with pristine, structured `--json` outputs and rich terminal rendering.

---

## 🛠️ CLI Installation

Install the CLI in editable mode inside your Python environment:
```bash
pip install -e .
```

This will register the global command `caselaws-cli`.

---

## 🚀 Capabilities & Command Schema

### 1. `search`
Search for relevant GST case laws, GSTAT rulings, or CBIC circulars.

*   **Syntax:** `caselaws-cli search "QUERY" [OPTIONS]`
*   **Options:**
    *   `-p, --provider [search|kanoon|cbic]`: The database provider to query. (Defaults to `search`).
        *   `search`: Free general search engine aggregator (highly robust fallback).
        *   `kanoon`: Targeted Indian Kanoon search (uses direct API if token is set, or scrapes free index).
        *   `cbic`: Targeted search focusing exclusively on official GST notifications and circulars.
    *   `-l, --limit INTEGER`: Max number of documents to return. (Defaults to 10).
    *   `--json`: Output results in pure, machine-readable JSON.

#### Standard JSON Response Schema:
```json
[
  {
    "title": "Commissioner of CGST vs. M/s Oasis Trading",
    "url": "https://indiankanoon.org/doc/12345678/",
    "source": "Indian Kanoon (API - Supreme Court)",
    "snippet": "The dispute relates to Input Tax Credit mismatch between GSTR-2A and GSTR-3B under CGST Act...",
    "date": "2024-03-12",
    "citation": "2024 (3) GSTL 123",
    "content": null,
    "metadata": {}
  }
]
```

---

### 2. `get`
Fetch the full text content of a case law or circular.

*   **Syntax:** `caselaws-cli get TARGET [OPTIONS]`
    *   `TARGET` can be either the direct URL of the document, or the 1-based index number of the document from the last executed search query.
*   **Options:**
    *   `--json`: Output full text in machine-readable JSON.

#### Standard JSON Response Schema:
```json
{
  "title": "Commissioner of CGST vs. M/s Oasis Trading",
  "url": "https://indiankanoon.org/doc/12345678/",
  "content": "Full judgment or circular text parsed and cleaned..."
}
```

---

### 3. `config`
Manage local configuration options.

*   **Commands:**
    *   `caselaws-cli config show`: Displays current settings (e.g., default limits, masked tokens).
    *   `caselaws-cli config set KEY VALUE`: Update a config value.
*   **Configurable Keys:**
    *   `indian_kanoon_token`: Set your official API token for direct Indian Kanoon database access.
    *   `default_provider`: The provider to default to if `-p` is omitted (e.g. `search`, `kanoon`, `cbic`).
    *   `default_limit`: Standard integer count of results per query.

---

## 🧩 Integration Strategy for Plugins

This CLI serves as a fast, CAPTCHA-proof agent resource. Appeal-drafting plugins can programmatically query it to find grounds of defense:

1.  **Search Cases:** Query the CLI:
    ```bash
    caselaws-cli search "Input tax credit mismatch section 16(4)" --json
    ```
2.  **Extract Text:** Fetch the full judgment text of the top matching case:
    ```bash
    caselaws-cli get 1 --json
    ```
3.  **Feed to Drafting LLM:** Feed the returned case content directly into the context window of your drafting engine to generate perfectly grounded grounds of appeal!
