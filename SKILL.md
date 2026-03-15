---
name: isf-solution-onboarding
description: "Onboard a new solution into the ISF (Industry Solutions Framework). Populates ISF Solution Templates using Glean MCP, built-in browser, and interactive asset curation. Auto-generates Snowflake-branded solution architecture deck when none exists. Use when: onboarding solution to ISF, populate ISF template, create ISF solution, healthcare solution template. Triggers: ISF, solution onboarding, ISF template population, HCLS ISF."
---

# ISF Solution Onboarding

## Overview

An end-to-end workflow to onboard a solution into the ISF. The user provides a solution name and the skill autonomously gathers assets, presents them for interactive curation via `ask_user_question`, then generates a populated ISF Solution Template JSON. If no reference architecture exists, the skill auto-generates a Snowflake-branded HTML architecture diagram using the embedded branding spec (`references/html-architecture.md`). Optionally, a PPTX deck can be generated via the `pptx` skill as a secondary output.

**Project Root:** Set at runtime — the skill will ask the user to confirm the working directory in Step 0.

## Prerequisites

- Glean MCP tools available (`mcp_glean_mcp_search`, `mcp_glean_mcp_chat`, `mcp_glean_mcp_employee_search`, `mcp_glean_mcp_code_search`, `mcp_glean_mcp_read_document`)
- Built-in browser tools available (`browser_navigate`, `browser_snapshot`, `browser_click`)
- ISF Template v3.1.0 at `assets/ISF_Solution_Template_v3.json` (bundled with this skill)
- `pptx` skill available (optional — for generating PPTX architecture decks as secondary output)

## Setup

1. **Load** `assets/ISF_Solution_Template_v3.json` — ISF Solution Template v3.1.0 schema (the starting input)
2. **Load** `references/guardrails.md` — URL validation, SME contact, and Primary-First messaging rules
3. **Load** `references/glean-tools.md` — Glean MCP query templates
4. **Load** `references/asset-mapping.md` — Asset-to-template section mapping
5. **Load** `references/html-architecture.md` — Snowflake brand CSS spec for HTML architecture diagrams
6. **Verify** `assets/icons_b64_cache.json` exists — Pre-built base64 data URI cache for all 270 Snowflake branded icons. If missing, regenerate it (see Step 6b below).

## Triggering

When the user says something like:
> "I want to onboard the {Solution Name} solution into ISF"

Extract the **solution name** from the message and begin the workflow.

## Workflow

### Step 0: Confirm Working Directory

**Goal:** Establish the project root where output files will be saved.

**Actions:**

1. Use `ask_user_question` to ask: "Where should ISF output files be saved?"
   - Provide a sensible default (e.g., the current working directory or a known ISF project path)
   - The user confirms or provides a different path
2. Store the confirmed path as `{PROJECT_ROOT}` for the rest of the workflow
3. Verify the directory exists (create if needed)

All output files (`ISF_Solution_{SolutionName}.json`, `ISF_Architecture_{SolutionName}.html`) will be saved to `{PROJECT_ROOT}`.

### Step 1: Validate MCP Accessibility

**Goal:** Confirm all MCP tools are operational before gathering data. (Proceed only after Step 0 confirms the working directory.)

**Actions:**

1. Run test queries in parallel (use solution-relevant terms, not hardcoded):
   - `mcp_glean_mcp_search` → query `"{solution_name} snowflake"`
   - `mcp_glean_mcp_chat` → query `"What is {solution_name} on Snowflake?"`
   - `mcp_glean_mcp_employee_search` → query `"{solution_name}"`
   - `mcp_glean_mcp_code_search` → query `"{solution_name} demo"`
   - `browser_navigate` → navigate to `https://www.snowflake.com/en/customers/all-customers/`

2. Report a brief status line per tool (pass/fail). If any critical tool fails, stop and report.

**Gate:** Proceed only if all validations pass.

### Step 2: Gather Internal Assets via Glean MCP

**Goal:** Comprehensive asset discovery using ALL Glean tools.

See `references/glean-tools.md` for query templates and execution order. Replace `{solution_name}` with the actual solution name in all queries.

**Execution Phases:**
1. **Discovery (Parallel):** Run `chat` overview + `search` for docs, technical assets, customer stories
2. **Deep Dive:** Run `code_search` + `employee_search` + gap-filling searches
3. **Content Extraction:** Collect URLs → `read_document` on top 5-10 most relevant assets

