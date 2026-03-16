# ISF Solution Onboarding Skill

A [Cortex Code](https://docs.snowflake.com/en/user-guide/cortex-code/cortex-code) skill that automates onboarding solutions into Snowflake's **Industry Solutions Framework (ISF)**. It discovers internal assets via Glean MCP, curates them interactively, generates a populated ISF Solution Template (v3.1.0), and auto-generates a Snowflake-branded HTML architecture diagram when no existing reference architecture is found.

---

## Features

- **Automated Asset Discovery** &mdash; searches internal knowledge bases using Glean MCP tools (`search`, `chat`, `code_search`, `employee_search`, `read_document`)
- **Public Customer Story Gathering** &mdash; crawls Snowflake's customer page and performs web searches for relevant proof points
- **Interactive Curation** &mdash; presents discovered assets in-chat for Primary/Secondary classification via `ask_user_question`
- **Primary-First Messaging** &mdash; primary assets define all positioning; secondary assets fill factual gaps only
- **ISF Template Generation** &mdash; outputs a complete `ISF_Solution_{Name}.json` conforming to ISF v3.1.0 schema (7+ personas, 2+ customer stories, 2+ use cases, 3+ pain points, accelerators, demos, journeys)
- **Auto-Generated Architecture Diagrams** &mdash; produces self-contained HTML with Snowflake branded CSS, 270 base64-embedded official icons, and 7 sections (header, metrics, architecture, pipeline, governance, cost, footer)
- **Optional PPTX Output** &mdash; delegates to the `pptx` skill for a Snowflake-branded PowerPoint deck
- **ISF Portal Guidance** &mdash; provides step-by-step upload instructions for the ISF Portal

## Prerequisites

| Requirement | Details |
|---|---|
| **Cortex Code** | Running instance with skill support |
| **Glean MCP** | `mcp_glean_mcp_search`, `mcp_glean_mcp_chat`, `mcp_glean_mcp_employee_search`, `mcp_glean_mcp_code_search`, `mcp_glean_mcp_read_document` |
| **Browser tools** | `browser_navigate`, `browser_snapshot`, `browser_click` (built-in) |
| **Python 3** | Required for HTML architecture generation (base64 icon embedding) |
| **pptx skill** | Optional &mdash; for PPTX deck output |

## Repository Structure

```
isf-solution-onboarding-skill/
├── SKILL.md                          # Full skill specification (workflow, steps, guardrails)
├── assets/
│   ├── ISF_Solution_Template_v3.json  # ISF v3.1.0 schema template
│   ├── icons/                         # 270 official Snowflake branded PNGs (400px)
│   └── icons_b64_cache.json           # Pre-built base64 data URI cache (~5.3 MB)
└── references/
    ├── asset-mapping.md               # Asset-to-template section mapping rules
    ├── glean-tools.md                 # Glean MCP query templates and execution order
    ├── guardrails.md                  # URL validation, SME contact, Primary-First rules
    ├── html-architecture.md           # Snowflake brand CSS spec (colors, typography, layout)
    └── icon-catalog.md               # Icon key mappings for products, components, governance
```

## Installation

1. Clone or download this repository into your Cortex Code skills directory:

   ```bash
   git clone https://github.com/sfc-gh-jrag/isf-solution-onboarding-skill.git \
     ~/.snowflake/cortex/skills/isf-solution-onboarding
   ```

2. Verify the icon cache exists:

   ```bash
   ls -lh ~/.snowflake/cortex/skills/isf-solution-onboarding/assets/icons_b64_cache.json
   ```

   If missing, regenerate it:

   ```python
   import base64, os, json

   ICONS_DIR = os.path.expanduser(
       "~/.snowflake/cortex/skills/isf-solution-onboarding/assets/icons"
   )
   cache = {}
   for fname in sorted(os.listdir(ICONS_DIR)):
       if fname.endswith(".png"):
           with open(os.path.join(ICONS_DIR, fname), "rb") as f:
               b64 = base64.b64encode(f.read()).decode("ascii")
               cache[fname.replace(".png", "")] = f"data:image/png;base64,{b64}"

   out = os.path.expanduser(
       "~/.snowflake/cortex/skills/isf-solution-onboarding/assets/icons_b64_cache.json"
   )
   with open(out, "w") as f:
       json.dump(cache, f)
   ```

3. Confirm the skill appears in Cortex Code's skill registry. It triggers on keywords like `ISF`, `solution onboarding`, `ISF template`, `HCLS ISF`.

## Usage

In Cortex Code, say:

> I want to onboard the **Pharma Market Intelligence** solution into ISF

The skill walks through an 8-step workflow:

| Step | Description |
|------|-------------|
| **0** | Confirm working directory for output files |
| **1** | Validate MCP tool accessibility |
| **2** | Gather internal assets via Glean MCP |
| **3** | Gather public customer stories via browser / web search |
| **4** | Interactive asset curation (Primary, Secondary, Customer Stories) |
| **5** | Generate ISF Template JSON (Primary-First messaging) |
| **6** | Auto-generate architecture diagram (HTML with Snowflake branded icons) |
| **7** | ISF Portal upload guidance |

### Outputs

| File | Description |
|------|-------------|
| `ISF_Solution_{Name}.json` | Populated ISF v3.1.0 template |
| `ISF_Architecture_{Name}.html` | Self-contained HTML architecture diagram (open in any browser) |
| `ISF_Architecture_{Name}.pptx` | *(Optional)* Snowflake-branded PPTX deck |

## Architecture Diagram Details

The auto-generated HTML architecture diagram includes:

1. **Header** &mdash; industry badge, solution title, full description
2. **Key Metrics** &mdash; 4-6 quantified outcomes from value propositions and customer stories
3. **Architecture Diagram** &mdash; 5-column horizontal flow (Data Sources &rarr; Ingest & Store &rarr; AI & Compute &rarr; Custom Tools &rarr; Outputs) with a Snowflake Platform boundary
4. **End-to-End Pipeline** &mdash; 3-5 numbered steps extracted from use cases
5. **Governance & Compliance** &mdash; security and compliance features
6. **Cost Comparison** &mdash; POC / Production / Enterprise scale tiers
7. **Footer** &mdash; SME contacts and resource links

All icons are embedded as base64 data URIs from the pre-built cache, making the HTML completely self-contained with no external dependencies.

## Key Design Principles

- **Primary-First Messaging**: Primary assets are the sole source for positioning, value propositions, use cases, and pain points. Secondary assets only fill specific factual gaps.
- **No Fabricated URLs**: Every URL in the template must come from an approved, verified source.
- **Self-Contained Artifacts**: HTML diagrams include inline CSS and base64 icons &mdash; no external files or CDN dependencies.
- **Interactive Curation**: The user approves all asset classifications before template generation begins.
- **Industry-Agnostic**: Works for any Snowflake solution (healthcare, financial services, retail, media, etc.).

## License

Internal Snowflake use. Not for external distribution.
