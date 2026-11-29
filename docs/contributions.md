# Contribution & Branching Workflow Guide

This guide defines the branching, synchronization, and Pull Request (PR) standards for `petclinic-maintenance`.

## 1. Branch Naming Convention

Do not commit directly to `main`. Create a descriptive branch from the latest `main` using the following prefixes:

| Prefix | Purpose | Example |
|---|---|---|
| `feature/` | New documentation, features, or task deliverables | `feature/nabilah-task2` |
| `fix/` | Bug fixes, broken links, or build configuration repairs | `fix/gradle-wrapper-permissions` |
| `docs/` | Standalone documentation updates | `docs/database-schema` |

## 2. Standard Development & Sync Workflow

Before starting new work or opening a PR, sync your local repository with `origin/main` to prevent merge conflicts:

1. **Pull the latest `main` branch:**
   ```bash
   git checkout main
   git pull origin main