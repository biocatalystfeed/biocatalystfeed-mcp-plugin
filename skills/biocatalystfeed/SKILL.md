---
name: biocatalystfeed
description: Use BioCatalystFeed's 30 hosted read-only tools for public biotech catalyst and regulatory lookups, including drug and target pipelines, company and sponsor programs, FDA Orange Book and Purple Book protections, orphan designations, EMA and Health Canada records, SEC 8-K licensing deal terms, FDA decision events, ClinicalTrials.gov milestones, and PubMed papers with retraction checks.
---

# BioCatalystFeed

Use the hosted BioCatalystFeed MCP server at `https://mcp.biocat.ai/mcp` for read-only lookups of public biotech catalyst and regulatory records. The production server exposes **30 read-only tools**. Cite the primary source on every answer.

Website: https://biocat.ai · Support: contact@biocat.ai · Terms: https://biocat.ai/terms/

If the BioCatalystFeed tools are missing, tell the user to enable the `biocatalystfeed` plugin or connect `https://mcp.biocat.ai/mcp`.

## How to answer

- Prefer the tool that matches the question, then quote identifiers, dates and `source_url` from the returned records.
- Keep claims to what the primary record states. Data may be incomplete, delayed or wrong.
- PDUFA dates are company-disclosed candidates extracted from SEC 8-K filings. FDA does not publish PDUFA dates. Label them unverified and link the filing.
- Orange Book patents are listed by the applicant. FDA does not verify them. `orange_book_loe` is the last listed protection date, which is distinct from a generic-launch forecast.
- A CHMP opinion is an EMA recommendation. The European Commission takes the decision.
- An orphan designation, a Health Canada submission accepted into review, and a REMS program are regulatory records. Report them as such.
- Licensing deal terms are unverified extracts from 8-K Item 1.01 text. Tell the user to read the linked filing.
- `paper_retraction_check`: `none_found` means no notice was found.
- This plugin is for information only. Do not give medical, legal or investment advice, and do not make efficacy, comparative or approval-odds claims.

Free public tier: 30 requests per minute and 200 tool calls per UTC day, per IP address.

## Tools

### Drug and target pipelines

| Tool | Use it to |
| --- | --- |
| `drug_program_lookup` | Resolve a drug name, brand, development code, synonym, RxCUI or Open Targets ID to a canonical program record. |
| `programs_by_target` | List known drug programs for a gene symbol, target name or Ensembl ID. |

### Company and sponsor pipelines

| Tool | Use it to |
| --- | --- |
| `sponsor_pipeline` | Inspect one sponsor's ClinicalTrials.gov pipeline by phase and status. |
| `company_profile` | Inspect one company or ticker across trials, FDA applications, grants, papers and company-disclosed PDUFA candidates. |

### FDA Orange Book, Purple Book and orphan programs

| Tool | Use it to |
| --- | --- |
| `orange_book_protections` | Find Orange Book patent and exclusivity listings. Give at least one filter. |
| `orange_book_loe` | Find the last listed Orange Book protection date for matching applications. |
| `purple_book_products` | Find licensed biologics, including biosimilars and interchangeables. |
| `purple_book_exclusivity` | Track Purple Book exclusivity expiry dates. |
| `purple_book_biosimilar_landscape` | Compare a reference biologic with its licensed biosimilars and interchangeables. |
| `orphan_designations` | Find FDA orphan drug designations and any later orphan approval. |
| `orphan_exclusivity` | Track orphan-drug exclusivity end dates. |

### International regulators

| Tool | Use it to |
| --- | --- |
| `ema_medicines` | Find EU centrally authorised medicines and the latest EMA event. |
| `ema_indication_extensions` | Track EU extension-of-indication opinions and withdrawn applications. |
| `health_canada_notices` | Find Health Canada Notices of Compliance. |
| `health_canada_submissions` | Track Health Canada submissions accepted into review and completed outcomes. |

### Licensing deal terms

| Tool | Use it to |
| --- | --- |
| `licensing_deal_terms` | Find licensing and collaboration terms disclosed in biotech and pharma SEC 8-K Item 1.01 filings. |

### FDA decisions, trials, papers and safety programs

| Tool | Use it to |
| --- | --- |
| `fda_decisions` | Track company-disclosed PDUFA dates, AdCom meetings, approvals and complete response letters. |
| `fda_adcom_meetings` | Find FDA advisory committee meeting notices. |
| `fda_approvals` | Find Drugs@FDA applications and submissions for a sponsor. |
| `fda_complete_response_letters` | Find FDA complete response letters, deficiency topics and later application status. |
| `fda_drug_recalls` | Find FDA drug recalls by firm, drug, application, class or status. |
| `rems_programs` | Find FDA REMS safety programs and whether FDA released them. |
| `search_trials` | Search ClinicalTrials.gov by sponsor, condition, intervention, phase or status. |
| `get_trial` | Inspect one trial by NCT ID. |
| `readout_calendar` | Track sponsor-reported primary completion dates in a date window. |
| `trials_at_risk` | Find recently stopped trials and active trials past an estimated completion date. |
| `condition_landscape` | Inspect sponsors, phases, new entrants and stops in one disease area. |
| `condition_momentum` | Compare registry trial activity across 1–8 disease areas. |
| `search_papers` | Search PubMed for citation metadata and links. |
| `paper_retraction_check` | Check up to 50 PMIDs or DOIs for retraction, expression-of-concern or correction notices. |
