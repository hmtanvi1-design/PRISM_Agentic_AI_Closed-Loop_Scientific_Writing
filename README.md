# PRISM Metabolomics Dissertation, Trace Logs and Supporting Materials

**Author:** Tanvi Hunakunti
**Programme:** MSc in AI, University of Surrey, School of Computer Science and Electronic Engineering
**Supervisors:** Dr Matt Spick and Dr Tony Onoja
**Submission date:** 1 September 2026

This repository accompanies the MSc dissertation *PRISM: Agentic AI Closed-Loop Scientific Writing* and holds the full trace log for the OpenAI PRISM closed-loop autonomous scientific writing workflow applied to three metabolomics source datasets by a non-domain operator. The dissertation itself is submitted separately through the university system.

## What this repository is for

The workflow tested in the dissertation extends the published PRISM baseline in two ways. A non-domain operator applies the workflow to three metabolomics datasets outside their own field of knowledge, and an adversarial red team / blue team peer review layer (PRISM as the blue team defending its manuscript, two persona-differentiated reviewer LLMs as the red team challenging it) is added to the closed loop under a fixed schema and stopping condition. This repository contains every operator prompt, every PRISM response, every reviewer output, every Pangram report and the terminal before-review and after-review manuscripts for each of the three datasets, so that the whole process is externally inspectable end to end.

## Structure

```
prism-metabolomics-dissertation/
├── README.md
├── LICENSE
└── datasets/
    ├── dataset-1-s-presto/
    │   ├── papers/       (before-review PDF + two after-review PDFs)
    │   ├── prompts/      (Prompts_Dataset-1.docx, full timestamped prompt log)
    │   ├── reflective/   (Reflective-Dataset-1.docx, reflective analysis)
    │   └── pangram/      (Pangram 3.3.2 and Pangram 4.0 reports)
    ├── dataset-2-berg-leishmania/
    │   ├── papers/
    │   ├── prompts/
    │   ├── reflective/
    │   └── pangram/      (Pangram 4.0 report)
    └── dataset-3-peters-csf/
        ├── papers/
        ├── prompts/
        ├── reflective/
        └── pangram/      (Pangram 4.0 report)
```

## The three source datasets

The workflow was applied to three publicly available metabolomics deposits:

1. **Dataset-1: S-PRESTO plasma lipidomics.** Chen et al. 2023, BMC Medicine, `doi:10.1186/s12916-023-02740-x`. Multi-ethnic Singaporean cohort of 1,032 recruited women, with 1,595 plasma samples across preconception, pregnancy and postpartum, and 689 lipid species measured per sample.

2. **Dataset-2: Berg 2015 Leishmania donovani drug-resistance metabolomics.** Berg et al. 2015, Antimicrobial Agents and Chemotherapy, `doi:10.1128/AAC.04231-14`. Untargeted LC-MS study of one wild-type line and nine drug-resistant lines (four single-drug-resistant, five combination-therapy-resistant), each in four biological replicates.

3. **Dataset-3: Peters 2021 CSF ageing metabolomics.** Peters et al. 2021, Scientific Reports, `doi:10.1038/s41598-021-97491-1`. Untargeted LC-HRMS study of 41 non-neurological control subjects aged 20 to 74, deposited at MetaboLights under accession `MTBLS749`.

## How to read the trace logs

For each dataset:

- **`papers/`**: the PDF manuscript in three states. `Before_Peer_Review` is the PRISM autonomous first draft after formatting corrections, ready for adversarial peer review. An interim state named after which reviewer accepted first (`ChatGPT_Accepted` on Dataset-1, `Gemini_Accepted` on Dataset-2 and Dataset-3). `Both_Accepted` is the terminal state when both reviewers reached the stopping condition. The filenames show at a glance which reviewer moved to Accept first, which is itself a finding: the domain-persona Gemini reviewer accepted first on 2 of 3 datasets.
- **`prompts/`**: the Prompts document records every operator prompt, every PRISM response (chat message plus file diff), every reviewer output (verbatim under the fixed schema) and every response time. Read this alongside the corresponding manuscript state to see the full trace.
- **`reflective/`**: the Reflective Analysis is a narrative summary of the workflow run from the operator's point of view. Read this after the Prompts document for the interpretive layer.
- **`pangram/`**: the AI text detection reports from Pangram. Dataset-1 has two reports (Pangram 3.3.2 in June 2026 and Pangram 4.0 in August 2026, on the same terminal PDF) which together give the detector version drift finding of the dissertation.

## How to cite

If citing this repository, please cite the dissertation. A Zenodo DOI will be added after submission.

## Licence

MIT License

## Contact

For questions about the workflow, the trace logs or the dissertation itself, contact the author through the University of Surrey.
