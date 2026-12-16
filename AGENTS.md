# ModelScope maintenance instructions

These instructions document the owner's requested maintenance workflow for this repository. Apply them when the user asks to update ModelScope, update the site, refresh figures, or add major new models. Follow the active user's request and the agent's tool permissions.

## Project and publishing

- Live site https://mikesheer001-source.github.io/modelscope-ai-benchmarks/
- Source https://github.com/mikesheer001-source/modelscope-ai-benchmarks
- Branch main. GitHub Pages publishes through .github/workflows/pages.yml after a push.
- This is a static HTML, CSS, and JavaScript application. data.js supplies the main snapshot. app.js calculates the chart, filtering, exports, and Pareto frontier.
- Read the current branch, index.html, data.js, app.js, and README.md before editing. Preserve concurrent changes and compare the branch head before publishing.

## What an update request means

1. Research current releases and benchmarks through the current day. Check Artificial Analysis's changelog, release catalogue, model pages, comparisons, and methodology. Cross-check launch and availability details against model developers' official announcements. Reddit can surface leads and disagreements. Benchmark values come from the original evaluator.
2. Refresh existing models' published Intelligence Index, weighted USD cost per Intelligence Index task, and every available component score.
3. Add major newly released general-purpose models within the owner's chosen families. The current scope is OpenAI/ChatGPT, Anthropic/Claude, Google/Gemini, SpaceXAI/xAI/Grok, Z AI/GLM, Meta/Muse, plus a couple of popular Kimi configurations and a couple of popular DeepSeek configurations. For Kimi and DeepSeek, select the representative flagship and efficient configurations using current adoption and benchmark evidence. Use the active user's explicit scope changes.
4. Include all publicly benchmarked reasoning effort settings of an added flagship, including separately benchmarked special modes such as Persistent. Keep the provider/service tier distinct from reasoning effort. Duplicate API hosts or speed tiers are unnecessary unless the user asks.
5. Keep existing models unless the user requests removal. Keep superseded families gray through olderFamilies in app.js and give active new families distinguishable colors. Family columns remain ChatGPT, Anthropic, Gemini, and Miscellaneous within the Latest / primary and Older / secondary filter sections. Maintain olderFamilies (gray chart color) and secondaryFamilies (filter placement) in app.js as releases change. Secondary placement is independent of visibility and the calculated Pareto frontier; keep all families selectable and preserve the user's explicit classifications.
6. Update source links, verification dates, benchmark versions, counts, README.md, and the cache identifiers in index.html. Validate and publish the completed change. Report added models and any missing or retained measurements concisely.

## Benchmark integrity

- Use Artificial Analysis's current Intelligence Index suite and record its exact version. As of the December 15, 2026 refresh it is v5.0.2, with Terminal-Bench 4.1.
- Match a configuration by its release and exact effort setting. Match Claude's Default Fallback configurations explicitly. Confirm renamed models instead of guessing equivalence.
- Distinguish API configurations from ChatGPT presets. Existing ChatGPT High reference rows and the October v4.3.2 archive have their own historical treatment.
- The X-axis is the published weighted cost in USD per Intelligence Index task. Input/output prices per million tokens, total suite cost, Coding Agent Index costs, and subscription costs have different units.
- Read the published composite directly. Its Omniscience contribution uses separate accuracy and non-hallucination weights. The chart's AA-Omniscience column is the published net score.
- Preserve precision for calculations. Current figures retain six decimal places where available, while the UI can round for readability. Convert proportion-valued component fields to percentages exactly once.
- Use null for missing measurements, and keep published zeroes as zero. If carrying forward an existing value, retain its earlier verification date and source. Record a change of benchmark version explicitly. A Terminal-Bench 4.0 score cannot populate the Terminal-Bench 4.1 field.
- Cost and score are required for a plotted point. Missing values remain visible in the dataset. The frontier uses the enabled families, matching suite versions, and unrounded stored values.
- Never treat a new overall snapshot date as proof every cell was remeasured. model_metric_dates records verification dates by numeric field. model_dates records the index/cost verification date. A source verification date describes when the source was checked, not when its experiment ran.

## Reading public chart data

Artificial Analysis's public model pages embed the same data used by their visible charts in a serialized initialModels array. This can provide exact values when text extraction rounds or omits them. Inspect the current schema before using it. Fetch public pages normally and respect site access restrictions.

Match release.slug, effort.slug, slug, and name before taking a row. A page's first row or default effort can change. Relevant fields in the December 2026 page data are

| ModelScope field | Public chart field |
| --- | --- |
| Cost per task USD | intelligenceIndexCostPerTask.cost.total |
| Intelligence Index | intelligenceIndex |
| AA-Briefcase v1.1 | briefcaseBreakdown.overall.elo |
| AutomationBench-AA | automationBenchPartialScore multiplied by 100 |
| GDP.pdf | gdpPdfAllPass multiplied by 100 |
| FrontierCode-AA 2.0 | frontierCode20 multiplied by 100 |
| Terminal-Bench 4.1 | terminalBench41 multiplied by 100 |
| Terminal-Bench-Science 0.1 | terminalBenchScience multiplied by 100 |
| CritPt v2 Hard Subset | critptAgenticHard multiplied by 100 |
| AA-Omniscience v1.1 net score | omniscience |
| HLE-Diamond | hleDiamond multiplied by 100 |

Check a sample against visible source tables, FAQ results, or the original evaluator's release report. Source model pages for every included release remain in data.js.

## Data and code contract

- data.js assigns a JSON-compatible object to window.AI_BENCHMARK_DATA.
- models rows use the order in fields. Each row currently contains name, family, cost, composite, then nine component values.
- model_sources maps a display name to its primary evaluator model page. component_sources and model_metric_sources identify supporting evidence.
- model_metric_dates arrays align with row.slice(2). Each entry is the last source-verification date for that numeric value, or null if no measurement is present.
- model_versions and model_dates override the snapshot defaults for individual configurations. Retained historical references require accurate dates and suite labels.
- review counts describe this refresh, with verified_figures, retained_figures, changed_figures, and added_configurations counted from the actual data.
- archive-data.js is the October historical snapshot. Existing updates.js is an optional API overlay whose suite and snapshot date must match the base. Its API workflow is separate from an AI-directed manual refresh.
- Keep source instructions discoverable through index.html metadata and its non-rendered maintenance JSON, AGENTS.md, and llms.txt. Update those instructions if the data contract changes.

## Verification and delivery

1. Parse data.js and check unique names, row lengths, finite numeric values or null, percentage ranges, positive or zero costs, all source links, and source dates.
2. Check the JavaScript syntax. Exercise normal chart entry points, new family buttons, individual effort points, model detail cards, metric changes, filters, and CSV export. Verify the frontier responds to the refreshed values.
3. Check historical references and archive mode after changing suite labels or field mappings.
4. Commit only the intended site changes, publish through the existing Pages workflow, and wait for a successful deployment. Retry recoverable deployment failures.
5. Verify the deployed snapshot and new models. If browser QA is unavailable, state that specific limit and report the checks actually completed.
6. Source guidance helps future AIs understand the task. Updating still depends on the active AI having source access and authorized GitHub write access. The page does not start unattended research merely by being opened.

