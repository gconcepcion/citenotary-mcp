# CiteNotary Remote MCP Server (`citenotary-mcp`)

**Deterministic biomedical citation, Retraction Watch, ClinicalTrials.gov, NIH RePORTER, and HGNC gene verification for AI agents.**

- **Remote Streamable HTTP MCP Endpoint:** `https://citenotary.com/mcp` *(zero local Python/Node packages or database downloads)*
- **Free Sandbox API Key (`50` verifications/mo, no credit card):** [https://citenotary.com/app](https://citenotary.com/app)
- **Empirical 2026 Benchmark (129,932 Citations Across 2,500 Biomedical Preprints):** [https://citenotary.com/study](https://citenotary.com/study)
- **Offline Ed25519 Verification Public Key (JWK/PEM):** [`https://citenotary.com/.well-known/citenotary-key.json`](https://citenotary.com/.well-known/citenotary-key.json)

---

## Why AI Agents Need a Deterministic Biomedical Notary

LLMs routinely invent plausible PMIDs/DOIs, attach real identifiers to contradicted or unrelated claims, cite "zombie" papers retracted years prior, overlook `TERMINATED` ClinicalTrials.gov trials, or propagate Excel-corrupted gene symbols (`1-Mar` / `MARCH1` $\rightarrow$ `MARCHF1`).

In our [2026 audit of 2,500 biomedical preprints](https://citenotary.com/blog/2026-preprint-audit) (`129,932` references / `117,077` DOI citations), **23 manuscripts (`0.92%`)** contained hard registry failures (including **3 commercial biotech/pharma preprints**)—and **74% (14 of 19)** of retraction-citing preprints cited "zombie" papers that had already been formally retracted months or up to **21.1 years** before preprint upload (including a *Science* paper retracted in 2005 for ORI-investigated data fabrication).

---

## Quickstart (30 Seconds)

1. Grab a free `cn_live_...` API key (`50` verifications/month, no credit card) at **[https://citenotary.com/app](https://citenotary.com/app)**.
2. Connect your MCP client directly to `https://citenotary.com/mcp`:

### Claude Code (1-Liner)
```bash
claude mcp add --transport http citenotary https://citenotary.com/mcp \
  --header "Authorization: Bearer cn_live_YOUR_API_KEY"
```

### Cursor / Claude Desktop / Windsurf (`mcp.json`)
```json
{
  "mcpServers": {
    "citenotary": {
      "type": "http",
      "url": "https://citenotary.com/mcp",
      "headers": {
        "Authorization": "Bearer cn_live_YOUR_API_KEY"
      }
    }
  }
}
```

---

## Tools Exposed by `https://citenotary.com/mcp`

| MCP Tool | What It Verifies |
| :--- | :--- |
| `verify_citations` | Checks DOIs, PMIDs, claimed Title/Author/Year, and citing sentences against **PubMed**, **Crossref**, **EuropePMC**, and **74,800+ Retraction Watch** records—catching hallucinated IDs, zombie retractions, expressions of concern, and **abstract contradictions**. |
| `verify_clinical_trials` | Validates `NCT########` IDs against **ClinicalTrials.gov API v2**, flagging `TERMINATED`, `WITHDRAWN`, or `SUSPENDED` studies along with `whyStopped` safety/futility reasons. |
| `verify_nih_grants` | Verifies federal NIH grant numbers (`1R01CA...`, `R44GM...`) against **NIH RePORTER v2**, returning Contact PI, awardee institution, and cumulative funding. |
| `verify_gene_symbols` | Validates human gene symbols against **45,600+ official HGNC records** (`61,000+` aliases), catching hallucinated genes and Excel auto-date corruptions (`MARCH1`/`1-Mar` $\rightarrow$ `MARCHF1`, `SEPT2`/`2-Sep` $\rightarrow$ `SEPTIN2`). |
| `audit_scientific_text` | Audits an entire manuscript draft, regulatory memo, or BibTeX bibliography in a single call and optionally issues a tamper-evident **Ed25519 + HMAC-SHA256 QA Audit Certificate** (`/cert/<id>`) storing only the SHA-256 document hash (never confidential prose). |

---

## Privacy & Zero-Prose-Storage Guarantee

CiteNotary is built for confidential pre-IND regulatory submissions, medical communications agencies, patent filings, and biotech VC diligence. Web `.docx` uploads and API/MCP audits parse confidential prose **strictly in memory**, persisting only extracted public identifiers and the document's `SHA-256` cryptographic digest on issued QA Audit Certificates.
