# Source Verification Register

**Last checked:** 2026-12-11

This register separates repository identity from the geographic origin of its maintainer. A public GitHub organization or repository name alone is not proof of developer nationality or residence.

| Source | Public repository owner | Provenance status | Evidence / note | Decision |
|---|---|---|---|---|
| [anthropics/skills](https://github.com/anthropics/skills) | Anthropic | Organization identity established; geographic eligibility review pending | Official Anthropic GitHub organization and first-party skills repository | Conditional pending explicit origin evidence |
| [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) | Vercel Labs | Organization identity established; geographic eligibility review pending | Official Vercel Labs GitHub collection | Conditional pending explicit origin evidence |
| [MengTo/Skills](https://github.com/MengTo/Skills) | MengTo | Unverified | Individual maintainer; do not infer origin from profile name or language | Unverified; hold |
| [obra/superpowers](https://github.com/obra/superpowers) | obra | Unverified | Individual / maintainer identity requires first-party corroboration | Unverified; hold |

## Verification standard

Acceptable evidence may include:
- Official organization "About" or legal / headquarters page
- Maintainer's own public professional biography
- Official company or institution profile
- Consistent first-party statements identifying the organization or developer's base

Insufficient evidence:
- Name, surname, language, or timezone
- A third-party list with no primary evidence
- Repository popularity or GitHub stars
- Assumptions based on the source's apparent audience

## Exclusion handling

If first-party evidence identifies a source as based in mainland China, mark it **Rejected — excluded by project scope**. If evidence is inconclusive, retain **Unverified** and do not copy, install, or recommend its skill as an approved source.
