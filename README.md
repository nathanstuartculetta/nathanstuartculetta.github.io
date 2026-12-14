# Nathan Stuart Culetta â€” Applied Data Science & AI Evaluation Portfolio

Live Portfolio Website: [https://nathanstuartculetta.github.io](https://nathanstuartculetta.github.io)  
GitHub Profile: [github.com/nathanstuartculetta](https://github.com/nathanstuartculetta)  
LinkedIn: [linkedin.com/in/nathan-stuart-culetta](https://www.linkedin.com/in/nathan-stuart-culetta) | Email: `nathanstuartculetta@gmail.com`  
Location: Toronto, Ontario, Canada (EST / UTC-5)

---

## Overview

Applied Data Scientist and AI Evaluation Specialist with 5+ years of hands-on experience across LLM post-training, fintech experimentation, and enterprise analytics consulting (HBSc in Data Science & Computer Science, Minor in Economics â€” University of Toronto, CGPA 3.82/4.00).

- **LLM Post-Training & QA:** 1,050+ RLHF and SFT evaluations across TELUS Digital AI Data Solutions (97.4% QA pass rate) and Scale AI (via Outlier).
- **Applied ML & Experimentation:** Production Python/PyTorch/SQL model validation pipelines, A/B test SRM diagnostics, and deposit cohort forecasting at Wealthsimple.
- **Executive Deliverables & Analytics Auditing:** Native PowerPoint reconstruction with defensible change logs and Excel/attribution audits across Deloitte Canada (Omnia AI), Konrad Group, and independent consulting.

---

## Featured Benchmark Repositories (139 Automated CI Tests)

| Project Repository | Problem Domain | Baseline & Verification | Empirically Verified Headline Result |
| :--- | :--- | :--- | :--- |
| [`ml-inference-stability-debugger`](https://github.com/nathanstuartculetta/ml-inference-stability-debugger) | PyTorch FP16 Stability & Autograd Memory | Unpatched 3L PyTorch `MiniCausalTransformer`; `saved_tensors_hooks` + **105 CI tests** | **29.99 MB -> 3.80 MB (-87.3% peak; -61.9% Step-1)**; 0 NaNs; 1.41xâ€“2.46x speedup |
| [`multimodal-pptx-slide-benchmark`](https://github.com/nathanstuartculetta/multimodal-pptx-slide-benchmark) | Multimodal Visual-to-Editable QA | 20 synthetic scenarios audited by `python-pptx` XML validator + **25 CI tests** | **20/20 pass** (190 shapes, 20 tables, 14 charts, **0 flat pictures**); **54.0 min avg SLA** |
| [`attribution-srm-audit-playbook`](https://github.com/nathanstuartculetta/attribution-srm-audit-playbook) | Marketing Attribution & Experimentation | 3 SQL scripts + SciPy SRM/power + live-formula Excel + 6-slide PPTX + **9 CI tests** | **+14.1% GA4 dupes ($87,114 gap)**; **chi2=25.60 SRM fail**; **34.0% power flag** |

> **Transparency Note:** Every chart, JSON report, Excel formula workbook, and PowerPoint file across all three repositories is programmatically generated and CI-verified on reproducible synthetic datasets (zero confidential employer or client data, zero AI-generated placeholder visuals).

---

## Website Architecture & Bundled Assets

- `index.html` â€” Portfolio storefront with top-right circular avatar, 3 spotlight benchmark cards, 6 capability cards, and direct recruiter links.
- `generic.html` â€” Detailed 5-part technical case studies (Problem & Data Scope, Baseline & Metric Selection, Verified Results, Failure Modes, Production Next Steps).
- `elements.html` â€” Evaluation philosophy, Python/SciPy SRM guardrail snippet, verified stack, benchmark & career QA tables, visual proof gallery, and certifications.
- `images/` â€” 100% real programmatic charts (`benchmark-diagnostic.png`, `slide-reconstruction-showcase.png`, `attribution-srm-dashboard.png`) plus `profile-avatar.jpg` (header icon & favicon).
- `assets/` â€” Spectral CSS, JS, and Font Awesome assets from HTML5 UP.

---

## License & Template Credits

- **Website Template:** Spectral by [HTML5 UP](https://html5up.net) (`@ajlkn`), adapted under the [Creative Commons Attribution 3.0 Unported License](LICENSE.txt).
- **Portfolio Content, Code & Verified Benchmarks:** Â© Nathan Stuart Culetta.
