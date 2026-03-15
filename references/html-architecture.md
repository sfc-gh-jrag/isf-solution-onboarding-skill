# HTML Architecture Diagram — Branding & Layout Specification

> **Source of truth**: All colours, typography, and contrast rules are extracted from the official
> Snowflake PPTX template (`core-branding.md` in the `pptx` skill, sourced from `theme1.xml`
> "Snowflake 2018" colour scheme — January 2026 template).

## 1. Colour Palette (MANDATORY — use ONLY these colours)

### 1.1 CSS Custom Properties

```css
:root {
  /* ── Theme Colours (from theme1.xml "Snowflake 2018") ── */
  --sf-dk1:        #262626;  /* dk1  — primary dark text */
  --sf-white:      #FFFFFF;  /* lt1  — white */
  --sf-dk2:        #11567F;  /* dk2  — Snowflake dark navy blue */
  --sf-blue:       #29B5E8;  /* accent1 — Snowflake Blue (primary brand) */
  --sf-teal:       #71D3DC;  /* accent3 */
  --sf-orange:     #FF9F36;  /* accent4 */
  --sf-violet:     #7D44CF;  /* accent5 */
  --sf-pink:       #D45B90;  /* accent6 */

  /* ── Extended Utility Colours (from sample slides) ── */
  --sf-body-grey:  #5B5B5B;  /* subtitle / body text */
  --sf-tbl-grey:   #717171;  /* table data cell text */
  --sf-muted:      #BFBFBF;  /* disabled / secondary grey */
  --sf-light-bg:   #F5F5F5;  /* alternating row fill / light card backgrounds */
  --sf-border:     #C8C8C8;  /* card/table borders */
  --sf-grid-line:  #DDDDDD;  /* light grid/cell borders */
  --sf-conn-line:  #CCCCCC;  /* connector lines between components */
  --sf-green:      #1A8A4A;  /* output / success accent (Outputs column) */
  --sf-error-red:  #A20000;  /* error callouts (use sparingly) */

  /* ── Shadows (derived from brand) ── */
  --card-shadow:       0 2px 12px rgba(38, 38, 38, 0.06);
  --card-shadow-hover: 0 4px 24px rgba(17, 86, 127, 0.12);
}
```

### 1.2 Fill → Text Colour Contrast (MANDATORY)

| Fill / Background | Text Colour | CSS Variable | Reason |
|-------------------|-------------|--------------|--------|
| `--sf-dk2` #11567F | White #FFFFFF | `--sf-white` | Dark fill — 7.9:1 contrast |
| `--sf-blue` #29B5E8 | White #FFFFFF | `--sf-white` | Brand standard |
| `--sf-teal` #71D3DC | **Dark #262626** | `--sf-dk1` | Light fill — white is only 1.7:1 |
| `--sf-orange` #FF9F36 | **Dark #262626** | `--sf-dk1` | Light fill — white is only 2.0:1 |
| `--sf-violet` #7D44CF | White #FFFFFF | `--sf-white` | Dark fill — 6.0:1 contrast |
| `--sf-pink` #D45B90 | White #FFFFFF | `--sf-white` | Medium fill — bold only |
| `--sf-light-bg` #F5F5F5 | Dark #262626 | `--sf-dk1` | Very light — dark text required |
| White #FFFFFF | Dark #262626 | `--sf-dk1` | Light — dark text required |
| `#E8FBF0` green tint | Dark #1A8A4A | `--sf-green` | Green tint bg — green text for output columns |

**CRITICAL**: TEAL and ORANGE are light accent colours. **Never use white text** on these — always use `--sf-dk1`.

### 1.3 Colour Usage Matrix