**Output:** Internal numbered asset list. Track each asset with: `[index] title | url | category | relevance_score(1-10) | rationale`

### Step 3: Gather Public Customer Stories via Built-in Browser

**Goal:** Find relevant public customer stories from Snowflake website.

**Actions:**
1. `browser_navigate` → `https://www.snowflake.com/en/customers/all-customers/`
2. `browser_snapshot` → capture page structure
3. Search/filter for terms related to the solution's industry and domain using `browser_click` on filters
4. Extract customer names, headlines, story URLs from the snapshot
5. Cross-reference with target solution relevance

**Fallback:** If browser navigation fails or page structure is complex, use `web_fetch` on `https://www.snowflake.com/en/customers/all-customers/` to extract customer story links.

**Output:** Append customer stories to the numbered asset list from Step 2.

### Step 4: Interactive Asset Curation

**Goal:** User classifies and approves assets entirely within the chat — no external spreadsheet.

**4a. Present asset summary:**

Display ALL gathered assets as a numbered table:
```
# | Category         | Title                              | Relevance | Source
1 | Internal Doc     | {title}                            | 9/10      | Glean
2 | Code Repo        | {title}                            | 8/10      | Glean
3 | Customer Story   | {title}                            | 7/10      | Browser
...
```

**4b. Select Primary Asset(s)** — Use `ask_user_question`:

Ask: "Which asset(s) should be the PRIMARY source for solution messaging? (Primary assets define ALL positioning, value props, use cases, and pain points)"

Present the top-scored assets as options (max 4). Use `multiSelect: true` since user may pick 1-2 primaries.

**4c. Select Secondary Assets** — Use `ask_user_question`:

From the remaining assets (excluding primaries), ask: "Which additional assets should be included as SECONDARY sources? (Secondary fills factual gaps only — no new messaging)"

Present remaining assets as options with `multiSelect: true`.

**4d. Confirm excluded assets:**

Any asset NOT selected as Primary or Secondary is excluded. Show the excluded list and ask for confirmation:

"These assets will be EXCLUDED from the template. Confirm?"

Options: "Confirmed — proceed to generation", "Let me re-select"

If user wants to re-select, loop back to 4b.

**4e. Customer Stories selection** — Use `ask_user_question`:

If customer stories were found, present them separately: "Which customer stories should be included?"

Use `multiSelect: true`. All selected stories go into the template.

**Gate:** Do NOT proceed until user confirms the final asset selection.

### Step 5: Generate ISF Template

**Only after user confirms Step 4d**

See `references/guardrails.md` for Primary-First messaging rules.
See `references/asset-mapping.md` for section mapping.

**5a. Deep-read Primary assets:**
- Use `mcp_glean_mcp_read_document` on ALL Primary asset URLs
- Extract ALL positioning, value props, use cases, pain points, personas, demos, accelerators

**5b. Primary-First population:**
1. Use Primary asset content as the SOLE messaging foundation
2. Populate ALL template sections from Primary content first
3. Identify specific factual gaps (missing metrics, technical specs)
4. Use Secondary assets ONLY to fill those specific gaps
5. NEVER introduce new messaging, use cases, or value props from Secondary

**5c. Compliance Validation** — Output validation report:
```
PRIMARY MESSAGING SOURCE: {asset name} — {url}
APPROVED PRIMARY: {count} assets → positioning, value props, use cases, pain points
APPROVED SECONDARY: {count} assets → {specific gaps filled}
CUSTOMER STORIES: {count} stories included
EXCLUDED: {count} assets — verified NOT in template
SECONDARY CHECK: No new positioning / No new value props / No new use cases
STATUS: PASSED / FAILED — {issue if failed}
```

If validation fails, report the issue and ask user how to proceed.

**5d. Generate ISF JSON** at `ISF_Solution_{SolutionName}.json` in project root.

Validation before writing:
- All URLs from approved sources (no fabricated URLs)
- `targetPersonas` has minimum 7 entries
- `stories` has minimum 2 entries (if fewer found, flag as incomplete)
- At least one accelerator of type `ACC-FRAMEWORK` (framework or code asset)
- Bullet/list fields use semicolon (;) delimiters per v3.1.0 formatting rules
- All `[REPLACE]` and `[EXAMPLE]` placeholders are replaced with real content
- If any SME has incomplete data (missing email or role), flag with `[INCOMPLETE_SME]`
- Reference Architecture has verified link OR will be auto-generated in Step 6
- Template follows `assets/ISF_Solution_Template_v3.json` schema (v3.1.0)

