# BioCatalystFeed MCP plugin

Connects Cursor, Grok Bot and other MCP clients to the hosted **BioCatalystFeed** remote MCP endpoint, a read-only window onto public biotech catalyst and regulatory data.

The hosted server exposes **30 read-only tools**. Every record links back to its primary public source.

- **Publisher:** BioCatalystFeed ([biocat.ai](https://biocat.ai)), a trade name of Principled Investments LLC
- **Endpoint:** `https://mcp.biocat.ai/mcp` (MCP Streamable HTTP)
- **Authentication:** none. The public tier is read-only and needs no API key.
- **Rate limits:** 30 requests per minute and 200 tool calls per UTC day, per IP address.
- **Docs:** [biocat.ai/mcp](https://biocat.ai/mcp/) · **Privacy:** [biocat.ai/privacy](https://biocat.ai/privacy/) · **Terms:** [biocat.ai/terms/](https://biocat.ai/terms/)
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

## What you can look up

Use the hosted tools to answer source-linked questions such as:

- Resolve a drug, brand, development code or synonym to a canonical program, or list known programs for a gene or target.
- Inspect one company's or sponsor's clinical pipeline, FDA applications, papers and company-disclosed PDUFA date candidates.
- Check FDA Orange Book patents and exclusivity, Purple Book biologic listings, and orphan designations or exclusivity end dates.
- Follow EMA centrally authorised medicines and EU indication extensions, plus Health Canada Notices of Compliance and submissions under review.
- Read licensing and collaboration terms disclosed in biotech and pharma SEC 8-K Item 1.01 filings.
- Track FDA PDUFA, advisory committee, approval, complete response letter, recall and REMS events; ClinicalTrials.gov milestones; and PubMed papers with retraction checks.

## Tools

### Drug and target pipelines

| Tool | What it returns | Primary source |
| --- | --- | --- |
| `drug_program_lookup` | Canonical drug or clinical-program record from a name, brand, development code, synonym, RxCUI or Open Targets ID, including modality, targets, lead indications, sponsors and linked trials. | Open Targets, RxNorm, NCI Thesaurus, ClinicalTrials.gov |
| `programs_by_target` | Known drug programs for a gene symbol, target name or Ensembl ID, with modality, mechanism, indications, clinical stage, sponsors and a short trial summary. | Open Targets, ClinicalTrials.gov |

### Company and sponsor pipelines

| Tool | What it returns | Primary source |
| --- | --- | --- |
| `sponsor_pipeline` | One sponsor's ClinicalTrials.gov pipeline, grouped by phase and status, with active trials ordered by primary completion date. | ClinicalTrials.gov |
| `company_profile` | One company or ticker: trial pipeline, FDA applications and recent approvals, NIH grants, PubMed papers, and company-disclosed PDUFA date candidates from SEC 8-K filings. | ClinicalTrials.gov, openFDA, NIH RePORTER, PubMed, SEC EDGAR |

### FDA Orange Book, Purple Book and orphan programs

| Tool | What it returns | Primary source |
| --- | --- | --- |
| `orange_book_protections` | Orange Book patent and exclusivity listings for a drug, applicant or application, soonest expiry first. Give at least one filter. | FDA Orange Book |
| `orange_book_loe` | Last listed Orange Book protection for each matching application (loss-of-exclusivity date), soonest first. | FDA Orange Book |
| `purple_book_products` | Licensed biologics, one row per BLA, including biosimilars and interchangeables. | FDA Purple Book |
| `purple_book_exclusivity` | Biologic exclusivity expiry dates listed in the Purple Book: reference-product, first-interchangeable and orphan. | FDA Purple Book |
| `purple_book_biosimilar_landscape` | Each reference biologic with its licensed biosimilars and interchangeables, including the listed reference exclusivity date. | FDA Purple Book |
| `orphan_designations` | FDA orphan drug designations with sponsor, designated condition and any later orphan approval. | FDA OOPD |
| `orphan_exclusivity` | Orphan-drug exclusivity end dates (7 years from an orphan approval), soonest first. | FDA OOPD |

### International regulators

| Tool | What it returns | Primary source |
| --- | --- | --- |
| `ema_medicines` | EU centrally authorised medicines and their latest EMA event: CHMP opinion, Commission decision, refusal, withdrawal or suspension. | EMA |
| `ema_indication_extensions` | EU extension-of-indication procedures: CHMP opinions on new uses for authorised medicines, and withdrawn applications. | EMA |
| `health_canada_notices` | Health Canada Notices of Compliance, including new active substances, priority reviews and NOC/c. | Health Canada |
| `health_canada_submissions` | Health Canada submissions accepted into review and how completed ones ended. | Health Canada |

### Licensing deal terms

| Tool | What it returns | Primary source |
| --- | --- | --- |
| `licensing_deal_terms` | Licensing and collaboration deal terms disclosed in biotech and pharma SEC 8-K Item 1.01 filings: counterparty, and upfront, milestone and royalty snippets where the filing states them. | SEC EDGAR |

### FDA decisions, trials, papers and safety programs

| Tool | What it returns | Primary source |
| --- | --- | --- |
| `fda_decisions` | Upcoming and recent FDA decision events: company-disclosed PDUFA dates from SEC 8-K filings, advisory committee meetings, Drugs@FDA approvals and complete response letters. | SEC EDGAR, Federal Register, openFDA |
| `fda_adcom_meetings` | FDA advisory committee meeting notices, newest first. | Federal Register |
| `fda_approvals` | Drugs@FDA applications and submissions for a sponsor. | openFDA |
| `fda_complete_response_letters` | FDA complete response letters for NDAs and BLAs, with company, application, letter date, approval status since the letter, deficiency topics and the PDF link. | openFDA |
| `fda_drug_recalls` | FDA drug recalls by firm, drug, application, class or status. | openFDA |
| `rems_programs` | FDA REMS safety programs by product or application number, including current elements and whether FDA released the program. | FDA REMS@FDA |
| `search_trials` | Clinical trials by sponsor, condition, intervention, phase or status. | ClinicalTrials.gov |
| `get_trial` | One ClinicalTrials.gov trial by NCT ID. | ClinicalTrials.gov |
| `readout_calendar` | Clinical trial primary completion dates in a date window. Default: active industry Phase 2/3 trials in the next 90 days. | ClinicalTrials.gov |
| `trials_at_risk` | Trials that recently stopped, or whose estimated primary completion date has passed while the trial is still active. | ClinicalTrials.gov |
| `condition_landscape` | One disease area: sponsors with active trials by phase, new entrants, newly posted trials, upcoming primary completions and recently stopped trials. | ClinicalTrials.gov |
| `condition_momentum` | Side-by-side trial activity for 1–8 disease areas, with a documented momentum score based on registry counts. | ClinicalTrials.gov |
| `search_papers` | Biomedical papers in PubMed by keyword. Citation metadata and links only. | PubMed, Europe PMC |
| `paper_retraction_check` | Whether papers have a retraction, partial retraction, expression of concern or correction notice. Checks up to 50 PMIDs or DOIs. | PubMed, Crossref (incl. Retraction Watch), OpenAlex |

Records carry `source_url`, `verified_as_of` and `verify_hash` so answers can be checked against the original record.

## Example prompts

- "Look up the drug program for resmetirom, including synonyms, targets, lead indications and active trials."
- "Which known programs target PCSK9, and what is the highest clinical stage for each?"
- "Show Viking Therapeutics' clinical pipeline grouped by phase, with upcoming primary completion dates."
- "Give me a company profile for MDGL: trials, FDA applications, recent papers and any company-disclosed PDUFA dates."
- "What Orange Book patents and exclusivities are listed for semaglutide, and what is the last listed protection date for each application?"
- "List Purple Book exclusivity dates for Humira and the licensed biosimilars that reference it."
- "Which FDA orphan designations were granted in the last 30 days for ALS?"
- "Show recent EMA centrally authorised medicines and EU indication-extension opinions for oncology products."
- "Which Health Canada Notices of Compliance and submissions under review mention a new active substance in the last 90 days?"
- "Find licensing deal terms disclosed in biotech 8-K filings over the last 30 days, and link each filing."
- "Show upcoming FDA decision events for the next 120 days: company-disclosed PDUFA dates, advisory committee meetings, approvals and complete response letters."
- "Which industry Phase 3 trials in obesity have a primary completion date in the next 60 days?"
- "Check PMID 9500320 for retractions or expressions of concern."

## Notes

This repository holds the plugin manifest, MCP configuration and a bundled skill, released under the MIT License. The hosted service itself is governed by the [Terms of Service](https://biocat.ai/terms/). The full source-available CLI and MCP server is at [github.com/biocatalystfeed/biocatalystfeed](https://github.com/biocatalystfeed/biocatalystfeed).

Data comes from public and primary sources and is for information only. FDA does not publish PDUFA dates; dates returned by `fda_decisions` and `company_profile` are company-disclosed candidates from SEC filings and often move. Orange Book patents are listed by the applicant. A CHMP opinion is a recommendation; the European Commission decides. An orphan designation, a Health Canada submission accepted into review, and a REMS program are regulatory records, distinct from an approval. `none_found` on a retraction check means no notice was found.

Not medical, legal or investment advice. Do not treat these records as efficacy, comparative or approval-odds claims.
