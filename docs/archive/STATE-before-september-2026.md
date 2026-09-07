# CertQuest-Topics - Project State

> Resume instruction: "Read STATE.md to understand where we are in the project and what needs to happen next. Do not review the previous chat history."

## Project Overview

**CertQuest-Topics** is the community content repository for [CertQuest](https://github.com/WowWashington/CertQuest). It contains certification study packs that users can download and play through CertQuest's in-game topic browser or install manually.

- **Repo**: https://github.com/WowWashington/CertQuest-Topics
- **Local path**: `/Users/automator/Downloads/CertQuest-Topics`
- **Parent project**: https://github.com/WowWashington/CertQuest
- **License**: MIT

---

## File Structure

```
CertQuest-Topics/
├── README.md                        # Overview, install instructions, contribution guide
├── CONTRIBUTING.md                  # Submission guidelines with schema rules
├── HowTo-CreateCommunityTopics.md  # LLM-friendly content generation guide
├── topics.json                      # Machine-readable index (consumed by CertQuest downloader)
├── STATE.md                         # THIS FILE - project state for session handoffs
│
├── comptia-security-plus/           # CompTIA Security+ (SY0-701) — PUBLISHED
│   ├── config.yaml
│   ├── intros.yaml
│   └── scenarios/
│       ├── domain_1.yaml            # 10 scenarios
│       ├── domain_2.yaml            # 10 scenarios
│       ├── domain_3.yaml            # 10 scenarios
│       ├── domain_4.yaml            # 10 scenarios
│       └── domain_5.yaml            # 10 scenarios
│
├── microsoft-ai-900/               # Azure AI Fundamentals
│   ├── config.yaml
│   ├── intros.yaml
│   └── scenarios/
│       ├── domain_1.yaml            # 12 scenarios
│       ├── domain_2.yaml            # 12 scenarios
│       ├── domain_3.yaml            # 12 scenarios
│       ├── domain_4.yaml            # 12 scenarios
│       └── domain_5.yaml            # 12 scenarios
│
├── microsoft-ab-900/               # Copilot & Agent Admin Fundamentals
│   ├── config.yaml
│   ├── intros.yaml
│   └── scenarios/
│       ├── domain_1.yaml            # 14 scenarios
│       ├── domain_2.yaml            # 13 scenarios
│       └── domain_3.yaml            # 13 scenarios
│
├── microsoft-ai-102/               # Azure AI Engineer Associate
│   ├── config.yaml
│   ├── intros.yaml
│   └── scenarios/
│       ├── domain_1.yaml            # 10 scenarios
│       ├── domain_2.yaml            # 10 scenarios
│       ├── domain_3.yaml            # 10 scenarios
│       ├── domain_4.yaml            # 10 scenarios
│       ├── domain_5.yaml            # 10 scenarios
│       └── domain_6.yaml            # 10 scenarios
│
├── aws-ai-practitioner/            # AWS Certified AI Practitioner (AIF-C01)
│   ├── config.yaml
│   ├── intros.yaml
│   └── scenarios/
│       ├── domain_1.yaml            # 10 scenarios
│       ├── domain_2.yaml            # 10 scenarios
│       ├── domain_3.yaml            # 10 scenarios
│       ├── domain_4.yaml            # 10 scenarios
│       └── domain_5.yaml            # 10 scenarios
│
└── google-ml-engineer/             # Google Cloud Professional ML Engineer
    ├── config.yaml
    ├── intros.yaml
    └── scenarios/
        ├── domain_1.yaml            # 8 scenarios
        ├── domain_2.yaml            # 9 scenarios
        ├── domain_3.yaml            # 9 scenarios
        ├── domain_4.yaml            # 9 scenarios
        ├── domain_5.yaml            # 8 scenarios
        └── domain_6.yaml            # 7 scenarios
```

---

## Topic Details

### 1. CompTIA Security+ (SY0-701) — PUBLISHED ✅
- **Folder**: `comptia-security-plus/`
- **Domains**: 5 | **Scenarios**: 50 | **Theme**: standard
- **Narrator**: "SECURITY MENTOR" | **Player**: "Candidate"
- **Status**: Live and verified

### 2. Microsoft AI-900 — Azure AI Fundamentals
- **Folder**: `microsoft-ai-900/`
- **Domains**: 5 | **Scenarios**: 60 | **Theme**: standard
- **Narrator**: "AI INSTRUCTOR" | **Player**: "Candidate"
- **Domains**:
  1. AI Workloads & Considerations (15–20%)
  2. Machine Learning on Azure (20–25%)
  3. Computer Vision on Azure (15–20%)
  4. NLP on Azure (15–20%)
  5. Generative AI on Azure (15–20%)
- **Prerequisites**: None
- **Follow-up**: AI-102 (Engineer), DP-100 (Data Scientist)

### 3. Microsoft AB-900 — Copilot & Agent Administration Fundamentals
- **Folder**: `microsoft-ab-900/`
- **Domains**: 3 | **Scenarios**: 40 | **Theme**: standard
- **Narrator**: "COPILOT MENTOR" | **Player**: "Administrator"
- **Domains**:
  1. Core Features & Objects of M365 Services (30–35%)
  2. Data Protection & Governance for M365/Copilot (35–40%)
  3. Basic Admin Tasks for Copilot & Agents (25–30%)
- **Prerequisites**: M365 familiarity recommended
- **Follow-up**: MS-102 (M365 Admin), MS-4007 (Copilot Enablement)

### 4. Microsoft AI-102 — Azure AI Engineer Associate
- **Folder**: `microsoft-ai-102/`
- **Domains**: 6 | **Scenarios**: 60 | **Theme**: standard
- **Narrator**: "AZURE AI LEAD" | **Player**: "Engineer"
- **Domains**:
  1. Plan & Manage Azure AI Solution (20–25%)
  2. Generative AI Solutions (15–20%)
  3. Agentic Solutions (5–10%)
  4. Computer Vision Solutions (10–15%)
  5. NLP Solutions (15–20%)
  6. Knowledge Mining & Info Extraction (15–20%)
- **Prerequisites**: AI-900 recommended
- **Follow-up**: AI-050 (Copilot dev), custom specializations

### 5. AWS AI Practitioner (AIF-C01)
- **Folder**: `aws-ai-practitioner/`
- **Domains**: 5 | **Scenarios**: 50 | **Theme**: standard
- **Narrator**: "AWS INSTRUCTOR" | **Player**: "Practitioner"
- **Domains**:
  1. Fundamentals of AI & ML (20%)
  2. Fundamentals of Generative AI (24%)
  3. Applications of Foundation Models (28%)
  4. Guidelines for Responsible AI (14%)
  5. Security, Compliance & Governance for AI (14%)
- **Prerequisites**: None
- **Follow-up**: AWS ML Specialty, AWS Solutions Architect

### 6. Google Cloud Professional ML Engineer
- **Folder**: `google-ml-engineer/`
- **Domains**: 6 | **Scenarios**: 50 | **Theme**: standard
- **Narrator**: "ML ARCHITECT" | **Player**: "Engineer"
- **Domains**:
  1. ML Problem Framing (12%)
  2. ML Solution Architecture (18%)
  3. Data Preparation & Processing (20%)
  4. ML Model Development (22%)
  5. ML Pipeline Automation & Orchestration (16%)
  6. ML Solution Monitoring & Maintenance (12%)
- **Prerequisites**: 3+ years industry experience, 1+ year GCP
- **Follow-up**: Professional Cloud Architect, Professional Data Engineer

---

## YAML Schema Reference

All content must follow the CertQuest YAML schema. See `comptia-security-plus/` as the gold-standard reference.

### config.yaml top-level keys (ONLY these 5):
- `certification` — id, name, full_name, organization
- `domains` — count, list (with id, name, short_name, themes)
- `presentation` — themes with display_name, game_title, subtitle, player_term, domain_term, narrator, victory_message
- `scoring` — scenarios_per_domain, xp_per_correct, hp_penalty_wrong, max_hp, starting_hp, titles
- `performance` — excellent, passing

### Scenario YAML format:
```yaml
domain: N
domain_name: "Domain Name"
scenarios:
  - id: unique_snake_case_id
    domain: N
    correct_index: 0-3
    xp_reward: 50
    hp_penalty: 20
    domain_reference: "Domain N: Topic - Subtopic"
    themes:
      standard:
        title: "SCENARIO TITLE IN CAPS"
        narrative: |
          Multi-paragraph scenario text...
        choices:
          - text: "Choice A"
          - text: "Choice B"
          - text: "Choice C"
          - text: "Choice D"
        success_text: |
          Why the correct answer is right...
        failure_texts:
          0: |    # Only indices for WRONG answers
            Why this wrong answer is wrong...
          2: |
            Why this wrong answer is wrong...
          3: |
            Why this wrong answer is wrong...
```

### FORBIDDEN fields in config.yaml:
description, version, files, logic, metadata, settings

---

## Current Status

**Last updated**: 2026-02-14
**State**: Building 5 new certification packs.
**Committed**: CompTIA Security+ (published and live)
**In progress**: AI-900, AB-900, AI-102, AWS AI Practitioner, Google ML Engineer

---

## How to Resume Work

1. Open a new chat
2. Say: *"Read `/Users/automator/Downloads/CertQuest-Topics/STATE.md` to understand the project. Do not review previous chat history."*
3. Describe what you want to work on next
4. Before ending the session, update this file: *"Update STATE.md with our progress and next steps."*
