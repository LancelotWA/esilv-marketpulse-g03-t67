The goal of this TD is to add a Dash dashboard to MarketPulse, so traders have a visual interface instead of the terminal. The dashboard only does presentation: it uses build_market_snapshot() from main.py and does not call the providers or calculate anything.

I start on the branch feature/TD11-dash-dashboard with a clean working tree and I run main.py to have the reference values ([photos/0.png](photos/0.png)). The provider is Bloomberg stage in APPROVED_SAMPLE mode.

I install dash and plotly in the venv and I add them to requirements.txt, next to yfinance ([photos/1.png](photos/1.png))

I create src/dashboard.py with a minimal layout first and I run it, Dash is running on http://127.0.0.1:8050/ ([photos/2.png](photos/2.png)). The page only shows the title, so Dash works ([photos/3.png](photos/3.png))

Then I build the snapshot once and I display the context : provider, instrument, benchmark, lookback and interval ([photos/4.png](photos/4.png)). I keep the label "Bloomberg stage - APPROVED_SAMPLE", it is not live Bloomberg data.

After that I add the 3 indicators and the base 100 chart with AAPL and SP500 ([photos/5.png](photos/5.png)). The values are only formatted, not recalculated. They are the same as in the terminal : +6.48% for AAPL, +2.15% for SP500 and +4.33 pts of relative performance. Both series start at 100 and finish at 106.48 and 102.15.

I check that dashboard.py has no fetch_ call and no formula, then I commit only requirements.txt and src/dashboard.py and I push ([photos/6.png](photos/6.png)). The PR #21 is reviewed and merged into main.