| Context | Colour | Notes |
|---------|--------|-------|
| Page background | White or very light gradient toward `--sf-light-bg` | Never use a dark full-page background |
| Primary headings (h1) | `--sf-dk1` #262626 or `--sf-dk2` #11567F | Dark text on light backgrounds |
| Highlighted keyword in h1 | `--sf-blue` #29B5E8 | Use `<span>` for emphasis — SF Blue as text ONLY at ≥ 28px font size |
| Body text | `--sf-dk1` #262626 | Default for all paragraphs |
| Muted/secondary text | `--sf-body-grey` #5B5B5B | Subtitles, descriptions, labels |
| Disabled/tertiary text | `--sf-muted` #BFBFBF | Only for truly disabled states or decorative text — NOT for readable labels (fails WCAG AA on white) |
| Table data text | `--sf-tbl-grey` #717171 | On white or light-bg fill |
| Card borders | `--sf-border` #C8C8C8 | 1px solid |
| Section headings (h2) | `--sf-dk2` #11567F | Bold, used as section dividers |
| Badge / pill backgrounds | `--sf-dk2` | White bold text inside |
| Architecture column headers | Use category-specific accent colours (see Section 3) | White or dark text per contrast table |
| Metric values (large numbers) | `--sf-dk2`, `--sf-blue`, `--sf-teal` | Pick per-metric for variety |
| Governance / compliance icons | `--sf-teal` background | Dark text |
| Cost cards accent strip | `--sf-teal`, `--sf-blue`, `--sf-teal` | Top 4px accent bar |

## 2. Typography (MANDATORY)

### 2.1 Font Stack

```css
body {
  font-family: 'Arial', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
}
```

> **NOTE**: The official Snowflake brand font is **Arial**. The PPTX template uses Arial
> exclusively. For web rendering, Arial is universally available on all major operating systems.
> Do NOT import external fonts (including Google Fonts). Arial with system fallbacks is sufficient.

### 2.2 Font Size Scale

| Element | Size | Weight | Case | Colour |
|---------|------|--------|------|--------|
| Header badge (industry label) | 11px | 600 (semibold) | UPPERCASE, letter-spacing: 1.2px | White on `--sf-dk2` pill |
| Page title (h1) | 28–32px | 800 (extra-bold) | Title Case (highlighted word in `--sf-blue`) | `--sf-dk2` or `--sf-dk1` |
| Page subtitle / description | 14–15px | 400 (regular) | Sentence case | `--sf-body-grey` |
| Section heading (h2) | 18px | 700 (bold) | Title Case | `--sf-dk2` |
| Column/layer header | 11px | 700 (bold) | UPPERCASE, letter-spacing: 0.8px | Category-specific |
| Component card name | 12px | 600 (semibold) | Title Case | `--sf-dk1` |
| Component card detail | 10px | 400 (regular) | Sentence case | `--sf-body-grey` |
| Tag / badge inside card | 9px | 600 (semibold) | UPPERCASE, letter-spacing: 0.4px | Category-specific |
| Metric large number | 24–28px | 800 (extra-bold) | — | `--sf-dk2`, `--sf-blue`, or `--sf-teal` |
| Metric label | 11px | 500 (medium) | UPPERCASE, letter-spacing: 0.8px | `--sf-body-grey` |
| Pipeline step number (circle) | 18px | 800 (extra-bold) | — | Per contrast matrix: White on `--sf-dk2`/`--sf-blue`/`--sf-violet`; `--sf-dk1` on `--sf-teal`/`--sf-orange` |
| Pipeline step title | 13px | 700 (bold) | Title Case | `--sf-dk1` |
| Pipeline step description | 11px | 400 (regular) | Sentence case | `--sf-body-grey` |
| Pipeline file reference | 10px (monospace) | 500 | lowercase | `--sf-violet` |
| Footer text | 11px | 400 (regular) | Sentence case | `--sf-body-grey` |
| Footer links | 11px | 500 (medium) | — | `--sf-blue`, no underline (underline on hover) |
| Cost card scenario label | 11px | 600 (semibold) | UPPERCASE, letter-spacing: 0.8px | `--sf-body-grey` |
| Cost card large total | 22px | 800 (extra-bold) | — | Category accent colour |
| Governance item title | 11px | 600 (semibold) | Title Case | `--sf-dk1` |
| Governance item description | 9px | 400 (regular) | Sentence case | `--sf-body-grey` |

