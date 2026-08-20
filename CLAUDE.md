# CLAUDE.md — app-profit-analytics

Shiny app that turns willingness-to-pay survey data into a demand curve, scales it to a
service population, applies cost, and finds the profit-maximizing price. Companion to the
book *Is This Worth Doing?* (`../book-is-this-worth-doing`) and the ENT 402 course.
Deployed at rconnect.byu.edu/ProfitAnalytics. Built with ChatGPT; its UX lags the
Claude-built `../app-competition-analytics` and has not yet been brought into line.

## Running it locally

```
Rscript -e 'shiny::runApp(".", port = 7788, launch.browser = FALSE)'
```

Dependencies, read from the `library()` calls rather than guessed —
**bslib · dplyr · DT · ggplot2 · purrr · readr · shiny · shinyjs · shinyWidgets ·
stringr · tidyr**, plus `scales` and `stats` used namespaced.

`shinyjs` and `shinyWidgets` are loaded but easy to miss: the app binds to its port
and then returns HTTP 500 on the first request, with the real cause only in the
console log. A 500 here usually means a missing package, not broken app code.

## Known issues (found July 2026, none fixed yet)

Priority order:

1. **Adoption-rate slider double-counts the funnel.** `server.R:1466` uses
   `scale_factor = (N * a) / n_resp`, where `a` is a user-set adoption/penetration rate.
   But the estimated demand curve already encodes what share buys at each price. Multiplying
   by an exogenous `a` reasserts TAM × market-share — the guessing this whole method exists to
   replace — and double-counts the awareness layer already in the service-population funnel.
   **Fix: `scale_factor = N / n_resp`.** Let the funnel set N and the demand curve set the share.
   This is settled, not a maybe.

2. **Zero-WTP respondents dropped in the how-many path — but the scaling compensates,
   and the real failure mode is the opposite of the one recorded here.** Yes/no keeps them
   (`filter(wtp >= 0)`, `server.R:339`); how-many drops them (`filter(P_max > 0)`,
   `server.R:438`). Dropping is *forced*, not a choice: `P_max = 0` makes the slope
   `(Q_at_Pmax − Q0)/P_max` divide by zero.

   **Checked 20 Aug 2026 against `muscle_cola_wqq.csv` (46 rows, 35 valid, 11 dropped).**
   The population curve is *not* biased upward, because `n_resp <- nrow(rawData())` at
   `server.R:1455` divides by all 46 uploaded rows, not the 35 used to build the curve.
   Thirty-five respondents' demand over forty-six people is the correct per-capita rate
   whenever the dropped rows carry no demand — which is all eleven here, every one having
   `quantity_at_P0 = 0`.

   **The case it does get wrong is `P_max = 0` with `Q0 > 0`:** would take some if free,
   will pay nothing. Their free-price quantity vanishes from the curve while they stay in
   the denominator, biasing the low-price end **downward**. No dataset in `app-data/`
   contains such a respondent, so this has never bitten. Fix by giving them a line that
   returns `Q0` at a price of zero and nothing above it, rather than excluding them.

3. **The three R² values are not comparable, and it changes the ranking.** `server.R:727-733`
   — linear and sigmoid pseudo-R² are on quantity, but the exponential R² is
   `summary(model)$r.squared` on a fit to `log(quantity)`, i.e. R² in log space. They are
   shown side by side as if they rank on one scale.

   **Quantified 20 Aug 2026 on `muscle_cola_wqq.csv`:** exponential reports **0.913**; on the
   quantity scale it is **0.607**. Linear is 0.970 and sigmoid 0.993, both already on
   quantity. So the displayed ranking is sigmoid, *exponential*, linear — and the true
   ranking is sigmoid, linear, exponential by a wide margin. The exponential is not slightly
   flattered, it is promoted past a model that beats it by 0.36.

   **The fix already exists in the sibling codebase.** `app-competition-analytics`
   (`utils/helpers_fit.R`) computes `pseudo_r2(df_pos$Q, yhat)` with `yhat` back-transformed
   through `exp()`. Port that: back-transform the prediction, then score against observed
   quantity, exactly as the sigmoid branch already does two lines above.

## Note

The WTP→demand-curve transformation (sort WTP descending, cumulative-count so quantity at
price P = number of respondents with WTP ≥ P) lives at `server.R:338-346`. This is the core
method and it is currently documented ONLY here in the app, not in the book — see the book
repo's CLAUDE.md.
