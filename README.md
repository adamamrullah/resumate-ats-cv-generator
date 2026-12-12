<p align="center">
  <img src="assets/gpt-icon.png" alt="ResuMate logo" width="128" height="128">
</p>

# ResuMate — AI-Powered ATS CV Generator

**Turn an existing CV into a targeted, ATS-friendly application — without inventing experience.**

Created by Adam Amrullah.

ResuMate is a reusable AI career-assistance workflow that helps job seekers evaluate their resumes, understand role requirements and tailor their applications. Originally built as a Custom GPT, it was migrated to a private ChatGPT plugin on 11 December 2026. This repository shares its public-safe configuration and reusable agent instructions.

[Features](#features) · [Workflow](#how-resumate-works) · [Get started](#get-started) · [Privacy](#data-and-privacy)

## The problem

Tailoring a CV for every vacancy is time-consuming. Job seekers must balance relevant keywords, clear evidence of their achievements, readable formatting and the requirements of applicant tracking systems (ATS). Generic AI rewrites can also introduce inaccurate claims.

## The solution

ResuMate turns resume review into a structured, repeatable workflow. It analyzes the existing CV, extracts relevant requirements from an optional job description, identifies gaps and recommends improvements grounded in the candidate's actual experience.

## Features

| Capability | What it delivers |
| --- | --- |
| ATS-oriented resume review | Feedback on structure, formatting, section headings and readability |
| Job description analysis | Key skills, qualifications and role-specific terminology |
| Resume-to-job alignment | An advisory match estimate and comparison of relevant experience |
| Gap analysis | Missing or underrepresented requirements and actionable recommendations |
| AI-assisted tailoring | A revised CV on request, preserving factual accuracy |
| Human oversight | User confirmation before adding unverified skills, credentials or achievements |

## How ResuMate works

```mermaid
flowchart TD
    A["Input: Existing CV"] --> B["Analyze structure, language and ATS readability"]
    B --> C{"Target job description provided?"}
    C -->|Yes| D["Extract role requirements and keywords"]
    D --> E["Compare CV evidence with role requirements"]
    E --> F["Estimate alignment and identify gaps"]
    C -->|No| G["General CV quality assessment"]
    F --> H["Structured review: strengths, gaps and prioritized recommendations"]
    G --> H
    H --> I{"User requests a tailored CV?"}
    I -->|No| J["Deliver actionable review"]
    I -->|Yes| K["Confirm missing or uncertain facts"]
    K --> L["Rewrite using verified experience and relevant keywords"]
    L --> M["Output: Tailored, ATS-friendly CV"]
```

The diagram represents the intended agent workflow, not a separately implemented deterministic scoring engine. The user remains responsible for confirming factual accuracy and reviewing the final CV.

## Get started

### Option 1 — ChatGPT plugin

If your ChatGPT account supports personal plugin uploads, you can import a compatible ResuMate plugin ZIP into your own account.

1. Clone or download this repository and extract the files.
2. Package the plugin files with `plugin.json` and the `skills/` directory at the archive root. For example, from a local Git clone:

   ```bash
   git archive --format=zip --output=resumate-chatgpt.zip HEAD
   ```
3. In ChatGPT on the web, open **Plugins > Add ZIP file**, if available.
4. Upload the archive, review the plugin and install it if accepted.
5. Select ResuMate in a conversation and provide your CV and, optionally, a job description.

The public repository is a sanitized reference export, not an OpenAI-verified or tested installable release. Import availability depends on your account and permissions. If ZIP import is unavailable or validation fails, use the instructions in [SKILL.md](skills/instructions/SKILL.md) as a reusable prompt or create a personal skill/plugin where supported.

Official reference: [Custom GPT retirement and migration FAQ](https://help.openai.com/en/articles/20001519-custom-gpt-retirement-and-migration-faq).

### Option 2 — Claude

The core workflow is portable as an agent skill; the OpenAI-specific plugin manifest is not a Claude plugin.

1. Download [SKILL.md](skills/instructions/SKILL.md).
2. Create a folder named `resumate` containing the file. Change the YAML front matter name to `resumate` and description to a clear resume-review description.
3. ZIP the skill folder, with `resumate/SKILL.md` inside the archive.
4. In Claude, open **Customize > Skills**, choose to create/upload a skill and upload the ZIP if that feature is available.
5. Enable the skill and ask Claude to review or tailor your CV.

For Claude Code, the adapted file can instead be placed at `.claude/skills/resumate/SKILL.md` in your project. As a fallback, paste the instructions into a Claude conversation or Project instructions. Native installation and output parity have not been tested.

Official reference: [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

### Example prompts

- Review my CV for ATS-friendly formatting and identify the biggest improvements.
- Compare my CV against this job description and explain my strengths and gaps.
- Tailor my CV for this vacancy using only my confirmed experience and achievements.

## Repository structure

```text
resumate-ats-cv-generator/
├── README.md
├── LICENSE
├── plugin.json
├── assets/
│   └── gpt-icon.png
├── .gitignore
└── skills/
    └── instructions/
        ├── SKILL.md
        └── agents/
            └── openai.yaml
```

## Technology and design

ResuMate demonstrates prompt engineering, reusable agent skills, structured AI-assisted analysis, human-in-the-loop review and cross-platform instruction portability. It relies on the host AI assistant's reasoning and document capabilities, rather than a standalone backend or proprietary ATS integration.

## Project status

The original ResuMate Custom GPT is no longer publicly accessible following its migration on 11 December 2026. The migrated plugin remains private; this repository provides the public-safe implementation for adaptation and personal use. It is not a listing in the public ChatGPT plugin directory.

## Data and privacy

The original export included a 2,484-row resume dataset and six reference PDFs. These files and their knowledge index are intentionally excluded because of potential personal information and unverified redistribution rights. No raw applicant data is included. This edition does not reproduce the original reference library.

Resume-to-job match estimates are advisory, not validated ATS scores. ResuMate does not guarantee ATS acceptance, interviews or employment. Users should avoid uploading unnecessary sensitive information and verify all generated claims.

## License

The published software and documentation are available under the existing [MIT License](LICENSE).

## Author

**Adam Amrullah** — Growth & Performance Marketer · AI Workflow Builder

[GitHub profile](https://github.com/adamamrullah)