**5e. Post-generation summary:**

Tell the user:
- Output file path
- Section completeness (which sections are fully populated vs. flagged)
- Architecture status: existing asset found OR auto-generation pending (Step 6)
- Any `NO_URL_AVAILABLE` flags that need manual follow-up

### Step 6: Auto-Generate Solution Architecture (Conditional)

**Goal:** If no reference architecture was found among discovered/curated assets, auto-generate a Snowflake-branded HTML architecture diagram. Optionally generate a PPTX deck as well.

**6a. Architecture Detection:**

Check the curated assets (Primary + Secondary) for any of:
- Google Slides/PowerPoint presentation with architecture content
- Confluence/internal doc labeled as "reference architecture" or "architecture diagram"
- An accelerator of type `ACC-GUIDE` with `asset_type: "Architecture Pattern"` that has a verified URL (not `[ARCHITECTURE_LINK_NEEDED]` or `NO_URL_AVAILABLE`)

If a reference architecture **already exists** → skip Step 6, proceed to summary.

If **no reference architecture found** → proceed to 6b.

**6b. Generate HTML Architecture Diagram (DEFAULT):**

Use the branding spec in `references/html-architecture.md` to generate a self-contained HTML file.

Content source: The ISF JSON generated in Step 5d.

The HTML must include all 7 sections defined in `html-architecture.md` Section 4:
1. Header (industry badge + title + subtitle)
2. Key Metrics bar (4-6 metrics from `valueProposition` and `stories[*].outcomes`)
3. Architecture Diagram (5-column horizontal flow with Snowflake Platform boundary)
4. End-to-End Pipeline (3-5 numbered steps from `useCases`)
5. Governance & Compliance strip (from `platformFeatures`)
6. Cost Comparison (3 cards from `stories[*].outcomes` and `useCases[*].quantifiedOutcomes`)
7. Footer (SME contacts + resource links)

**Icon Integration (REQUIRED) — MUST USE PYTHON SCRIPT WITH CACHE:**

Architecture diagrams MUST use official Snowflake branded icons instead of emoji placeholders.
Icons are 400px PNGs stored in `assets/icons/`. A **pre-built base64 cache** of all 270 icons
is stored at `assets/icons_b64_cache.json` (~5.3 MB). See `references/icon-catalog.md` for
the complete mapping of Snowflake products, component types, and governance concepts to icon keys.

> **CRITICAL IMPLEMENTATION RULE**: You CANNOT generate base64-encoded icon data by writing
> HTML directly. You MUST write and execute a Python script using the Bash tool that:
> 1. Loads the icon cache from `assets/icons_b64_cache.json` (NOT individual PNGs)
> 2. Reads the ISF JSON to identify required components
> 3. Maps components to icon keys using `references/icon-catalog.md`
> 4. Looks up each icon's data URI from the cache dict
> 5. Builds the complete HTML string with icons injected as f-string variables
> 6. Writes the final HTML file to disk
>
> **DO NOT** attempt to generate the HTML as a text block in your response — the icons
> will be missing or replaced with emoji. The Python script approach is the ONLY reliable
> method because it embeds actual base64 image data from the cache.

**Cache Lifecycle:**
- The cache is generated ONCE and persists across all skill runs
- Keys are icon filenames without `.png` (e.g., `"snowflake_cortex"`, `"dynamic_tables"`)
- Values are full `data:image/png;base64,...` data URI strings
- If `assets/icons_b64_cache.json` does not exist, regenerate it first:

```python
import base64, os, json
ICONS_DIR = os.path.expanduser("~/.snowflake/cortex/skills/isf-solution-onboarding/assets/icons")
cache = {}
for fname in sorted(os.listdir(ICONS_DIR)):
    if fname.endswith(".png"):
        with open(os.path.join(ICONS_DIR, fname), "rb") as f:
            cache[fname.replace(".png", "")] = f"data:image/png;base64,{base64.b64encode(f.read()).decode('ascii')}"
with open(os.path.expanduser("~/.snowflake/cortex/skills/isf-solution-onboarding/assets/icons_b64_cache.json"), "w") as f:
    json.dump(cache, f)
```

**Python Implementation Pattern (MANDATORY):**

