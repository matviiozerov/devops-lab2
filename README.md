# devops-lab2

Лабораторна робота №2 з дисципліни «Основи DevOps»: розширений конвеєр CI/CD у GitHub Actions.

| Workflow | Що робить |
|---|---|
| `production-pipeline.yml` | test → build (образ у ghcr.io) → deploy-staging → deploy-production (лише main, з затвердженням) |
| `matrix.yml` | тести на 3 ОС × 3 версії Node.js без Windows + Node 21 (8 завдань) |
| `deploy-template.yml` | reusable workflow (`workflow_call`) з inputs `environment`, `image-tag` і секретом `DEPLOY_TOKEN` |
| `call-deploy.yml` | ручний виклик reusable workflow |
| `conditional.yml` | завдання backend/frontend запускаються лише за змін у відповідних каталогах |
