# Graph Report - workflows  (2026-05-28)

## Corpus Check
- 7 files · ~979 words
- Verdict: corpus is large enough that graph structure adds value.

## Summary
- 45 nodes · 38 edges · 8 communities (7 shown, 1 thin omitted)
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `6ff84745`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- [[_COMMUNITY_Community 0|Community 0]]
- [[_COMMUNITY_Community 1|Community 1]]
- [[_COMMUNITY_Community 2|Community 2]]
- [[_COMMUNITY_Community 3|Community 3]]
- [[_COMMUNITY_Community 4|Community 4]]
- [[_COMMUNITY_Community 5|Community 5]]
- [[_COMMUNITY_Community 6|Community 6]]
- [[_COMMUNITY_Community 7|Community 7]]

## God Nodes (most connected - your core abstractions)
1. `findings_summary` - 5 edges
2. `project` - 5 edges
3. `Project Plan — workflows` - 5 edges
4. `IntegratedLiving — Reusable GitHub Actions Workflows` - 4 edges
5. `Build Evidence — workflows` - 4 edges
6. `project` - 3 edges
7. `Test Report — workflows` - 3 edges
8. `scan` - 2 edges
9. `Available Workflows` - 2 edges
10. ``semgrep-l3-nextjs.yml` — Semgrep SAST L3 Gate (Next.js / TypeScript)` - 2 edges

## Surprising Connections (you probably didn't know these)
- None detected - all connections are within the same source files.

## Communities (8 total, 1 thin omitted)

### Community 0 - "Community 0"
Cohesion: 0.22
Nodes (8): findings_count, gates, last_scan_at, project, devflow_id, name, path, tier

### Community 1 - "Community 1"
Cohesion: 0.22
Nodes (8): findings_summary, critical, high, low, medium, gates, scan, completed_at

### Community 2 - "Community 2"
Cohesion: 0.29
Nodes (6): Adding a New Workflow, Available Workflows, code:yaml (name: Semgrep SAST (L3 Gate)), IntegratedLiving — Reusable GitHub Actions Workflows, `semgrep-l3-nextjs.yml` — Semgrep SAST L3 Gate (Next.js / TypeScript), Versioning

### Community 3 - "Community 3"
Cohesion: 0.33
Nodes (5): Milestones, Project Plan — workflows, Risk Register, Success Criteria, Test Plan

### Community 4 - "Community 4"
Cohesion: 0.40
Nodes (4): Build Evidence — workflows, Build Summary, Scan Results, What was built

### Community 5 - "Community 5"
Cohesion: 0.50
Nodes (3): Summary, Test Report — workflows, Test Results

### Community 6 - "Community 6"
Cohesion: 0.67
Nodes (3): project, name, tier

## Knowledge Gaps
- **28 isolated node(s):** `tier`, `name`, `tier`, `completed_at`, `gates` (+23 more)
  These have ≤1 connection - possible missing edges or undocumented components.
- **1 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `project` connect `Community 6` to `Community 1`?**
  _High betweenness centrality (0.020) - this node is a cross-community bridge._
- **What connects `tier`, `name`, `tier` to the rest of the system?**
  _28 weakly-connected nodes found - possible documentation gaps or missing edges._