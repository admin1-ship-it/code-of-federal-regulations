# Case Analysis Dataset Guide

This repository organizes materials to support a comprehensive case analysis of Dr. H's experience in a physician health monitoring program (PHMP) in South Carolina and similar programs in other states. The goal is to capture evidence, legal authorities, and analytic notes in a structured format that can be adapted for publication or regulatory complaints (e.g., HHS, EEOC, SAMHSA, DOJ, FTC).

## Objectives
- Consolidate federal and state legal citations (HIPAA, 42 CFR Part 2, ADA, Rehabilitation Act, Part 51, civil rights and due process provisions, trade laws) relevant to PHMP practices.
- Track state medical board policies and other state-specific rules impacting monitoring programs.
- Catalog evidentiary sources (scholarly articles, policies, correspondence, exhibits) with traceable provenance.
- Provide repeatable templates (compliance matrix, evidence log, topic analysis) that scale to other states.

## Suggested Repository Structure
- `templates/` — CSV templates for compliance matrices, evidence logs, and topic analyses.
- `docs/` — Narrative guidance, methodology notes, and jurisdiction-specific appendices.
- `data/` — Your actual datasets (keep raw data separate from processed outputs). Add subfolders per state, e.g., `data/SC`, `data/CA`, etc.
- `outputs/` — Generated reports, charts, or publication-ready summaries.

## Data Hygiene and Privacy
- Store individually identifiable health information in encrypted form and restrict access in accordance with HIPAA and 42 CFR Part 2.
- Use de-identification where feasible; track any re-identification keys separately with access controls.
- Record the lawful basis for each data element (e.g., patient consent, regulatory allowance) in the evidence log.

## How to Use the Templates
1. **Compliance Matrix (`templates/compliance-matrix.csv`)** — Map each requirement to evidence and status. Include both federal and state citations, plus program-specific policies.
2. **Evidence Log (`templates/evidence-log.csv`)** — Register every document, data file, or exhibit with source, chain of custody, and relevance to claims.
3. **Topic Analysis (`templates/topic-analysis.csv`)** — Summarize issues (e.g., due process violations, disability discrimination) with facts, controlling authorities, and analytic conclusions.

## Hands-On Workflow
1. **Set up a state folder** under `data/` (e.g., `data/SC`) and copy the CSV templates into it. Consider a subfolder for sensitive materials that stay off-repo.
2. **Populate the Compliance Matrix** first to enumerate requirements. Add an `Applicability` note when a rule is state-specific or program-specific.
3. **Attach evidence** to each requirement by adding rows in `evidence-log.csv`. Use consistent IDs so the `Evidence Reference` column in the matrix can point directly to the source.
4. **Write concise issue summaries** in `topic-analysis.csv`, linking back to the relevant requirements and evidence IDs for traceability.
5. **Export deliverables** to `outputs/` (e.g., PDF briefs, CSV summaries) for counsel, regulators, or publication reviewers.
6. **Iterate across states** by cloning the state folder structure and updating only the jurisdiction-specific citations and evidence.

## Case-Specific Notes
- **South Carolina focus:** Begin with SC statutes, regulations, and SC medical board policies governing PHMP participation, confidentiality, testing, and discipline.
- **National replication:** For other states, mirror the folder and template approach, noting deviations in policy, procedure, and legal exposure.
- **Cross-jurisdiction comparison:** Use consistent issue codes to compare practices across states (e.g., ADA accommodations, consent practices, referrals, reporting).

## Version Control Tips
- Keep raw data out of version control or use encrypted blobs; commit only metadata, summaries, and anonymized derivatives.
- When updating a template, document changes in the commit message so downstream analyses remain consistent.

## Next Steps
- Populate `templates/` CSVs with your data.
- Add state-specific appendices under `docs/` as you gather citations and policies.
- Generate consolidated compliance and risk summaries in `outputs/` for review or submission.
