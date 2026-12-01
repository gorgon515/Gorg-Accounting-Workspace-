# Career program: Dec 2026 to 2035

The milestone plan (RGNCS → mid-tier NYC PCS → wealth/MFO → own firm) as data, plus the source of the live tracking dashboard.

- `data/milestones.json`: 42 milestones (`id, stage, milestone, date (YYYY-MM-DD), end, label, dependency, gate, status`)
- `data/stages.json`: the 5 stages with start/end dates
- `data/gates.json`: gates G0 to G8 with pass conditions and fallbacks
- `data/far_attempts.json`, `data/pass_rates.json`: FAR scores and 2026 AICPA pass rates
- `dashboard.html`: the page code for the live dashboard (statuses and the TCP date are saved in the dashboard, not here)
