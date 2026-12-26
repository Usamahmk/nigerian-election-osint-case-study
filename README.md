# Nigerian Election Information Integrity

**OSINT / WEBINT portfolio case study**  
**Author:** Usama Hashim Adam

> A source-led investigation tracing the recirculation of historical Nigerian election footage and evaluating its presentation as evidence of ballot manipulation during the 2023 presidential election.

## Key finding

The footage was publicly available online by **13 April 2015** and was later recirculated in 2019 and 2023. AFP Fact Check assessed the 2023 APC-related claim as false, while ICIR identified the visible yellow ballot-paper logo as Accord Party, not APC. The exact recording date and full circumstances of the original incident remain unverified.

## Repository contents

```text
Nigerian_Election_OSINT_Portfolio/
├── README.md
├── LICENSE
├── .gitignore
├── report/
│   ├── final_report.md
│   ├── final_report.pdf
│   └── final_report.docx
├── evidence/
│   ├── evidence_register.csv
│   ├── source_log.md
│   └── screenshots/
│       └── README.md
├── analysis/
│   ├── methodology.md
│   ├── chronology.md
│   ├── analytical_assessment.md
│   └── limitations_and_ethics.md
└── assets/
    ├── investigation_workflow.svg
    └── chronology.svg
```

## Start here

1. Read [`report/final_report.md`](report/final_report.md) or the PDF.
2. Review [`evidence/evidence_register.csv`](evidence/evidence_register.csv).
3. Review [`evidence/source_log.md`](evidence/source_log.md) for source URLs and collection notes.
4. Read the methodology and limitations in `analysis/`.

## Evidence image note — action required

The investigator supplied screenshot links from a GitHub repository. The links are preserved below and referenced in the report. During package assembly, GitHub's raw-file download endpoint did not return the binary image files to the packaging environment, so the original screenshots could not be embedded in this ZIP. **The screenshots are not fabricated or recreated.**

- [Screenshot 1 — 2019 narrated version](https://github.com/Usamahmk/Computer-Vision-Annotation-Portfolio/blob/main/Screenshot%202026-12-26%20183025.png)
- [Screenshot 2 — 2015 source video](https://github.com/Usamahmk/Computer-Vision-Annotation-Portfolio/blob/main/Screenshot%202026-12-26%20183056.png)
- [Original evidence bundle — OSINT 2.zip](https://github.com/Usamahmk/Computer-Vision-Annotation-Portfolio/blob/main/OSINT%202.zip)

Before publishing this repository, download those original files and place them in `evidence/screenshots/`. Keep original filenames or rename them consistently with the evidence register. Update the screenshot index with filenames and SHA-256 hashes.

## How to publish to GitHub

1. Extract the ZIP.
2. Open the extracted `Nigerian_Election_OSINT_Portfolio` folder.
3. Add the original screenshots to `evidence/screenshots/` (see note above).
4. Create a new **public** GitHub repository, for example `nigerian-election-osint-case-study`.
5. Upload the contents of this folder to the repository root, or run:

```bash
git init
git add .
git commit -m "Add Nigerian election OSINT case study"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/nigerian-election-osint-case-study.git
git push -u origin main
```

Replace `YOUR-USERNAME` with your GitHub username and use the repository URL GitHub provides.

## Responsible-use note

This case study uses public-source material for information verification. It does not identify private individuals, infer motives, or make legal findings. Publication dates are not treated as recording dates. Allegations are attributed to their publishers, and inaccessible sources are documented as such.

## Disclaimer

This is an independent portfolio exercise. It is not an official report for INEC, a political party, a news organisation, or a fact-checking organisation.
