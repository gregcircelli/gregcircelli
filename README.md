# Greg Circelli

Finance leader (FP&A, corporate finance, M&A and treasury) mostly at PE-backed roll-ups. Austin, TX.

Month-end, acquisitions and cash all fail the same way: a number looks finished before anyone has checked that it ties. A variance gets explained before someone finds the unmapped account. An acquired company's P&L gets restated before it ties to its trial balance. A forecast gets trusted before anyone tests what happens when a big customer pays late.

AI makes that worse and better at the same time. It makes the first draft fast, and the draft reads as finished whether or not it's right. The checks decide whether it's usable. So everything here is built the same way: the checks run first, and nothing goes out until it ties.

**[fpa-ai-evals](https://github.com/gregcircelli/fpa-ai-evals)** tests whether AI-written variance commentary is safe to send to a CFO. It uses 40 synthetic months with planted drivers and traps, six deterministic checks and a pass bar. Claude Opus 5.5 first scored 17/40, but most of those failures turned out to be my scorer misreading correct commentary. Fixing the scorer took it to 39/40. Then a held-out set, with the scorer frozen, dropped it back to 17/40, because my fixes had overfit to the first run's wording. v2 scores a structured figures table instead of prose.

**[fpa-variance-mcp](https://github.com/gregcircelli/fpa-variance-mcp)** runs variance analysis across six divisions on three ERPs and serves it to Claude as an MCP server. A checks gate blocks the report while any account is unmapped, and every mapping needs an approver and a reason. A month-end close agent runs pull, checks, mapping approval, commentary, sign-off and the Excel pack, with a human checkpoint at each step that matters.

**[cash-forecast-13wk](https://github.com/gregcircelli/cash-forecast-13wk)** is a direct-method 13-week cash forecast: AR aging into collections, payroll and AP timing, the revolver and borrowing base, and a liquidity floor. In the stress case, a major customer stops paying, and liquidity drops below the $5M floor in week 7.

**[rollup-integration-agent](https://github.com/gregcircelli/rollup-integration-agent)** onboards an acquired company. It validates the trial balance, proposes account mappings with confidence scores for approval, restates 12 months of P&L that ties back to the TB, and keeps owner items out of EBITDA.

All data is synthetic. Built with Claude Code: I set the design, the checks and the pass bars, and I review everything before it ships.
