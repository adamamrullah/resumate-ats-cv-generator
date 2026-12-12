# ResuMate — ATS CV Generator

Created by Adam Amrullah.

ResuMate is an AI-powered resume review and ATS optimization assistant designed to help job seekers tailor their CVs to job descriptions.

## Features

- Resume review for structure, formatting, language and keyword relevance
- Job description analysis and skills matching
- Estimated resume-to-job alignment (not a validated ATS score)
- Actionable recommendations and resume tailoring

## Repository contents

- `plugin.json`: public-safe plugin manifest
- `skills/instructions/SKILL.md`: assistant instructions
- `skills/instructions/agents/openai.yaml`: interface metadata
- `.gitignore`: exclusions for private knowledge sources

## Usage

Adapt the instructions for a Custom GPT or compatible agent environment. This is a reference implementation, not a standalone application or independently verified installable release.

## Data and privacy

The original export included a 2,484-row resume dataset and six PDF references. These and the associated knowledge index are excluded because redistribution permissions have not been verified and the dataset contains potential personal information. No raw applicant data is included. Matching estimates are advisory and do not guarantee ATS performance or employment outcomes.

## License

See the existing [MIT License](LICENSE) for the published software and documentation.