```python
import json, os, sys

CACHE_PATH = os.path.expanduser(
    "~/.snowflake/cortex/skills/isf-solution-onboarding/assets/icons_b64_cache.json"
)

# 1. Load the pre-built icon cache (fast — no per-file I/O)
with open(CACHE_PATH) as f:
    ICONS = json.load(f)

def icon(key):
    """Look up a base64 data URI by icon key (filename without .png)."""
    return ICONS.get(key, "")

# 2. Read the ISF JSON
with open("{PROJECT_ROOT}/ISF_Solution_{SolutionName}.json") as f:
    isf = json.load(f)

# 3. Map components to icons (use icon-catalog.md key mappings)
needed = {
    "cortex": icon("snowflake_cortex"),
    "table": icon("table_main"),
    "warehouse": icon("virtual_warehouse"),
    "spcs": icon("snowpark_containers"),
    # ... map all components from the ISF JSON
}

# 4. Build complete HTML with f-string injection
html = f"""<!DOCTYPE html>
<html lang="en">
<head>...</head>
<body>
  ...
  <img src="{needed['cortex']}" alt="Cortex" class="comp-icon"/>
  ...
</body>
</html>"""

# 5. Write to disk
with open("{PROJECT_ROOT}/ISF_Architecture_{SolutionName}.html", "w") as f:
    f.write(html)
```

**Icon embedding steps within the Python script:**
1. Load `assets/icons_b64_cache.json` — one JSON read replaces 270 individual file reads
2. Analyze the ISF JSON to identify which components appear in the architecture
3. Map each component to an icon key using the catalog's selection algorithm (`icon-catalog.md` Section 7)
4. Look up each icon's data URI from the cache dict
5. Use the `.comp-icon` (32px), `.gov-icon` (24px), and `.pipeline-icon` (28px) CSS classes
   defined in `html-architecture.md` Section 7.2
6. Embed icons in component cards per the pattern in `html-architecture.md` Section 7.3

Only embed the icons actually used (~10-20 per diagram), not the full set of 270.

**Critical rules:**
- ALL CSS custom properties MUST use the exact hex values from `html-architecture.md` Section 1.1
- Font MUST be Arial (with web fallbacks per Section 2.1)
- Fill→Text contrast MUST follow the matrix in Section 1.2
- ALL content MUST come from the ISF JSON (Primary-First principle)
- The HTML file MUST be self-contained (inline `<style>`, no external CSS)
- Icons MUST be embedded as base64 data URIs from the cache (not external file references)
- The HTML MUST be generated by a Python script executed via Bash, NOT written as inline text

Save as: `ISF_Architecture_{SolutionName}.html` in the project root.

**6c. Generate PPTX Deck (OPTIONAL — only if user requests or `pptx` skill is available):**

If the user explicitly requests a PPTX deck, or if the `pptx` skill is available and the user wants both formats:

Invoke: `skill("pptx")`

Use the ISF JSON generated in Step 5d as the content source. The deck should follow this structure (8-12 slides):

| # | Slide | Content Source (from ISF JSON) |
|---|-------|-------------------------------|
| 1 | Cover | `solution.positioning.name`, date, SME names from `_meta.sme_contacts` |
| 2 | Industry Challenge | `solution.positioning.industryPov`, `solution.positioning.businessChallenges` |
| 3 | Solution Overview | `solution.positioning.description`, `solution.positioning.valueProposition` |
| 4 | **Reference Architecture** | Hub-spoke or layered diagram using `solution.positioning.platformCapabilities`, `solution.positioning.snowflakeProducts`, `solution.positioning.typicalIntegrations` |
| 5 | Use Cases | `useCases[*].name`, `useCases[*].description` (chevron or numbered steps pattern) |
| 6 | Platform Features | `platformFeatures[*].feature_name`, `platformFeatures[*].usage_notes` (icon grid or hub-spoke) |
| 7 | Competitive Differentiators | `solution.positioning.differentiators`, `solution.positioning.snowflakeAdvantage` |
| 8 | Customer Proof Points | `stories[*].title`, `stories[*].outcomes` (stat callout pattern) |
| 9 | Target Personas | `personas[*].persona_name`, `personas[*].solution_context.core_problem` (icon column cards) |
| 10 | Demo & Accelerators | `demos[*].displayName`, `accelerators[*].name` with URLs |
| 11 | Engagement Journey | `journeys[0].stages` (milestone timeline pattern) |
| 12 | Call to Action / Thank You | SME contact info, next steps |

