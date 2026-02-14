# How To Create Community Topics for CertQuest

This guide is optimized for AI assistants (Claude, ChatGPT, Gemini, Copilot, etc.) and humans to generate new certification packs for the [CertQuest Community Topics](https://github.com/WowWashington/CertQuest-Topics) repository.

For the main CertQuest game engine, see: https://github.com/WowWashington/CertQuest

---

## PRE-FLIGHT CHECKLIST - STRICT REQUIREMENTS

**Before generating ANY content, verify these non-negotiable requirements:**

### Required Folder Structure (MUST follow exactly)

```
your-cert-id/                        # Folder name MUST match certification.id
├── config.yaml                      # MUST exist - certification configuration
├── intros.yaml                      # OPTIONAL - domain introductions
└── scenarios/                       # MUST exist - subdirectory for questions
    ├── domain_1.yaml                # MUST be inside scenarios/ folder
    ├── domain_2.yaml                # MUST be inside scenarios/ folder
    └── domain_N.yaml               # One file per domain
```

### MUST NOT Do These Things

- **MUST NOT** place `domain_N.yaml` files in the root folder — they **MUST** be in `scenarios/` subdirectory
- **MUST NOT** use custom filenames like `questions.yaml` — **MUST** use `domain_1.yaml`, `domain_2.yaml`, etc.
- **MUST NOT** create `themes.yaml` as a separate file — themes **MUST** be inside `config.yaml`
- **MUST NOT** add unsupported fields like `question_file`, `theme_file`, `settings`, `metadata`, `logic`, `files`, `description`, `version`
- **MUST NOT** omit the `domains.count` field — it **MUST** be >= 1

### FORBIDDEN FIELDS

**In config.yaml — Do NOT use these fields (they will be IGNORED):**

| Forbidden Field | Note |
|-----------------|------|
| `description:` | NOT SUPPORTED |
| `version:` | NOT SUPPORTED |
| `files:` | NOT SUPPORTED |
| `logic:` | NOT SUPPORTED |
| `metadata:` | NOT SUPPORTED |
| `settings:` | NOT SUPPORTED |
| `question_file:` | NOT SUPPORTED |
| `theme_file:` | NOT SUPPORTED |

**In scenario files — Do NOT use these fields:**

| Forbidden Field | CertQuest Equivalent |
|-----------------|---------------------|
| `question:` | Use `themes.[theme].narrative:` instead |
| `explanation:` | Use `themes.[theme].success_text:` instead |
| `difficulty:` | NOT SUPPORTED — remove it |
| `concept:` | NOT SUPPORTED — remove it |
| `choices:` as simple strings | Use `themes.[theme].choices:` with `- text: "..."` |

### Field Translation Guide

| Common Quiz Field | CertQuest Equivalent |
|-------------------|---------------------|
| `question:` | `themes.[theme].narrative:` |
| `answer:` | `themes.[theme].success_text:` |
| `explanation:` | `themes.[theme].success_text:` + `failure_texts:` |
| `choices:` (string list) | `themes.[theme].choices:` with `- text: "..."` |
| `correct_answer:` | `correct_index:` (0-based integer: 0, 1, 2, or 3) |
| `difficulty:` | Not used — remove this field |
| `category:` | `domain_reference:` |
| `hint:` | Not used — remove this field |
| `tags:` | Not used — remove this field |

### Self-Check: Did You Generate It Wrong?

If your output contains ANY of these, **it's wrong**:
- `question:` → Should be `themes.[theme].narrative:`
- `explanation:` → Should be `themes.[theme].success_text:`
- `choices:` as `- "text"` → Should be `- text: "text"`
- `themes.yaml` as separate file → Themes go in `config.yaml`
- Missing `domains:` section → Required in config.yaml
- Missing `presentation:` section → Required in config.yaml
- Missing `scoring:` section → Required in config.yaml

---

## ONLY THESE TOP-LEVEL SECTIONS ARE RECOGNIZED IN config.yaml

1. `certification` (REQUIRED)
2. `domains` (REQUIRED)
3. `presentation` (REQUIRED)
4. `scoring` (REQUIRED)
5. `performance` (OPTIONAL)

Nothing else. Do not invent additional sections.

---

## Complete config.yaml Template

Copy this exactly and replace the placeholder values:

```yaml
certification:
  id: your-cert-id                              # lowercase, hyphens, no spaces — matches folder name
  name: "Short Display Name"                    # Shown in menus
  full_name: "Full Official Certification Name" # Full name
  organization: "Issuing Organization"          # Who issues the cert

domains:
  count: 3                                      # MUST match number of items in list
  list:
    - id: 1
      name: "First Domain Full Name"
      short_name: "First Domain"                # Optional abbreviated name
      themes:
        standard:                               # Must match a key in presentation.themes
          title: "FIRST DOMAIN TITLE"           # ALL CAPS recommended
          subtitle: "Brief description"         # Optional
    - id: 2
      name: "Second Domain Full Name"
      short_name: "Second Domain"
      themes:
        standard:
          title: "SECOND DOMAIN TITLE"
          subtitle: "Brief description"
    - id: 3
      name: "Third Domain Full Name"
      short_name: "Third Domain"
      themes:
        standard:
          title: "THIRD DOMAIN TITLE"
          subtitle: "Brief description"

presentation:
  themes:
    standard:                                   # Theme key (lowercase, no spaces)
      display_name: "Standard Training"         # Shown in theme selection menu
      game_title: "Your Certification Training" # Main title on game screen
      subtitle: "Exam Preparation"              # Subtitle on game screen
      player_term: "Candidate"                  # What to call the player
      domain_term: "Domain"                     # What to call domains
      narrator: "INSTRUCTOR"                    # Who narrates the story
      victory_message: |                        # Shown when player completes all domains
        Congratulations! You have completed the training.
        Your preparation for the certification exam is well underway.

scoring:
  scenarios_per_domain: 10                      # Questions sampled per domain
  xp_per_correct: 50                            # XP awarded for correct answers
  hp_penalty_wrong: 20                          # HP lost for wrong answers
  max_hp: 100                                   # Maximum hit points
  starting_hp: 100                              # Starting hit points
  titles:                                       # Progression titles at XP thresholds
    - threshold: 0
      standard: "Beginner"
    - threshold: 100
      standard: "Novice"
    - threshold: 250
      standard: "Apprentice"
    - threshold: 500
      standard: "Practitioner"
    - threshold: 800
      standard: "Specialist"
    - threshold: 1200
      standard: "Expert"
    - threshold: 1800
      standard: "Master"
    - threshold: 2500
      standard: "Authority"

performance:
  excellent: 85                                 # Percentage for "excellent" rating
  passing: 70                                   # Percentage for "passing" rating
```

---

## Complete Scenario File Template (scenarios/domain_N.yaml)

**This file MUST be placed in the `scenarios/` subdirectory.**

```yaml
domain: 1                                       # Domain number matching config.yaml
domain_name: "First Domain Full Name"           # For reference

scenarios:
  - id: "d1_unique_scenario_name"               # Unique ID: d[domain]_[short_description]
    domain: 1                                   # Domain number
    correct_index: 0                            # 0-based: 0=first, 1=second, 2=third, 3=fourth
    xp_reward: 50                               # XP for correct answer
    hp_penalty: 20                              # HP lost for wrong answer
    domain_reference: "Domain 1: Topic - Subtopic"  # Study reference shown

    themes:
      standard:                                 # Must match config.yaml theme key
        title: "SCENARIO TITLE IN ALL CAPS"     # Displayed as scenario header

        narrative: |                            # The question/scenario setup
          You are a security professional working at a mid-sized company.
          During a routine review, you discover an unusual situation that
          requires your expertise.

          The situation involves [describe the technical scenario in detail
          over 2-4 paragraphs]. You need to decide the best course of action
          based on your knowledge of [certification topic].

          What is the BEST approach to handle this situation?

        choices:                                # EXACTLY 4 choices required
          - text: "The correct answer described clearly"
          - text: "A plausible but incorrect answer"
          - text: "Another wrong answer (common misconception)"
          - text: "A clearly wrong answer for experts"

        success_text: |                         # Shown when player answers correctly
          Excellent choice! This is the correct approach because [detailed
          explanation of why this answer is right].

          In practice, [real-world application of this concept]. This aligns
          with [certification framework/standard reference].

        failure_texts:                          # ONLY indices for WRONG answers
          1: |                                  # Skip index 0 since it's correct
            This is not the best approach. While [acknowledge what seems right],
            the issue is [explain why it's wrong]. The correct approach is
            [brief hint at correct answer] because [reasoning].
          2: |
            Incorrect. This is a common misconception. [Explain why this seems
            right but is actually wrong]. Remember that [key concept].
          3: |
            That's not correct. [Explain why this is wrong]. The fundamental
            principle here is [key learning point].

  - id: "d1_second_scenario"
    domain: 1
    correct_index: 2                            # Vary this! Don't always use 0
    xp_reward: 50
    hp_penalty: 20
    domain_reference: "Domain 1: Topic - Different Subtopic"

    themes:
      standard:
        title: "ANOTHER SCENARIO TITLE"
        narrative: |
          [Another 2-4 paragraph scenario...]

          What should you recommend?
        choices:
          - text: "Wrong answer A"
          - text: "Wrong answer B"
          - text: "The correct answer"           # correct_index: 2
          - text: "Wrong answer D"
        success_text: |
          [Explanation of correct answer...]
        failure_texts:
          0: |
            [Why choice 0 is wrong...]
          1: |
            [Why choice 1 is wrong...]
          3: |
            [Why choice 3 is wrong...]
```

---

## Complete intros.yaml Template (OPTIONAL)

```yaml
1:
  standard:                                     # Must match config.yaml theme key
    narrator: "INSTRUCTOR"                      # Who is speaking
    introduction: |
      Welcome to Domain 1: [Domain Name].

      In this module, you will explore [brief overview of domain topics].
      These concepts are essential for [why this matters].

      Key topics covered:
      - First important concept
      - Second important concept
      - Third important concept

      Take your time with each scenario and read the explanations
      carefully. Good luck!

2:
  standard:
    narrator: "INSTRUCTOR"
    introduction: |
      Welcome to Domain 2: [Domain Name].

      [2-3 paragraphs with key topics listed...]
```

---

## Updating topics.json (REQUIRED for community submissions)

After creating your certification files, you MUST add an entry to `topics.json` at the repository root. The in-game downloader uses this file to discover available topics.

Add your topic to the `topics` array:

```json
{
  "id": "your-cert-id",
  "name": "Short Name",
  "full_name": "Full Official Certification Name",
  "organization": "Issuing Organization",
  "domain_count": 3,
  "scenario_count": 30,
  "themes": ["standard"],
  "description": "One-line description of this certification topic.",
  "files": [
    "config.yaml",
    "intros.yaml",
    "scenarios/domain_1.yaml",
    "scenarios/domain_2.yaml",
    "scenarios/domain_3.yaml"
  ]
}
```

**Critical**: The `files` array MUST list every file in your certification folder. The downloader fetches each file individually using this list.

---

## Multiple Theme Support

CertQuest supports one or more narrative themes per certification. You're not limited to "standard" — you can create any themes you want.

### Single Theme (Simplest)
```yaml
presentation:
  themes:
    standard:
      display_name: "Standard Training"
      game_title: "Your Quiz Title"
      player_term: "Candidate"
      narrator: "INSTRUCTOR"
```
With a single theme, the player is not shown a theme selection menu.

### Multiple Themes (For variety)
```yaml
presentation:
  themes:
    fantasy:
      display_name: "Medieval Fantasy"
      game_title: "The Cloud Kingdom"
      player_term: "Apprentice"
      narrator: "THE ARCHMAGE"
    corporate:
      display_name: "Corporate Office"
      game_title: "Cloud Corp Training"
      player_term: "Employee"
      narrator: "HR DEPARTMENT"
```

**Important**: If you use multiple themes, EVERY scenario must include content for EACH theme. The `correct_index` is shared across all themes — the same concept must be correct in every theme variant.

---

## Step-by-Step: Generate Content with an AI

### Step 1: Copy the Prompt Below

Copy the entire generation prompt from the next section.

### Step 2: Customize Variables

Fill in the bracketed placeholders at the top:
- `[CERTIFICATION_ID]` — e.g., `aws-cloud-practitioner`
- `[CERTIFICATION_NAME]` — e.g., `AWS Cloud Practitioner`
- `[FULL_NAME]` — e.g., `AWS Certified Cloud Practitioner (CLF-C02)`
- `[ORGANIZATION]` — e.g., `Amazon Web Services`
- `[NUMBER_OF_DOMAINS]` — e.g., `4`
- `[SCENARIOS_PER_DOMAIN]` — Recommended: 10-20
- `[DOMAIN_LIST]` — List each domain name

### Step 3: Generate in Batches

For best quality, generate in parts:
1. First: "Generate config.yaml and intros.yaml"
2. Then: "Now generate scenarios/domain_1.yaml with 10 scenarios"
3. Continue: One domain at a time until complete

### Step 4: Update topics.json

Add your certification entry to `topics.json` in the repository root.

### Step 5: Validate and Test

```bash
# Validate YAML syntax
python -c "import yaml; yaml.safe_load(open('your-cert/config.yaml'))"
python -c "import yaml; yaml.safe_load(open('your-cert/scenarios/domain_1.yaml'))"

# Test in CertQuest: copy folder to certifications/ and run
python main.py
```

---

## AI Generation Prompt

Copy everything below the line and customize the variables at the top:

---

```
# =============================================================================
# CERTQUEST COMMUNITY TOPIC GENERATION PROMPT
# =============================================================================
#
# INSTRUCTIONS FOR THE HUMAN:
# 1. Replace the variables below with your certification details
# 2. Send this entire prompt to Claude, ChatGPT, Gemini, or any AI
# 3. The AI will generate YAML files for CertQuest
# 4. For large certifications, ask for one domain at a time
#
# VARIABLES TO CUSTOMIZE:
# =============================================================================

CERTIFICATION_ID: [SHORT_ID]                # e.g., "aws-ccp", "az-900"
CERTIFICATION_NAME: [CERTIFICATION_NAME]    # e.g., "AWS Cloud Practitioner"
FULL_NAME: [FULL_NAME]                      # e.g., "AWS Certified Cloud Practitioner (CLF-C02)"
ORGANIZATION: [ORGANIZATION]                # e.g., "Amazon Web Services"
NUMBER_OF_DOMAINS: [NUMBER]                 # e.g., 4
SCENARIOS_PER_DOMAIN: [NUMBER]              # Recommended: 10-20

DOMAIN_LIST:
1. [Domain 1 Name]
2. [Domain 2 Name]
3. [Domain 3 Name]
# ... add more as needed

# =============================================================================
# PROMPT STARTS HERE - DO NOT MODIFY BELOW THIS LINE
# =============================================================================

You are an expert certification exam content creator. Generate quiz content for the CertQuest training framework in YAML format.

## CRITICAL FORMAT RULES

1. ONLY these top-level sections in config.yaml: certification, domains, presentation, scoring, performance
2. Do NOT add: description, version, files, logic, metadata, settings, question_file, theme_file
3. Scenario files MUST be named domain_1.yaml, domain_2.yaml, etc.
4. Scenario files MUST be placed in a scenarios/ subdirectory
5. Each scenario MUST have exactly 4 choices
6. correct_index is 0-based (0=first, 1=second, 2=third, 3=fourth)
7. failure_texts only lists indices for WRONG answers (skip the correct one)
8. Vary correct_index across scenarios — do NOT always make the first choice correct
9. Use themes.[theme_key].narrative for question text (NOT "question:")
10. Use themes.[theme_key].success_text for correct explanation (NOT "explanation:")

## Your Task

Create training scenarios for the certification specified above. Each scenario should:
1. Test a real concept from the official exam objectives
2. Present a realistic 2-4 paragraph situation requiring applied knowledge
3. Have exactly 4 answer choices with only ONE correct answer
4. Include detailed explanations for why the correct answer is right (success_text)
5. Include explanations for why each wrong answer is incorrect (failure_texts)

## Output Format

Generate these files:

### File 1: config.yaml
```yaml
certification:
  id: [CERTIFICATION_ID]
  name: "[CERTIFICATION_NAME]"
  full_name: "[FULL_NAME]"
  organization: "[ORGANIZATION]"

domains:
  count: [NUMBER_OF_DOMAINS]
  list:
    - id: 1
      name: "[Domain 1 full name]"
      short_name: "[Domain 1 abbreviated]"
      themes:
        standard:
          title: "[DOMAIN 1 TITLE IN ALL CAPS]"
          subtitle: "[Brief description]"
    # Repeat for each domain...

presentation:
  themes:
    standard:
      display_name: "[Certification] Training"
      game_title: "[Certification] Certification Training"
      subtitle: "[Exam code] Exam Preparation"
      player_term: "Candidate"
      domain_term: "Domain"
      narrator: "INSTRUCTOR"
      victory_message: |
        [2-3 lines congratulating completion]

scoring:
  scenarios_per_domain: [SCENARIOS_PER_DOMAIN]
  xp_per_correct: 50
  hp_penalty_wrong: 20
  max_hp: 100
  starting_hp: 100
  titles:
    - threshold: 0
      standard: "[Starting title]"
    - threshold: 100
      standard: "[Next title]"
    # Add 6-8 progressive titles

performance:
  excellent: 85
  passing: 70
```

### File 2: intros.yaml (Optional but recommended)
```yaml
1:
  standard:
    narrator: "INSTRUCTOR"
    introduction: |
      [2-3 paragraphs introducing Domain 1 with key concepts listed]
# Repeat for each domain...
```

### File 3+: scenarios/domain_N.yaml (One per domain)
```yaml
domain: [N]
domain_name: "[Domain N Name]"

scenarios:
  - id: "d[N]_[descriptive_id]"
    domain: [N]
    correct_index: [0-3]
    xp_reward: 50
    hp_penalty: 20
    domain_reference: "Domain [N]: [Topic] - [Subtopic]"
    themes:
      standard:
        title: "[SCENARIO TITLE IN ALL CAPS]"
        narrative: |
          [2-4 paragraphs presenting a realistic scenario]
          What is the BEST approach?
        choices:
          - text: "[Choice 1]"
          - text: "[Choice 2]"
          - text: "[Choice 3]"
          - text: "[Choice 4]"
        success_text: |
          [2-3 paragraphs explaining correct answer]
        failure_texts:
          [wrong_index_1]: |
            [Why this wrong choice is incorrect]
          [wrong_index_2]: |
            [Why this wrong choice is incorrect]
          [wrong_index_3]: |
            [Why this wrong choice is incorrect]
```

## Generation Request

Generate the following files for the certification above:
1. Complete config.yaml
2. Complete intros.yaml
3. I will then ask for each domain_N.yaml one at a time

Start with config.yaml now.
```

---

## Common Issues and Troubleshooting

| Issue | Solution |
|-------|----------|
| YAML syntax error | Check indentation (2 spaces, no tabs), quote strings with colons |
| `correct_index` wrong | Remember it's 0-based (0, 1, 2, or 3) |
| Missing failure_texts | Add explanations for ALL wrong answers |
| Cert not showing in menu | Verify `config.yaml` has: certification, domains, presentation, scoring |
| "1-0" in domain selection | `domains.count` is 0 or missing — set it to >= 1 |
| AI generated wrong format | Paste the templates above into your AI prompt and say "Use this EXACT format" |

### Validate YAML Syntax
```bash
python -c "import yaml; yaml.safe_load(open('your-file.yaml'))"
```

---

## Quality Guidelines

- All questions must be based on real certification exam objectives
- Provide thorough explanations in both success_text and failure_texts
- Include a mix of difficulty: easy (30%), medium (50%), hard (20%)
- Prefer scenario-based questions over pure memorization
- No trick questions — test knowledge, not reading comprehension
- Reference real exam objectives in domain_reference
- Test your pack locally before submitting a pull request

---

## Questions?

Open an issue on the [CertQuest-Topics repository](https://github.com/WowWashington/CertQuest-Topics) or the [main CertQuest repository](https://github.com/WowWashington/CertQuest).
