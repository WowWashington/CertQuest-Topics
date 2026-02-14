# CertQuest Community Topics

Community-contributed certification study packs for [CertQuest](https://github.com/WowWashington/CertQuest).

## Available Topics

| Topic | Certification | Domains | Scenarios |
|-------|--------------|---------|-----------|
| `comptia-security-plus` | CompTIA Security+ (SY0-701) | 5 | 50 |
| `microsoft-ai-900` | Microsoft Azure AI Fundamentals (AI-900) | 5 | 60 |
| `microsoft-ab-900` | Microsoft 365 Copilot & Agent Admin (AB-900) | 3 | 40 |
| `microsoft-ai-102` | Microsoft Azure AI Engineer Associate (AI-102) | 6 | 60 |
| `aws-ai-practitioner` | AWS Certified AI Practitioner (AIF-C01) | 5 | 50 |
| `google-ml-engineer` | Google Cloud Professional ML Engineer | 6 | 50 |

## How to Install

### In-Game (Recommended)

1. Run CertQuest: `python main.py`
2. Select **[D] Download Community Topics**
3. Pick a topic from the list
4. It downloads and is immediately ready to play

### Manual

1. Download/clone this repo
2. Copy the certification folder (e.g., `comptia-security-plus/`) into your CertQuest `certifications/` directory
3. Run CertQuest — the new topic appears automatically

## How to Contribute

See [CONTRIBUTING.md](CONTRIBUTING.md) for details on submitting your own certification packs.

**Quick version:**
1. Fork this repo
2. Create a folder matching your certification ID (lowercase, hyphens)
3. Add `config.yaml` and `scenarios/domain_N.yaml` files following the [CertQuest template](https://github.com/WowWashington/CertQuest/tree/main/certifications/_template)
4. Update `topics.json` with your topic's metadata
5. Submit a pull request

## License

MIT — same as CertQuest
