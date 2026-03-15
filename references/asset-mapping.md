# Asset-to-Template Section Mapping

## Demos Section
| Allowed | Source | Example |
|---------|--------|---------|
| ✅ DataOps Live Environments | `snowflake.dataops.live/deployments/...` | Live demo infrastructure |
| ✅ Quickstart Guides | `quickstarts.snowflake.com/guide/...` | Step-by-step tutorials |
| ✅ GitHub/GitLab Repositories | `github.com/Snowflake-Labs/...` | Code samples, notebooks |
| ✅ Video Demos | Google Drive, YouTube (verified links) | Recorded walkthroughs |
| ❌ Presentation Decks | — | Use Additional Assets instead |
| ❌ Documentation | — | Use Additional Assets instead |

## Accelerators Section
| Allowed | Source | Example |
|---------|--------|---------|
| ✅ DataOps Live Environments | `snowflake.dataops.live/deployments/...` | Production-ready environments |
| ✅ Quickstart Guides | `quickstarts.snowflake.com/guide/...` | Implementation accelerators |
| ✅ GitHub/GitLab Repositories | `github.com/Snowflake-Labs/...` | Reference implementations |
| ✅ Snowflake Notebooks | Snowflake stages | `.ipynb` files |
| ❌ Presentation Decks | — | Not code/implementation |
| ❌ Blog Posts | — | Use Additional Assets instead |

## Reference Architecture (REQUIRED)
Must include at least ONE verified reference architecture asset.

| Allowed | Source | How to Find |
|---------|--------|-------------|
| ✅ Architecture Slide | Specific slide within approved deck | Link to `slide=id.gXXX` |
| ✅ Architecture Diagram | Confluence, internal docs | Glean: `"{solution}" architecture diagram` |
| ✅ Reference Architecture Doc | Field CTO wiki | Glean: `"{solution}" reference architecture` |
| ✅ Technical Design Doc | Internal docs | Architecture patterns, data flows |
| ✅ Auto-Generated HTML | ISF skill HTML output | Default fallback when none found (see below) |
| ✅ Auto-Generated PPTX | `pptx` skill output | Optional secondary output |

**Slide URL format:** `https://docs.google.com/presentation/d/{DECK_ID}/edit#slide=id.{SLIDE_ID}`

**If none found:** The skill will auto-generate a Snowflake-branded HTML architecture diagram using the embedded branding spec (`references/html-architecture.md`) and the ISF JSON as content source. The generated file is saved as `ISF_Architecture_{SolutionName}.html` in the project root. Optionally, a PPTX deck can also be generated using the `pptx` skill. The user is notified and instructed to review both outputs.

## Customer Stories Section
| Allowed | Source |
|---------|--------|
| ✅ Public Case Studies | `snowflake.com/customers/...` |
| ✅ Internal Case Studies | Glean (presentations, docs) |
| ✅ Customer Videos | `snowflake.com/customers/.../video/...` |
| ❌ Generic marketing content | Must be customer-specific |

## Additional Assets Section
| Allowed | Source |
|---------|--------|
| ✅ Presentation Decks | Google Slides |
| ✅ Documentation | Confluence, internal docs |
| ✅ Blog Posts | snowflake.com/blog |
| ✅ Webinars | Recorded sessions |
| ✅ White Papers | snowflake.com/resources |
| ✅ Partner Resources | Partner documentation |

## Summary

```
Demos               → DataOps Live, Quickstarts, GitHub/GitLab, Videos
Accelerators        → DataOps Live, Quickstarts, GitHub/GitLab, Notebooks
Reference Arch.     → Specific slide links, Confluence, Architecture docs
Customer Stories    → snowflake.com/customers, Internal case studies
Additional Assets   → Presentations, Docs, Blogs, Webinars, White Papers
```

**Key Rules:**
- Demos and Accelerators = **executable/interactive assets** only (NOT static docs)
- Reference Architecture **MUST** have at least one verified link
- Target Personas **MUST** have minimum **7 entries**
