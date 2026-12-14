# Budzik Invitational

A standalone league history website with searchable all-time totals, regular-season and playoff filters, records, head-to-head comparisons, division titles, moves/trades analysis, weekly matchup planning, and playoff estimates.

## Publish free with GitHub Pages

1. Create a public GitHub repository named `budzik-invitational`.
2. Extract this ZIP. Upload the contents directly to the repository root, including `index.html`, `bundle.js`, `style.css`, and the data files. Do not upload the ZIP itself or place everything inside another folder.
3. Open repository Settings → Pages.
4. Select Deploy from a branch, branch `main`, folder `/ (root)`, and Save.
5. GitHub will show your public site URL, usually `https://YOUR-USERNAME.github.io/budzik-invitational/`.

No ChatGPT subscription, API key, npm installation, or server is needed. GitHub Pages supports free hosting for public repositories.

## Open locally

Double-click `index.html` after extracting the ZIP. Keep the files together. The archive is embedded in the page so it also works without a server.

## Update the site

- Edit `history.json` to change league data.
- Edit `app.js`, `core.js`, `style.css`, or `index.template.html` to change behavior or appearance.
- Run `python build.py` (or `python3 build.py`) to regenerate `index.html` and `bundle.js`.
- Upload the changed source and generated files to GitHub. Pages publishes the new commit automatically.
- Optional verification: with Node.js installed, run `node --test checks/*.test.mjs`.

Do not edit only the embedded data in `index.html`; `history.json` is the editable source.

## Data snapshot and behavior

Current season: 2026, final team results through Week 13 (78 matchups). The 120 starter box scores cover Weeks 1–9 and 12. All 12 Week 13 records match the supplied Yahoo records. The original archive for 2015–2025 is preserved.

New pages:
- Points by position: weekly averages or totals, week-range filters, sorting, team weekly detail, player detail, and CSV export. FLEX is separate from RB, WR and TE. WR combines the two WR slots; FLEX combines both FLEX slots.
- Trade analyzer: compare best legal starting lineups before and after multi-player deals. Initial pools use the latest supplied starters. Add bench players or replacements and edit expected PPG before judging a trade. Historical observed starter averages include zero scores and are not forward projections. It does not assume full current roster ownership from old roster snapshots.
- 2026 trade log: both sides of each deal, with team and status filters. Each completed trade counts once for each participating team.
- Playoff simulator: pick winners for the remaining Week 14 matchups and see the resulting playoff field.
- Scenario generator: selected team/goal, exhaustive win/loss paths affecting a division, and an illustrative successful finish with downloadable full results. Exact path counts are not probabilities and ignore score locks. Future PF resolves record ties in the Monte Carlo simulation.

Saved qualification rules: three division winners plus three wild cards; top two division winners get byes. Overall record, then total season PF, determines standing. The championship simulation assumes Weeks 15–17, single-week rounds and reseeding; confirm this bracket assumption against league settings. Exact record-and-PF ties use stable manager ordering only as a computational fallback, not a confirmed Yahoo rule.

The Scenario generator uses each team's mean through the latest completed week, observed scoring variability shrunk toward a 30-point standard deviation, and uncertainty in team strength. It has no live injury updates, player projections, or NFL bye modeling. Finite-run 0% and 100% are not mathematical elimination or clinch proofs.

The separate older Playoff predictions page remains available with its original historical-variability model; its estimates can differ from the new configurable simulator.

Trade edits, score locks and simulator adjustments are temporary in the current page session. They do not change saved league data. The website does not automatically pull Yahoo results.

## Update files

The included `UPDATE_INSTRUCTIONS.txt` explains the GitHub upload. Run `python build.py` after edits to regenerate `bundle.js` and `index.html`. Calculation tests: `node --test checks/*.test.mjs`.

## Streamlit Cloud

Use `app.py` as the main file and upload `requirements.txt` plus the website assets. The launcher embeds the built HTML, JavaScript and CSS, including downloadable archive data. It replaces the unrelated NFL Prospect Lab entry point. Only Streamlit is required; Matplotlib and pandas are unnecessary. Rebuild index.html/bundle.js with `python build.py` after source edits before uploading.

## December 2 update

All final results through Week 13 are saved. Renames preserve Yahoo identity: team 5 is Dancing Doodles (Josh), team 9 is The Downfall (Mike), and team 8 is Barking Bulldawgs (Ryan). Older names are retained as aliases in the data. Week 14 has six matchups with an in-progress Yahoo score and projection snapshot from December 14. These matchups enter the standings once final scores are supplied. Standings, overall scoring, power rankings and both playoff models use all supplied finals. Position analysis and trade player samples use Weeks 1–9 and 12. The 2026 trade log includes both sides of 23 completed and two vetoed deals, dated September 22 through December 1.

The current Yahoo playoff settings remain unverified. Saved rules and championship assumptions are labeled in the simulator and scenario generator. No new Yahoo-rule claims were inferred from the matchup results.
