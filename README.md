# ♠ NoCap-Lab

> No cap. Just carry.

<img src="./public/Repo Card.png" alt="NoCap Lab repo card with the No Cap Lab wordmark and the tagline No cap, just carry." width="720">

Organization profile and index for local-first AI, practical tools, and automation experiments.

## Structure

```text
.
├── profile/      # public organization profile
├── public/       # public profile assets
└── README.md     # organization index
```

## Projects

<!-- repo-list:start -->

| Repo | Purpose | Visibility |
| :--- | :--- | :--- |
| [.github](https://github.com/NoCap-Lab/.github) | Organization profile, shared community health files, and automation. | Public |
| [devkit](https://github.com/NoCap-Lab/devkit) | A lightweight, portable command-line toolkit for everyday development workflows. | Public |
| [mystreamtv](https://github.com/NoCap-Lab/mystreamtv) | TypeScript-based streaming project. | Public |
| [wesai-local](https://github.com/NoCap-Lab/wesai-local) | WesAI local AI lab, runtime configuration, experiments, and portable setup documentation. | Private |

<!-- repo-list:end -->

## Rules

- Keep experiments private while they are still being explored.
- Document setup, recovery, and known limitations.
- Review changes before publishing a project publicly.
- Keep large binaries and model weights out of normal Git history.

Repository lists are refreshed by [the update workflow](./.github/workflows/update-repo-lists.yml). Configure an `ORG_REPO_TOKEN` repository secret with read access to the organization repositories so private projects remain included.

## Setup

```powershell
git clone https://github.com/NoCap-Lab/wesai-local.git
```

## Notes

NoCap Lab is intentionally small and practical. Projects are built to be useful, portable, and honest about their limits.
