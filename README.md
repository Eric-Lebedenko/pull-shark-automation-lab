# pull-shark-automation-lab

[![CI](https://github.com/Eric-Lebedenko/pull-shark-automation-lab/actions/workflows/ci.yml/badge.svg)](https://github.com/Eric-Lebedenko/pull-shark-automation-lab/actions/workflows/ci.yml)
[![Delete merged branches](https://github.com/Eric-Lebedenko/pull-shark-automation-lab/actions/workflows/delete-merged-branches.yml/badge.svg)](https://github.com/Eric-Lebedenko/pull-shark-automation-lab/actions/workflows/delete-merged-branches.yml)
[![Publish GHCR](https://github.com/Eric-Lebedenko/pull-shark-automation-lab/actions/workflows/publish-ghcr.yml/badge.svg)](https://github.com/Eric-Lebedenko/pull-shark-automation-lab/actions/workflows/publish-ghcr.yml)

Minimal GitHub Actions lab repo:
- CI on `push` and `pull_request`
- Auto-delete merged PR branches
- (Optional) Publish a package (Docker image) to GitHub Packages (GHCR) on Release

**Language:** [English](#english) | [Русский](#русский)

---

## English

### Navigation
- [Overview](#overview)
- [Key Features](#key-features)
- [Workflows](#workflows)
  - [CI on Push/PR](#ci-on-pushpr)
  - [Delete Branch After Merge](#delete-branch-after-merge)
  - [Publish Package to GHCR (Optional)](#publish-package-to-ghcr-optional)
- [Quick Start](#quick-start)
- [How to Earn the Pull Shark Badge](#how-to-earn-the-pull-shark-badge)
- [Release](#release)
- [Packages (GHCR)](#packages-ghcr)
- [Recommended Topics (20)](#recommended-topics-20)
- [Settings Checklist](#settings-checklist)
- [Troubleshooting](#troubleshooting)
- [License](#license)
- [Attribution](#attribution)

### Overview
This repository is a small, practical demo of common GitHub automations:
1) Run CI checks for every push/PR  
2) Automatically clean up merged feature branches  
3) Optionally publish a package to GitHub Packages on every Release

### Key Features
- **CI** triggered by `push` and `pull_request`
- **Branch hygiene**: merged PR branches are deleted automatically
- **Release-driven publishing (optional)**: publish a Docker image to GHCR
- **Small footprint**: easy to copy and reuse in other repos

### Workflows

#### CI on Push/PR
**File:** `.github/workflows/ci.yml`  
**Triggers:** `push`, `pull_request`

Typical responsibilities:
- install dependencies (if any)
- run lint/test steps
- provide fast feedback on every change

#### Delete Branch After Merge
**File:** `.github/workflows/delete-merged-branches.yml`  
**Trigger:** `pull_request` (type: `closed`)

Behavior:
- If a PR is **merged**, the workflow deletes the PR’s head branch
- It does **not** delete branches from forks (permissions/security constraints)

#### Publish Package to GHCR (Optional)
**File:** `.github/workflows/publish-ghcr.yml`  
**Triggers:** `release.published`, manual `workflow_dispatch`

Publishes a Docker image to GHCR:
- `ghcr.io/<owner>/<repo>:latest`
- `ghcr.io/<owner>/<repo>:<release-tag>`

If you do not need packages, remove this workflow.

### Quick Start

#### Clone
```bash
git clone https://github.com/Eric-Lebedenko/pull-shark-automation-lab.git
cd pull-shark-automation-lab
```

#### Push your local content (common cases)
If the remote `main` already contains files (README/LICENSE created on GitHub), use:
```bash
git pull --rebase origin main
git push -u origin main
```

If you want to overwrite remote contents (template repo only):
```bash
git push -u origin main --force-with-lease
```

### How to Earn the Pull Shark Badge
Pull Shark requires that **your pull requests are merged**. Practical approach:

#### PR #1
```bash
git checkout -b feature/pr-1
echo "PR #1 change" >> README.md
git add README.md
git commit -m "docs: PR #1 change"
git push -u origin feature/pr-1
```
Create a PR: `feature/pr-1 -> main`, then **merge** it.

#### PR #2
```bash
git checkout -b feature/pr-2
echo "PR #2 change" >> README.md
git add README.md
git commit -m "docs: PR #2 change"
git push -u origin feature/pr-2
```
Create a PR: `feature/pr-2 -> main`, then **merge** it.

After merging, the delete-branch workflow should remove `feature/pr-*`.

### Release
**Option A (GitHub UI):**  
Repo → **Releases** → **Draft a new release**  
- Tag: `v0.1.0` (example)  
- Target: `main`  
- Publish Release  

**Option B (CLI tags):**
```bash
git tag v0.1.0
git push origin v0.1.0
```

### Packages (GHCR)
If you enabled `publish-ghcr.yml` and have a `Dockerfile`, then publishing a Release will:
- build the image
- push it to `ghcr.io/Eric-Lebedenko/pull-shark-automation-lab`

You will then see a published entry under **Packages** for the repository.

### Recommended Topics (20)
Copy-paste these into **About → Topics**:

`github-actions`, `ci`, `continuous-integration`, `devops`, `automation`, `workflow`, `yaml`, `git`, `pull-request`, `pull-requests`, `branching`, `branch-management`, `branch-cleanup`, `delete-branches`, `repository-template`, `starter-template`, `achievement`, `pull-shark`, `github-packages`, `ghcr`

### Settings Checklist
To avoid permission issues in Actions:

1) **Settings → Actions → General → Workflow permissions**
   - set to **Read and write permissions**

2) If branch deletion fails:
   - check **branch protection rules**
   - ensure PR branch belongs to the same repo (not a fork)

### Troubleshooting

#### Push rejected: `main -> main (fetch first)`
Remote has commits you don’t have locally:
```bash
git pull --rebase origin main
git push -u origin main
```

#### “unmerged files” / conflicts (e.g., `U LICENSE`)
Abort the incomplete operation:
```bash
git rebase --abort || true
git merge --abort || true
```
Then retry:
```bash
git pull --rebase origin main
git push -u origin main
```

#### Branch was not deleted after merge
Common causes:
- PR came from a fork
- token permissions are read-only (see Settings Checklist)
- branch protection prevents deletion

### License
See `LICENSE`.

### Attribution
Project/demo rights: **Ericlmorgan.com (Erik Lebedenko)**  
LinkedIn: https://www.linkedin.com/in/eric-lebedenko/

---

## Русский

### Навигация
- [Обзор](#обзор)
- [Ключевые возможности](#ключевые-возможности)
- [Workflow’ы](#workflowы)
  - [CI на Push/PR](#ci-на-pushpr)
  - [Удаление ветки после merge](#удаление-ветки-после-merge)
  - [Публикация пакета в GHCR (опционально)](#публикация-пакета-в-ghcr-опционально)
- [Быстрый старт](#быстрый-старт)
- [Как получить Pull Shark](#как-получить-pull-shark)
- [Release](#release-1)
- [Packages (GHCR)](#packages-ghcr-1)
- [Рекомендуемые Topics (20)](#рекомендуемые-topics-20)
- [Чек-лист настроек](#чек-лист-настроек)
- [Проблемы и решения](#проблемы-и-решения)
- [Лицензия](#лицензия)
- [Атрибуция](#атрибуция)

### Обзор
Этот репозиторий — минимальная лабораторка по GitHub Actions:
1) CI проверки на каждый `push` и `pull_request`  
2) Автоматическое удаление веток после merge PR  
3) Опционально — публикация пакета (Docker image) в GitHub Packages (GHCR) на каждый Release

### Ключевые возможности
- **CI** запускается на `push` и `pull_request`
- **Порядок в ветках**: ветки удаляются автоматически после merge
- **Публикация по релизу (опционально)**: Docker image в GHCR
- **Минимальный размер**: удобно копировать и переносить в другие проекты

### Workflow’ы

#### CI на Push/PR
**Файл:** `.github/workflows/ci.yml`  
**Триггеры:** `push`, `pull_request`

#### Удаление ветки после merge
**Файл:** `.github/workflows/delete-merged-branches.yml`  
**Триггер:** `pull_request` (тип: `closed`)

Логика:
- Если PR **merged**, workflow удаляет head-ветку PR
- Ветки из форков не удаляются (ограничения прав/безопасность)

#### Публикация пакета в GHCR (опционально)
**Файл:** `.github/workflows/publish-ghcr.yml`  
**Триггеры:** `release.published`, ручной `workflow_dispatch`

Публикует Docker image в GHCR:
- `ghcr.io/<owner>/<repo>:latest`
- `ghcr.io/<owner>/<repo>:<tag релиза>`

Если Packages не нужны — удали этот workflow.

### Быстрый старт

#### Клонирование
```bash
git clone https://github.com/Eric-Lebedenko/pull-shark-automation-lab.git
cd pull-shark-automation-lab
```

#### Если GitHub уже создал README/LICENSE и push отклонён
```bash
git pull --rebase origin main
git push -u origin main
```

#### Если нужно перезаписать содержимое удалённой ветки (только если репа “пустая/шаблонная”)
```bash
git push -u origin main --force-with-lease
```

### Как получить Pull Shark
Pull Shark засчитывается, когда **твои PR смёржены**. Практичный вариант:

#### PR #1
```bash
git checkout -b feature/pr-1
echo "PR #1 change" >> README.md
git add README.md
git commit -m "docs: PR #1 change"
git push -u origin feature/pr-1
```
Создай PR `feature/pr-1 -> main` и сделай **Merge**.

#### PR #2
```bash
git checkout -b feature/pr-2
echo "PR #2 change" >> README.md
git add README.md
git commit -m "docs: PR #2 change"
git push -u origin feature/pr-2
```
Создай PR `feature/pr-2 -> main` и сделай **Merge**.

После merge workflow по удалению веток должен удалить `feature/pr-*`.

### Release
**Через UI GitHub:**  
Repo → **Releases** → **Draft a new release**  
- Tag: `v0.1.0` (пример)  
- Target: `main`  
- Publish Release  

**Через git tags:**
```bash
git tag v0.1.0
git push origin v0.1.0
```

### Packages (GHCR)
Если включён `publish-ghcr.yml` и в репозитории есть `Dockerfile`, то при публикации Release:
- собирается image
- пушится в `ghcr.io/Eric-Lebedenko/pull-shark-automation-lab`
- в репозитории появляется запись в **Packages**

### Рекомендуемые Topics (20)
Вставь в **About → Topics**:

`github-actions`, `ci`, `continuous-integration`, `devops`, `automation`, `workflow`, `yaml`, `git`, `pull-request`, `pull-requests`, `branching`, `branch-management`, `branch-cleanup`, `delete-branches`, `repository-template`, `starter-template`, `achievement`, `pull-shark`, `github-packages`, `ghcr`

### Чек-лист настроек
1) **Settings → Actions → General → Workflow permissions**
   - выбери **Read and write permissions**

2) Если не удаляются ветки после merge:
   - проверь branch protection rules
   - проверь, что PR не из форка

### Проблемы и решения

#### `main -> main (fetch first)`
```bash
git pull --rebase origin main
git push -u origin main
```

#### “unmerged files” / конфликт (например, `U LICENSE`)
Отмени незавершённую операцию:
```bash
git rebase --abort || true
git merge --abort || true
```
И повтори:
```bash
git pull --rebase origin main
git push -u origin main
```

#### Ветка не удалилась после merge
Частые причины:
- PR из форка
- нет прав на запись у workflow token (см. чек-лист настроек)
- branch protection запрещает удаление

### Лицензия
См. `LICENSE`.

### Атрибуция
Права на проект/демо принадлежат **Ericlmorgan.com (Erik Lebedenko)**  
LinkedIn: https://www.linkedin.com/in/eric-lebedenko/
