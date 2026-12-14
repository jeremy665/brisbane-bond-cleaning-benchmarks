# Brisbane Bond Cleaning Benchmarks (2026): Release v1.3.1

Open CC-BY-4.0 Queensland tenancy benchmark dataset, 72-company Greater Brisbane bond cleaner transparency study, and 42-agency Greater Brisbane & Queensland property manager exit inspection study (revalidated 14 Dec 2026) published on [GitHub Pages](https://jeremy665.github.io/brisbane-bond-cleaning-benchmarks/) and [Read the Docs](https://brisbane-bond-cleaning-standards.readthedocs.io/en/latest/).

## v1.3.1 QA Revalidation & Fixes (14 Dec 2026)

- Revalidated the Queensland property manager cohort from 44 to **42 distinct Queensland agency checklists** (excluding 1 agency link resolving to a QLD government Form 13 page and 1 Victorian RTBA operator, and reclassifying 1 editorial explainer out of the preferred-cleaner count).
- Revalidated the 72-cleaner transparency cohort: reclassified 1 introductory 3-hour + hourly operator as teaser-only (updating no-full-price share to **56% / 40 of 72**) and replaced 2 pricing snippets with their dedicated bond/end-of-lease page evidence.
- Synchronised 2026 Brisbane AUD pricing tables across all overview guides with the deterministic `engine/calculator.js` model and clarified QLD RTA Form 1a (Entry), Form 14a (Exit), Form 4 (Bond Refund), and Form 16 (Dispute Resolution).

## Live Tools, API & Open-Source Packages

- Interactive 42-Agency PM Exit Study & QLD Bond Refund / Dispute Letter Builder: https://bondcleanbrisbane.com/brisbane-property-manager-exit-inspection-study-2026/
- Interactive 72-Cleaner Transparency Study & Quote Red-Flag Auditor: https://bondcleanbrisbane.com/brisbane-bond-cleaning-transparency-study-2026/
- Interactive AUD Cost Calculator & A4 PDF Export: https://bondcleanbrisbane.com/
- Printable 37-Point QLD RTA Form 14a Checklist: https://bondcleanbrisbane.com/bond-cleaning-checklist-brisbane/
- OpenAPI 3.1 JSON / Remote MCP / A2A Estimator Spec: https://bondcleanbrisbane.com/openapi.json
- npm Package #1 (`brisbane-bond-clean-calc`): https://jeremy665.github.io/brisbane-bond-clean-calc/
- npm Package #2 (`qld-rta-form14a-checklist`): https://jeremy665.github.io/qld-rta-form14a-checklist/
