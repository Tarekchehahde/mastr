# mastr

MaStR (**Marktstammdatenregister**)–related analysis and tooling. This repository is split by topic so different projects do not share one flat tree.

## `thesis_energy_mastr_shiny/` — thesis / research track (isolated)

Self-contained R/Shiny apps for **battery storage**, **storage technology mix**, and **lithium / raw-materials context** (Germany). This folder is the **only** place the thesis launcher and apps live; it is not mixed with other work you may add at this repo root later.

- **Run:** open `thesis_energy_mastr_shiny/` as the R working directory, then `shiny::runApp("run_app_thesis_energy.R")`.
- **Details:** [thesis_energy_mastr_shiny/README.md](thesis_energy_mastr_shiny/README.md) and [thesis_energy_mastr_shiny/AGENT_CONTEXT_THESIS_MASTR_SHINY.md](thesis_energy_mastr_shiny/AGENT_CONTEXT_THESIS_MASTR_SHINY.md) (agent handoff).

### Data releases

The bundled `R/mastr_data.R` defaults to GitHub Releases on **`Tarekchehahde/transtek`** (Parquet/DuckDB assets). Set `MASTR_REPO`, `MASTR_TAG`, or `MASTR_LOCAL_DB` if you host data elsewhere — see the thesis README.

### WORK track and optional local umbrella

- **Production ETL + general MaStR Shiny:** [`Tarekchehahde/mastr-shiny`](https://github.com/Tarekchehahde/mastr-shiny) — same BNetzA MaStR register; thesis code here does **not** duplicate that pipeline when you keep using published release assets.
- **Grouping clones on disk:** optional parent folder (commonly `MaStR/`) with `WORK/` and `THESIS/` README stubs and `METADATA.json` documents both tracks without merging repos. Keep `mastr-shiny` and this repository as **sibling** clones; local paths are not stored in Git.

### Origin

This track was **moved out of** the Transtek monorepo (`transtek` → `mastr-shiny/shiny/`) so thesis work stays in a dedicated MaStR-focused repository.
