# chainfold

Non-life insurance loss-reserving toolkit in Dyalog APL.

`chainfold` is a production-oriented APL workspace for actuaries who run
quarterly reserving on claims triangles. It implements the core stochastic
reserving methods and the diagnostics that go into a typical IFRS 17 / Solvency
II actuarial best-estimate workflow:

* Cumulative / incremental triangle handling, with origin-by-development grids.
* Volume-weighted Chain-Ladder with optional excluded link-ratios, alpha-trim
  and per-period age-to-age picks.
* Mack (1993) prediction-error decomposition (process + parameter risk),
  one-year and ultimate.
* Bornhuetter–Ferguson, Cape Cod / Stanard–Bühlmann, and Benktander–Hovinen
  blending.
* Munich Chain Ladder (paid/incurred) with residual diagnostics.
* ODP / Pearson bootstrap with semi-parametric resampling and tail attachment.
* Tail-factor fitting (exponential, inverse-power, Weibull, Sherman) with
  Akaike scoring.
* CSV / fixed-width loaders, Schedule-P style segment files, currency
  triangulation against an FX table, and a Markdown / LaTeX report writer.

## Layout

```
src/
  Triangle.aplf         core triangle type and constructors
  Util.aplf             rounding, weighting, FX, date arithmetic
  ChainLadder.aplf      volume-weighted CL, link ratios, IBNR
  Mack.aplf             Mack std-error and one-year reserve risk
  BF.aplf               Bornhuetter-Ferguson, Cape Cod, Benktander
  Munich.aplf           Munich CL paid/incurred coupling
  Bootstrap.aplf        ODP bootstrap, percentile reserves
  Tail.aplf             tail factor curve fits + AIC selection
  Diagnostics.aplf      residual plots, calendar-year heatmaps
  IO.aplf               CSV / Schedule-P parsers, report writer
  Currency.aplf         minor-unit money type, FX triangulation
test/                   tinit + ⎕SE.UCMD #.Tester2 style unit tests
examples/               Taylor-Ashe, Mack 1993 paid, sample Schedule-P
data/                   reference triangles in CSV
docs/                   methodology notes
```

## Quick start

```apl
      ]LOAD chainfold
      T ← chainfold.IO.LoadCSV 'data/taylor_ashe.csv'
      cl ← chainfold.ChainLadder.Fit T
      cl.IBNR
      m  ← chainfold.Mack.Fit T
      m.MSE          ⍝ ultimate reserve MSE per origin
      m.OneYearMSE   ⍝ Merz-Wuthrich one-year CDR
      bs ← chainfold.Bootstrap.Run T 10000
      bs.Percentile 75 95 99.5
```

## Conventions

* `⎕IO ← 1` workspace-wide. Triangles are origin × development matrices,
  with future / unobserved cells held as `⎕NULL`.
* All amounts are stored in minor units (e.g. cents) as integers; the
  `Currency` namespace exposes the rounding rules.
* Results are namespaces, not classes: `cl.Factors`, `cl.Ultimate`, etc.

## Testing

```
      ]CREATE # chainfold
      ]LOAD chainfold
      chainfold.test.RunAll ⍬
```

Targets Dyalog 18.2+. No external dependencies beyond the standard
distribution and `Conga` (only for the optional HTTP report endpoint).
