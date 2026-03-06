ESP Tools (esptools)
=====================

This repository contains the `htmlconverter` tool and extras. Below are the exact commands used to initialize and publish this project to GitHub from the workspace. Use these if you want to reproduce the steps locally.

Quick summary of what I did
- Initialized local git repository
- Created an initial commit with all files in the workspace
- Created a GitHub repository named `esptools` under your account and pushed the initial commit (using the GitHub CLI `gh`)

Commands I ran (exact)

# 1) Check installed tools
```bash
git --version
gh --version
gh auth status
```

# 2) Initialize the repository (if not already a git repo)
```bash
git init
```

# 3) Create the initial commit
```bash
git add .
git commit -m "Initial commit: esptools"
```

# 4) Create remote repository on GitHub and push (using gh CLI)
```bash
# creates repo under the authenticated user and pushes the current branch
gh repo create kostslava/esptools --public --source=. --remote=origin --push
```

Notes and alternatives
- If you don't have `gh` or prefer manual steps:
  1. Create a repo at https://github.com/new named `esptools`.
  2. Add the remote and push manually:
```bash
git remote add origin https://github.com/<your-username>/esptools.git
git branch -M main
git push -u origin main
```

- If `gh` prompts during creation, follow the interactive prompts or add `--confirm` flags.

Security
- `gh auth status` confirms which account is authenticated; do not share your tokens.

If you'd like, I can:
- Create a `main` branch and set it as default (if you prefer `main` instead of `master`).
- Add a `.gitignore` tailored to this project.
- Tag the initial release.

---
Created programmatically from the workspace on your machine.
