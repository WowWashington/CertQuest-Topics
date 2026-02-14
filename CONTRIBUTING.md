# Contributing to CertQuest Topics

Thanks for contributing! This guide explains how to submit a new certification study pack.

## Prerequisites

- Familiarity with [CertQuest](https://github.com/WowWashington/CertQuest)
- Understanding of YAML format
- Review the [CertQuest _template](https://github.com/WowWashington/CertQuest/tree/main/certifications/_template) for the required schema
- Read the [HowTo-CreateMoreQuizTopics.md](https://github.com/WowWashington/CertQuest/blob/main/HowTo-CreateMoreQuizTopics.md) guide

## Folder Structure

Your submission must follow this exact structure:

```
your-cert-id/
├── config.yaml              # REQUIRED: Certification configuration
├── intros.yaml              # OPTIONAL: Domain introductions
└── scenarios/
    ├── domain_1.yaml        # REQUIRED: At least one domain
    ├── domain_2.yaml
    └── ...
```

### Naming Rules

- **Folder name**: lowercase, hyphens only (e.g., `comptia-security-plus`, `aws-cloud-practitioner`)
- **Folder name MUST match** the `certification.id` in your `config.yaml`
- **Scenario files**: `domain_1.yaml`, `domain_2.yaml`, etc. (sequential from 1)

## Required Files

### config.yaml

Must include these sections:
- `certification` — id, name, full_name, organization
- `domains` — count and list with theme-specific titles
- `presentation` — at least one theme with game_title, player_term, narrator
- `scoring` — scenarios_per_domain, xp/hp values, title thresholds

### scenarios/domain_N.yaml

Each scenario must have:
- `id` — unique snake_case identifier (prefix with domain: `d1_topic_name`)
- `domain` — domain number (matches file)
- `correct_index` — 0-based index of correct answer
- `xp_reward` and `hp_penalty`
- `domain_reference` — study reference string
- `themes.<theme_key>` — title, narrative, 4 choices, success_text, failure_texts

**Critical rules:**
- Exactly **4 choices** per scenario
- `correct_index` is **0-based** (0 = first choice)
- `failure_texts` only includes indices for WRONG answers
- Content for every theme declared in config.yaml

## Updating topics.json

Add your topic to the `topics` array in `topics.json`:

```json
{
  "id": "your-cert-id",
  "name": "Short Name",
  "full_name": "Full Official Certification Name",
  "organization": "Issuing Org",
  "domain_count": 5,
  "scenario_count": 50,
  "themes": ["standard"],
  "description": "One-line description of the certification.",
  "files": [
    "config.yaml",
    "intros.yaml",
    "scenarios/domain_1.yaml",
    "scenarios/domain_2.yaml"
  ]
}
```

**The `files` array must list every file in your folder.** The downloader uses this list to fetch files.

## Quality Guidelines

- Scenarios should be educational, not trick questions
- Provide thorough explanations in `success_text` and `failure_texts`
- Reference real exam objectives in `domain_reference`
- Test your pack locally before submitting (copy into CertQuest `certifications/` and play it)

## Submission Process

1. Fork this repo
2. Create your certification folder with all required files
3. Add your entry to `topics.json`
4. Test locally by copying into CertQuest's `certifications/` folder
5. Submit a pull request with a description of the certification and source materials referenced
