# Code of Federal Regulations Case Analysis Dataset

This repository provides a structured framework to organize evidence and legal citations for analyzing physician health monitoring programs (starting with Dr. H's experience in South Carolina and extending to other states). Use the included guidance and CSV templates to assemble compliance matrices, evidence logs, and issue analyses that cite HIPAA, 42 CFR Part 2, ADA, Rehabilitation Act, Part 51, civil rights laws, due process, state rules, medical board policies, scholarly literature, and trade regulations.

## Repository Layout
- `docs/` — Narrative guidance on how to assemble and manage the dataset.
- `templates/` — CSV templates for compliance tracking, evidence logging, and topic analysis.
- `data/` — Place your actual datasets here (organize per state, keep sensitive data secured/off-repo). A starter workspace is available in `data/SC`.
- `outputs/` — Store generated reports or publication-ready summaries here.

## Getting Started
1. Review `docs/case-analysis-guide.md` for methodology and privacy considerations.
2. Make a working copy of the templates in `templates/` (per state or per issue) so you can safely edit them.
3. Populate the copied CSVs with your citations, evidence, and findings using the quickstart checklist below.
4. Keep raw or confidential data out of version control; commit only metadata and de-identified summaries.

## Quickstart Checklist
1. **Create a workspace:** Add a folder under `data/` for the jurisdiction you are analyzing (e.g., `data/SC`).
2. **Copy templates:** Duplicate the CSVs in `templates/` into the workspace (for example, `cp templates/*.csv data/SC/`).
3. **Fill the Compliance Matrix:** List each federal and state requirement, link the governing citation, and note whether the program is compliant, has a gap, or poses a risk.
4. **Log evidence:** Record every document or dataset in `evidence-log.csv` with its source, chain of custody, and relevance to specific requirements or topics.
5. **Summarize issues:** Use `topic-analysis.csv` to connect facts to legal authorities, identify violations, and outline remediation or complaint language.
6. **Generate outputs:** Export summaries or reports into `outputs/` for sharing with counsel, regulators, or publication reviewers.
7. **Repeat for other states:** Mirror the folder and template approach as you expand the analysis to additional jurisdictions.

## Notes
- Tailor jurisdictional citations to each state as you expand beyond South Carolina.
- Link evidence records to compliance requirements and topic analyses to maintain traceability for complaints or publications.