Save as: `ISF_Architecture_{SolutionName}.pptx` in the project root.

**6d. Update the ISF JSON:**

After generating architecture artifacts, update the ISF JSON file:
1. Add/update the accelerator entry for reference architecture:
   ```json
   {
     "accelerator_type": "ACC-GUIDE",
     "asset_type": "Architecture Pattern",
     "name": "{Solution Name} — Solution Architecture Diagram",
     "description": "Auto-generated Snowflake-branded HTML architecture diagram with reference architecture, pipeline flow, governance, and cost analysis. Generated by ISF onboarding skill.",
     "url": "LOCAL_FILE: ISF_Architecture_{SolutionName}.html"
   }
   ```
2. Add to `_meta` a new field:
   ```json
   "auto_generated_architecture": {
     "html_file": "ISF_Architecture_{SolutionName}.html",
     "pptx_file": "ISF_Architecture_{SolutionName}.pptx (if generated)",
     "generated": "2026-MM-DDTHH:MM:SS.000Z",
     "branding_source": "references/html-architecture.md (derived from CoCo_pptx_Skill/core-branding.md)",
     "icon_source": "references/icon-catalog.md → assets/icons_b64_cache.json (pre-built base64 cache of 270 Snowflake branded PNGs)",
     "note": "Auto-generated by ISF onboarding skill. HTML is self-contained with base64-embedded Snowflake branded icons. Open in any browser."
   }
   ```

**6e. Notify the user:**

Display a clear notification:
```
ARCHITECTURE DIAGRAM GENERATED
  No existing reference architecture was found among curated assets.
  The skill has auto-generated a Snowflake-branded architecture diagram.

  HTML: ISF_Architecture_{SolutionName}.html (open in any browser)
  PPTX: ISF_Architecture_{SolutionName}.pptx (if generated)
  Location: {project_root}/

  Branding: Official Snowflake palette from core-branding.md (theme1.xml)
  Sections: Header → Metrics → Architecture → Pipeline → Governance → Cost → Footer

  NEXT STEPS:
  1. Open the HTML file in a browser to review
  2. If PPTX was generated, review and upload to Google Slides for a shareable URL
  3. Update the ISF JSON accelerator URL with any shareable links
```

### Step 7: ISF Portal Upload Guidance (Optional)

**Goal:** Guide the user to upload the completed solution to the ISF Portal.

After all artifacts are generated, display:
```
ISF PORTAL UPLOAD
  Portal URL: https://kcxcbaixd-sfcogsops-snowhouse-aws-us-west-2.snowflakecomputing.app/workbench?type=solutions
  
  Upload steps:
  1. Navigate to the ISF Portal URL above
  2. Click "Add Solution" or find your existing solution entry
  3. Upload/paste the ISF JSON content
  4. Attach the architecture HTML/PPTX as reference architecture
  5. Verify all URLs resolve correctly in the portal
```

## Stopping Points

- Step 1: If any MCP tool fails validation
- Step 4d: Wait for user to confirm final asset selection
- Step 5c: If compliance validation fails

## Output

- `ISF_Solution_{SolutionName}.json` at project root
- `ISF_Architecture_{SolutionName}.html` at project root (default — if no existing architecture found)
- `ISF_Architecture_{SolutionName}.pptx` at project root (optional — only if user requests PPTX output)
- Compliance Validation Report (displayed in chat)

## Notes

- Replace "Document AI" with "AI Extract", "AI SQL" with "AI Functions" per latest naming
- Prefer named customers; use anonymized descriptions if not approved
- Primary assets = official, validated positioning; Secondary = supplementary only
- The skill is industry-agnostic — works for any solution (healthcare, finserv, retail, etc.)
- HTML architecture uses the branding spec in `references/html-architecture.md` — derived from the official Snowflake PPTX template (theme1.xml)
- PPTX generation requires the `pptx` skill — ensure it is available in the skills registry
- All auto-generated architecture content comes FROM the ISF JSON — it does not introduce new messaging
- The skill is fully self-contained: all branding, guardrails, query templates, and schema references are embedded in the `references/` and `assets/` directories
- Icon base64 cache (`assets/icons_b64_cache.json`) is pre-built once and reused across runs — eliminates per-run PNG-to-base64 conversion of 270 files
