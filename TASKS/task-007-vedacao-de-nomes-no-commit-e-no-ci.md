# 🧩 Task 007 — Vedação de nomes no commit e no CI

- Status: in-progress
- Type: chore
- Assignee: sidartaveloso

## Description

Adota o padrão Vedação de nomes do @devix-tecnologia/padroes: conferência no pre-commit, no commit-msg e no CI, com a lista fora do repositório.

## Tasks

- [x] `@devix-tecnologia/padroes` e `lefthook` como dependências de desenvolvimento
- [x] `lefthook.yml`: conferência no pre-commit e no commit-msg
- [x] Workflow Verificar, e a mesma conferência antes de publicar
- [x] `eslint-report.json` fora do repositório: era relatório gerado, com caminhos da máquina
- [ ] Segredo `NOMES_VEDADOS` no repositório; sem ele, o CI pula a conferência e diz o motivo

## Notes

- Provado com um nome de mentira: o arquivo e a mensagem são recusados.