## 3. Architecture Diagram Layout

### 3.1 Overall Structure

The architecture diagram uses a **5-column horizontal flow** pattern:

```
┌────────────┐  ╔══════════════════════════════════════════╗  ┌────────────┐
│  EXTERNAL  │  ║        SNOWFLAKE PLATFORM               ║  │  OUTPUTS   │
│  DATA      │  ║  ┌──────────┬──────────┬──────────┐     ║  │  &         │
│  SOURCES   │  ║  │ INGEST & │ GPU /    │ ML       │     ║  │  CONSUMERS │
│            │→ ║  │ STORE    │ COMPUTE  │ PLATFORM │     ║→ │            │
└────────────┘  ║  └──────────┴──────────┴──────────┘     ║  └────────────┘
                ╚══════════════════════════════════════════╝
```

### 3.2 CSS Grid Implementation

```css
.flow-layers {
  display: grid;
  grid-template-columns: 180px 1fr 1fr 1fr 180px;
  gap: 16px;
  align-items: stretch;
}

.snowflake-boundary {
  grid-column: 2 / 5;
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;
  gap: 16px;
  background: linear-gradient(135deg, rgba(41,181,232,0.03) 0%, rgba(113,211,220,0.04) 100%);
  border: 2px dashed rgba(41,181,232,0.25);
  border-radius: 16px;
  padding: 16px;
  position: relative;
}

.snowflake-boundary::before {
  content: '❄  SNOWFLAKE PLATFORM';
  position: absolute;
  top: -11px;
  left: 24px;
  background: var(--sf-white);
  padding: 2px 12px;
  font-size: 10px;
  font-weight: 700;
  color: var(--sf-blue);
  letter-spacing: 1px;
  border-radius: 6px;
}
```

### 3.3 Column Category Colours

| Column | Header Background | Header Text | Card Border on Hover | Tag Colours |
|--------|------------------|-------------|---------------------|-------------|
| Data Sources (col 1) | `#FFF0ED` (orange tint) | `--sf-orange` | `--sf-orange` | Orange-toned |
| Ingest & Store (col 2) | `#F0F0FF` (violet tint) | `--sf-violet` | `--sf-violet` | Violet-toned |
| GPU Compute (col 3) | `#E8F9FB` (teal tint) | `--sf-teal` | `--sf-teal` | Teal-toned |
| ML Platform (col 4) | `#E8F4FE` (blue tint) | `--sf-dk2` | `--sf-blue` | Blue-toned |
| Outputs (col 5) | `#E8FBF0` (green tint) | `--sf-green` | `--sf-green` | Green-toned |

### 3.4 Component Card Pattern

```css
.comp-card {
  background: var(--sf-white);
  border: 1px solid var(--sf-border);
  border-radius: 12px;
  padding: 14px;
  text-align: center;
  transition: all 0.25s;
}
.comp-card:hover {
  border-color: var(--sf-blue);
  box-shadow: 0 2px 16px rgba(41, 181, 232, 0.12);
  transform: translateY(-1px);
}
```

### 3.5 Flow Arrows

Dashed repeating gradient line connecting columns:
```css
.flow-layers::before {
  content: '';
  position: absolute;
  top: 50%;
  left: 180px;
  right: 180px;
  height: 2px;
  background: repeating-linear-gradient(90deg,
    var(--sf-blue) 0, var(--sf-blue) 8px, transparent 8px, transparent 14px);
  opacity: 0.3;
  z-index: 0;
}
```

## 4. Required Sections (Content from ISF JSON)

Every HTML architecture diagram MUST include these sections, in order:

