# Codex Skills

This repository documents custom Codex skills.

## Skills

| Skill | Purpose | Status |
| --- | --- | --- |
| `zeiss-confocal-damage` | Process ZEISS/ZEN `.lsm` confocal microscopy folders for JC-1 and AO damage probe analysis, ratio-based representative image selection, panel rendering, and CSV summaries. | Active |

## Repository Structure

```text
codex-skills/
  README.md
  skills/
    zeiss-confocal-damage/
      SKILL.md
```

## Skill Maintenance Notes

- Keep each skill in `skills/<skill-name>/`.
- Keep the required `SKILL.md` concise and operational.
- Use lowercase letters, digits, and hyphens for skill names.
- Put deterministic processing code in `scripts/` when the skill is stored as a full working bundle.
- Put longer background material in `references/` only when needed.

## GitHub Setup

After creating the GitHub repository, run these commands from the local `codex-skills` folder:

```bash
git init
git add .
git commit -m "Document zeiss confocal damage skill"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/codex-skills.git
git push -u origin main
```

Replace `YOUR-USERNAME` with your GitHub username.
