# Pull Shark Lab — PR + автоматизация CI + авто‑удаление веток

Минимальный репозиторий для демонстрации стандартного PR‑флоу в GitHub:

- **CI на каждый push / PR** (`.github/workflows/ci.yml`).
- **Авто‑удаление ветки после merge PR** (`.github/workflows/delete-merged-branches.yml`).

Цель (побочный эффект): выполнить корректный PR‑процесс так, чтобы GitHub засчитал **Pull Shark**.

## Что именно засчитывается в Pull Shark

По данным обсуждений в GitHub Community, Pull Shark начисляется автору PR, когда **его PR смёржен** (closed без merge не считается). Уровни (x1/x2/x3/x4) зависят от количества смёрженных PR: **x1 — 2**, **x2 — 16**, **x3 — 128**, **x4 — 1024**.  

> Примечание: апдейт бейджа иногда происходит с задержкой.

## Быстрый сценарий: получить Pull Shark x1 (2 merge PR)

1) Создайте новый публичный репозиторий (или используйте этот).

2) Включите отображение достижений на профиле (если нужно):
   - `Settings → Public profile → Show Achievements on my profile → Update preferences`.

3) Сделайте **первую ветку** и изменение:

```bash
git checkout -b feature/pr-1
# например, измените README.md
git add README.md
git commit -m "docs: update readme (pr-1)"
git push -u origin feature/pr-1
```

4) Откройте Pull Request `feature/pr-1 → main` и смёржите его.
   - После merge workflow `Delete merged branches` удалит `feature/pr-1` автоматически.

5) Повторите для **второй ветки**:

```bash
git checkout -b feature/pr-2
# сделайте небольшое изменение
git add -A
git commit -m "chore: small change (pr-2)"
git push -u origin feature/pr-2
```

Откройте PR `feature/pr-2 → main`, смёржите. После второго merge Pull Shark x1 должен появиться в достижениях.

## Что именно делает авто‑удаление ветки

Workflow слушает событие `pull_request: closed` и, если `merged == true` и ветка не из форка, удаляет ref `heads/<branch>` через GitHub REST API.

Если вам не нужна Action‑автоматизация, у GitHub есть нативная настройка: **Automatically delete head branches**.

## Локальный запуск тестов

```bash
python -m unittest discover -s tests -p "test_*.py"
```

---

### Лицензия

MIT — © Ericlmorgan.com (Erik Lebedenko)