| # | Section | ISF JSON Source | Visual Pattern |
|---|---------|----------------|----------------|
| 1 | **Header** | `solution.positioning.name`, `_meta.industry_id` | Centred: industry badge pill + title (with SF Blue highlight) + subtitle from `description` |
| 2 | **Key Metrics** | Extract from `valueProposition` and `stories[*].outcomes` | Horizontal bar of 4-6 metric cards (value + label) |
| 3 | **Architecture Diagram** | `platformCapabilities`, `snowflakeProducts`, `typicalIntegrations` | 5-column grid with Snowflake Platform boundary (Section 3.2) |
| 4 | **End-to-End Pipeline** | `useCases` (infer pipeline steps from use case descriptions) | 3-5 numbered steps connected by gradient line |
| 5 | **Governance & Compliance** | `platformFeatures` where `feature_name` includes Horizon/governance keywords | 4-6 items in a horizontal strip |
| 6 | **Cost Comparison** | Extract from `stories[*].outcomes` and `useCases[*].quantifiedOutcomes` | 3 cards: POC / Production / Scale |
| 7 | **Footer** | `_meta.sme_contacts`, `demos[*].url`, `additionalAssets[*].url` | SME names + resource links |

## 5. Responsive Design

```css
@media (max-width: 900px) {
  .flow-layers { grid-template-columns: 1fr; }
  .snowflake-boundary { grid-column: 1; grid-template-columns: 1fr; }
  .pipeline-steps { grid-template-columns: repeat(2, 1fr); gap: 24px; }
  .pipeline-steps::before { display: none; }
  .governance-strip { grid-template-columns: repeat(2, 1fr); }
  .cost-grid { grid-template-columns: 1fr; }
  .metrics-bar { gap: 16px; }
}
```

**Breakpoint at 900px** — below this, columns stack vertically. Above 900px, the full 5-column layout is preserved.

## 6. Container Sizing

```css
.container {
  max-width: 1360px;
  margin: 0 auto;
  padding: 40px 24px;
}
```

## 7. Snowflake Branded Icons

Architecture diagrams use **official Snowflake branded icons** extracted from the PPTX template
(slides 65–70). 270 high-resolution (400px) PNG icons are stored in `assets/icons/`.

**Full icon catalog**: See `references/icon-catalog.md` for complete mappings, search keywords,
and the selection algorithm.

### 7.1 Embedding Method — Pre-built Cache (PREFERRED)

A persistent base64 cache of all 270 icons is stored at `assets/icons_b64_cache.json` (~5.3 MB).
This eliminates per-run PNG file I/O. At generation time, the Python script loads the cache
and selects only the ~10-20 icons needed for the specific architecture:

```python
import json, os

CACHE_PATH = os.path.expanduser(
    "~/.snowflake/cortex/skills/isf-solution-onboarding/assets/icons_b64_cache.json"
)
with open(CACHE_PATH) as f:
    ICONS = json.load(f)

def icon(key):
    """Look up a pre-computed base64 data URI by icon key (filename without .png)."""
    return ICONS.get(key, "")
```

The cache keys are icon filenames without `.png` (e.g., `"snowflake_cortex"`, `"dynamic_tables"`).
Values are full `data:image/png;base64,...` data URI strings ready for injection into `<img src>`.

If the cache file does not exist, regenerate it once — see `references/icon-catalog.md` Section 1.4.

Icons are then embedded as data URIs in the HTML:

```html
<img src="data:image/png;base64,{BASE64}" alt="{label}" class="comp-icon" />
```

### 7.2 Icon CSS

Add to the `<style>` block:

```css
.comp-icon {
  width: 32px;
  height: 32px;
  margin-bottom: 6px;
  opacity: 0.85;
  object-fit: contain;
}
.gov-icon {
  width: 24px;
  height: 24px;
  margin-bottom: 4px;
  opacity: 0.8;
}
.pipeline-icon {
  width: 28px;
  height: 28px;
  margin-right: 8px;
  opacity: 0.85;
}
```

