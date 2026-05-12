# Agent context — Thesis track (Batterie, Speicher, Lithium) — MaStR Shiny

**Purpose:** Hand off the **thesis / research** Shiny track. This code lives only in **`Tarekchehahde/mastr`** under **`thesis_energy_mastr_shiny/`** (not in the Transtek website repo).

**Remote vs local:** The **authoritative** thesis source is this **GitHub** repository (`Tarekchehahde/mastr`, default branch `main`). A sibling **`MaStR/`** folder on someone’s laptop (README stubs) is **optional** and **does not** host the thesis codebase; edits and history belong **here on the remote**.

---

## Mirror: WORK track and optional local umbrella

- **WORK (ETL + production Shiny):** [`Tarekchehahde/mastr-shiny`](https://github.com/Tarekchehahde/mastr-shiny) — same **BNetzA MaStR** data family; publishes dated GitHub Releases (Parquet/DuckDB). Thesis apps stay here; they do **not** need a second ETL when consuming those releases (override with `MASTR_REPO` / `MASTR_TAG` / `MASTR_LOCAL_DB` as needed). Agent handoff for that repo: [`mastr-shiny` `docs/AGENT_HANDOFF.md`](https://github.com/Tarekchehahde/mastr-shiny/blob/main/docs/AGENT_HANDOFF.md).
- **Local disk layout (optional):** some workspaces keep a **sibling folder** **`MaStR/`** (capital **S**) with **`WORK/`** and **`THESIS/`** README stubs plus **`METADATA.json`** — **local-only** daily-work index, **not** a GitHub repo and **not** a second copy of this code. Typical siblings: `MaStR/` (umbrella), `mastr-shiny/` (WORK clone), **`mastr-thesis/`** (clone of **this** GitHub repo `Tarekchehahde/mastr`). Avoid naming that clone `mastr` next to `MaStR/` if it confuses you; the **canonical remote** remains **`github.com/Tarekchehahde/mastr`** regardless of the folder name. Paths are machine-specific and are **not** committed into this Git repo.

---

## Copy this prompt into a new chat

```
I'm continuing the MaStR Shiny thesis track (battery storage, technology mix, lithium/raw-materials context).

Repo: Tarekchehahde/mastr
Folder: thesis_energy_mastr_shiny/  (entire R working directory for this track)

Please read:
1. thesis_energy_mastr_shiny/AGENT_CONTEXT_THESIS_MASTR_SHINY.md — this file
2. thesis_energy_mastr_shiny/README.md — runbook + env vars

Constraints:
- This folder is self-contained: run_app_thesis_energy.R, R/, apps/thesis_battery_lithium/, data/.
- MaStR data: R/mastr_data.R — GitHub Releases / DuckDB httpfs; default MASTR_REPO is Tarekchehahde/transtek unless overridden.
- Lithium app (03_*) uses data/thesis_static/lithium_projects_de.csv — not MaStR.

Working directory for R: thesis_energy_mastr_shiny/
```

---

## What this project is

| Layer | Role |
|--------|------|
| **Thesis launcher** | `run_app_thesis_energy.R` — separate menu for thesis apps only. |
| **Data layer** | `R/mastr_data.R` — remote Parquet/DuckDB via GitHub Releases (default repo configurable). |
| **UI helpers** | `R/ui_helpers.R` — shared bslib pieces. |

Production MaStR dashboards (01–15 style) may live in **`Tarekchehahde/mastr-shiny`** or the Transtek monorepo; **do not merge** this thesis launcher into those trees unless the user explicitly asks.

---

## Thesis apps

| Path | Title | Data |
|------|-------|------|
| `apps/thesis_battery_lithium/01_batteries_deutschland` | Batteriespeicher Deutschland | MaStR |
| `apps/thesis_battery_lithium/02_speicher_technologie_mix` | Speicher-Technologien | MaStR |
| `apps/thesis_battery_lithium/03_lithium_rohstoff_kontext` | Lithium & Rohstoffe (Kontext) | CSV + context |

---

## How to run

From **`thesis_energy_mastr_shiny/`**:

```r
install.packages("renv"); renv::restore()   # once per machine
shiny::runApp("run_app_thesis_energy.R")
```

Single app:

```r
shiny::runApp("apps/thesis_battery_lithium/01_batteries_deutschland")
```

From GitHub (no full clone of parent folder structure — `subdir` must point at this app):

```r
shiny::runGitHub(
  "Tarekchehahde/mastr",
  ref    = "main",
  subdir = "thesis_energy_mastr_shiny/apps/thesis_battery_lithium/01_batteries_deutschland"
)
```

---

## Troubleshooting

See **README.md** in this folder (release API, `MASTR_TAG`, `GITHUB_TOKEN`, `MASTR_LOCAL_DB`).

---

## Repo map

```
mastr/
└── thesis_energy_mastr_shiny/
    ├── run_app_thesis_energy.R
    ├── renv.lock
    ├── R/mastr_data.R
    ├── R/ui_helpers.R
    ├── apps/thesis_battery_lithium/
    └── data/thesis_static/lithium_projects_de.csv
```

*Last updated: thesis track relocated from transtek monorepo into Tarekchehahde/mastr; mirror pointers to mastr-shiny; runGitHub ref `main`; clarified GitHub `mastr` vs local `MaStR/` umbrella; stated canonical thesis source is the **remote** repo.*
