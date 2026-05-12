# mastr — thesis apps moved into the monorepo

**The battery / thesis Shiny track now lives in [`Tarekchehahde/mastr-shiny`](https://github.com/Tarekchehahde/mastr-shiny) under [`THESIS/thesis_energy_mastr_shiny/`](https://github.com/Tarekchehahde/mastr-shiny/tree/main/THESIS/thesis_energy_mastr_shiny)** on branch **`main`**, together with **WORK/** (production dashboards + nightly ETL). Use **one clone** of `mastr-shiny` on every laptop and pick the folder you need.

```r
# Thesis launcher (same repo as production MaStR Shiny):
shiny::runGitHub("mastr-shiny", "Tarekchehahde",
                 subdir = "THESIS/thesis_energy_mastr_shiny", ref = "main")
```

The tree that used to be only in this repository is merged there for agents and `runGitHub`. This **`Tarekchehahde/mastr`** repository is kept for backwards links; new commits should go to **`mastr-shiny`**.

---

*Historical note: thesis work was first split out of the Transtek monorepo into this repo, then folded into the `mastr-shiny` WORK/THESIS monorepo (2026).*