### 7.3 Component Card Pattern (updated)

```html
<div class="comp-card">
  <img src="data:image/png;base64,..." alt="Dynamic Tables" class="comp-icon" />
  <div class="comp-name">Dynamic Tables</div>
  <div class="comp-detail">Incremental refresh pipeline</div>
</div>
```

### 7.4 Quick Reference — Common Architecture Icons

| Component | Icon Filename | Column |
|-----------|---------------|--------|
| S3 / Cloud Storage | `aws_s3_bucket.png` | Data Sources |
| Kafka / Streaming | `kafka_connectors.png` | Data Sources |
| Third-party System | `3rd_party.png` | Data Sources |
| Stage / Landing | `storage.png` | Ingest & Store |
| Dynamic Tables | `dynamic_tables.png` | Ingest & Store |
| Iceberg Tables | `iceberg_tables.png` | Ingest & Store |
| Snowpipe | `pipe.png` | Ingest & Store |
| Virtual Warehouse | `virtual_warehouse.png` | GPU / Compute |
| Snowpark Containers | `snowpark_containers.png` | GPU / Compute |
| Snowpark | `snowpark.png` | GPU / Compute |
| Snowflake Cortex | `snowflake_cortex.png` | ML Platform |
| AI / ML | `ai_ml.png` | ML Platform |
| Document AI | `document_ai.png` | ML Platform |
| Streamlit App | `streamlit_in_snowflake.png` | Outputs |
| Analytics / BI | `analytics_statistics.png` | Outputs |
| Data Sharing | `sharing.png` | Outputs |
| Marketplace | `snowflake_marketplace.png` | Outputs |
| Snowflake Horizon | `snowflake_horizon.png` | Governance |
| Masking | `masking.png` | Governance |
| Row Access Policy | `row_access.png` | Governance |
| Tagging | `tag_general.png` | Governance |

> **Full mappings**: `references/icon-catalog.md` — Sections 2–5 provide exhaustive mappings
> for Snowflake products, architecture columns, governance, and industry verticals.

## 8. File Naming & Output

- **Filename**: `ISF_Architecture_{SolutionName}.html`
- **Location**: Project root (same directory as the ISF JSON)
- **Self-contained**: All CSS must be inline (in `<style>` tag). No external CSS files, no external font imports.
- **Font**: Arial with system fallbacks (per Section 2.1). Do NOT import Google Fonts.
- **Encoding**: UTF-8

## 9. Content Rules

- **ALL content MUST come from the ISF JSON** — no fabricated messaging (Primary-First principle)
- **ALL URLs MUST come from the ISF JSON** (`demos[*].url`, `additionalAssets[*].url`) — no fabricated links
- **SME contacts MUST come from `_meta.sme_contacts`** — no fabricated names or emails
- **Metrics MUST be extracted from the ISF JSON** (`valueProposition`, `stories[*].outcomes`) — no invented numbers

## 10. Architecture Pattern Selection

Use the **horizontal 5-column flow** pattern for ALL ISF architecture diagrams. This matches:
- Snowflake's official reference architecture pattern (Data Sources → Ingestion → Platform → ML/AI → Outputs)
- The pattern used in internal Snowflake master decks (Medical Imaging Master, Healthcare Data Products Master)
- The PPTX skill's chevron process flow (Pattern 14.18) and hub-spoke (Pattern 14.20) translated to CSS grid

The 5 columns should be adapted to each solution's specific products and integrations from the ISF JSON:
- **Column 1** (External): From `typicalIntegrations` — source systems outside Snowflake
- **Columns 2-4** (Snowflake Platform): From `platformCapabilities` and `snowflakeProducts`
- **Column 5** (Outputs): Inferred from `useCases[*].intendedOutcomes` — downstream consumers
