# BioCatalystFeed MCP plugin

Connects Cursor, Grok Bot and other MCP clients to the hosted **BioCatalystFeed** remote MCP endpoint, a read-only window onto public biotech catalyst and regulatory data.

- **Publisher:** BioCatalystFeed ([biocat.ai](https://biocat.ai)), a trade name of Principled Investments LLC
- **Endpoint:** `https://mcp.biocat.ai/mcp` (MCP Streamable HTTP)
- **Authentication:** none. The public tier is read-only and needs no API key.
- **Rate limits:** 30 requests per minute and 200 tool calls per UTC day, per IP address.
- **Docs:** [biocat.ai/mcp](https://biocat.ai/mcp/) · **Privacy:** [biocat.ai/privacy](https://biocat.ai/privacy/) · **Terms:** [biocat.ai/terms](https://biocat.ai/terms/)
- **Support:** contact@biocat.ai

## Install

Install from the Cursor / Grok Bot marketplace once listed, or add the server manually:

```json
{
  "mcpServers": {
    "biocatalystfeed": {
      "url": "https://mcp.biocat.ai/mcp"
    }
  }
}
```

## Tools

| Tool | Title | Primary source |
| --- | --- | --- |
| `search_trials` | Search clinical trials | ClinicalTrials.gov |
| `get_trial` | Get a clinical trial by NCT ID | ClinicalTrials.gov |
| `readout_calendar` | Clinical trial readout calendar | ClinicalTrials.gov |
| `trials_at_risk` | Trials at risk (stopped, overdue or stale) | ClinicalTrials.gov |
| `condition_landscape` | Disease landscape by sponsor and phase | ClinicalTrials.gov |
| `condition_momentum` | Compare disease areas by trial momentum | ClinicalTrials.gov |
| `fda_approvals` | FDA drug approvals by sponsor (Drugs@FDA) | openFDA |
| `fda_complete_response_letters` | FDA complete response letters | openFDA |
| `fda_drug_recalls` | FDA drug recalls | openFDA |
| `rems_programs` | FDA REMS safety programs | FDA REMS@FDA |
| `fda_decisions` | FDA decision calendar (PDUFA dates, AdComs, approvals, CRLs) | SEC EDGAR, Federal Register, openFDA |
| `fda_adcom_meetings` | FDA advisory committee meeting notices | Federal Register |
| `health_canada_submissions` | Health Canada drug submissions under review | Health Canada |
| `search_papers` | Search biomedical papers (PubMed) | PubMed, Europe PMC |
| `paper_retraction_check` | Paper retraction check | PubMed, Crossref (incl. Retraction Watch), OpenAlex |

## Example prompts

- "Which industry Phase 3 trials in obesity have a primary completion date in the next 60 days?"
- "Show upcoming FDA decision events for the next 120 days: company-disclosed PDUFA dates, advisory committee meetings, approvals and complete response letters."
- "What deficiency topics did FDA raise in complete response letters issued since January 2026?"
- "Give me a landscape of ALS: sponsors with active trials by phase, recent entrants and recently stopped trials."
- "Check PMID 9500320 for retractions or expressions of concern."

## Notes

This repository holds only the plugin manifest and MCP configuration, released under the MIT License. The hosted service itself is governed by the [Terms of Service](https://biocat.ai/terms/). The full source-available CLI and MCP server is at [github.com/biocatalystfeed/biocatalystfeed](https://github.com/biocatalystfeed/biocatalystfeed).

Data comes from public sources and is for information only. Not medical or investment advice.
