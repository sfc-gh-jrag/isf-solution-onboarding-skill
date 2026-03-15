# Guardrails Reference

## 1. URL Validation Guardrail

**NEVER use placeholder URLs — only real URLs from Glean results.**

| Rule | Detail |
|------|--------|
| FORBIDDEN | URLs like `https://docs.google.com/document/d/1pophealth_talktrack` or any fabricated ID |
| REQUIRED | URLs returned by Glean search/chat results, browser navigation, or `read_document` |
| Checklist | URL from Glean tool? Contains real doc ID? Not fabricated? |
| If missing | Use `"NO_URL_AVAILABLE"` — never fabricate |

**Extraction sources:**
- Glean Search: Copy from `Link:` field exactly
- Glean Chat: Extract from citations
- Browser: Copy from address bar
- Missing: Set to `"NO_URL_AVAILABLE"` with explanatory note

## 2. SME/Contact Information Guardrail

**NEVER fabricate contact information.**

| Rule | Detail |
|------|--------|
| FORBIDDEN | `mailto:firstname.lastname@snowflake.com` (unless from employee_search), generic names, guessed titles |
| REQUIRED | Name, email, and role ALL returned by `mcp_glean_mcp_employee_search` or document metadata |
| If no SME found | Omit the SME section entirely |

**Verification checklist per contact:**
- [ ] Name from Glean employee_search or document metadata
- [ ] Email from Glean (not constructed from name)
- [ ] Role/Title from Glean results

## 3. Primary Asset-First Messaging Principle

**The MOST IMPORTANT principle of the entire workflow.**

### Hierarchy

| Priority | Source | Usage |
|----------|--------|-------|
| **1st** | Primary Assets | ALL solution positioning, messaging, value props, use cases, pain points, persona definitions |
| **2nd** | Secondary Assets | ONLY fill specific factual gaps (missing metrics, additional examples, supplementary details) |

### What Secondary Assets CAN Do
- Provide additional supporting metrics/statistics
- Offer supplementary technical implementation details
- Add examples that support Primary-defined use cases
- Fill specific factual blanks (dates, names, numbers)

### What Secondary Assets CANNOT Do
- Define solution positioning or messaging
- Introduce new value propositions
- Add use cases not in Primary assets
- Override or modify Primary messaging
- Serve as the foundation for any template section

### Template Section Rules

| Section | MUST Use Primary For | Secondary Can ONLY Provide |
|---------|---------------------|---------------------------|
| `solution.positioning.description` | ENTIRE description | Additional statistics only |
| `solution.positioning.valueProposition` | ALL value propositions | Supporting evidence |
| `personas` | ALL persona definitions | Additional detail |
| `useCases` | ALL use case definitions | Supplementary examples |
| `painPoints` | ALL pain point definitions | Additional context |
| `journeys` | ALL journey stages | Additional detail |
| `demos` | All demo entries | NONE — Primary only |
| `accelerators` | All accelerator entries | NONE — Primary only |
| `stories` | All approved stories | NONE — Primary only |
| `additionalAssets` | Primary assets first | Secondary to fill gaps |

### Population Workflow

```
Step 1: Process ALL Primary Assets (MANDATORY FOUNDATION)
  - Extract solution description VERBATIM
  - Extract ALL value propositions
  - Extract ALL use cases
  - Extract ALL pain points
  - Extract ALL persona definitions
  - Get aligned customer stories
  - Pull demo URLs
  - Populate reference architecture

Step 2: Identify SPECIFIC Factual Gaps (NOT Messaging Gaps)
  - Missing specific ROI metric?
  - Incomplete technical spec?
  - Need additional example for Primary use case?

Step 3: Fill SPECIFIC Gaps with Secondary Assets
  - Use Secondary for missing ROI number
  - Use Secondary for technical detail
  - Use Secondary for example of Primary-defined use case
  NOT ALLOWED: New use cases or value props from Secondary
```

## 4. Compliance Validation Report

Output this in-chat before generating the ISF JSON:

```
PRIMARY MESSAGING SOURCE: {asset name} — {url}
  Foundation for: positioning, value props, use cases, pain points, personas

APPROVED ASSETS:
  PRIMARY ({count}): {list with names → section mapping}
  SECONDARY ({count}): {list with names → specific gap filled}
  CUSTOMER STORIES ({count}): {list with names}

SECONDARY VALIDATION:
  - No new positioning introduced
  - No new value propositions
  - No new use cases added
  - Only supplements Primary messaging

EXCLUDED ({count}): {asset names}

ARCHITECTURE: {Found / Auto-Generated via pptx skill}

STATUS: PASSED / FAILED — {issue if failed}
```

## 5. Auto-Generated Architecture Guardrail

When the skill generates an HTML architecture diagram (or optional PPTX deck):

| Rule | Detail |
|------|--------|
| CONTENT SOURCE | ALL content MUST come from the ISF JSON — no new messaging, no new value props |
| NO FABRICATION | Architecture diagrams use only Snowflake products listed in `platformCapabilities` and `snowflakeProducts` from the ISF JSON |
| NO NEW INTEGRATIONS | `typicalIntegrations` on the architecture diagram must match the ISF JSON exactly |
| LOCAL FILE REFERENCE | The ISF JSON accelerator URL uses `LOCAL_FILE:` prefix — user must upload and replace with shareable URL |
| USER NOTIFICATION | The user MUST be informed that an architecture was auto-generated, with clear next steps |
| PRIMARY-FIRST | The architecture is a VISUALIZATION of Primary-sourced content, not a new content source |

## 6. HTML Architecture Branding Guardrail

When generating the HTML architecture diagram:

| Rule | Detail |
|------|--------|
| COLOUR SOURCE | ALL hex values MUST come from `references/html-architecture.md` Section 1.1 — never invent colours |
| FONT | Font MUST be Arial with web fallbacks — never use a non-brand font as primary |
| CONTRAST | Fill→text combinations MUST follow the contrast matrix in Section 1.2 — TEAL/ORANGE use dark text, never white |
| SELF-CONTAINED | The HTML file MUST be self-contained: inline `<style>`, no external CSS files |
| NO FABRICATED URLS | ALL links in the HTML MUST come from the ISF JSON (`demos[*].url`, `additionalAssets[*].url`) |
| NO FABRICATED METRICS | ALL numbers/metrics in the HTML MUST come from the ISF JSON — never invent statistics |
| NO FABRICATED CONTACTS | ALL SME names/emails MUST come from `_meta.sme_contacts` in the ISF JSON |
| SECTIONS | ALL 7 required sections from `html-architecture.md` Section 4 MUST be present |
