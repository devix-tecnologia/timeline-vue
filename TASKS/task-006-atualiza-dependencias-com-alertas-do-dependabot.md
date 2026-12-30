# 🧩 Task 006 — Atualiza dependências com alertas do Dependabot

- Status: in-review
- Type: chore
- Assignee: sidartaveloso

## Description

Atualiza vite e happy-dom, move `@chromatic-com/storybook` para `devDependencies` e revisa as dependências transitivas com alerta aberto.

## Tasks

- [x] `vite` para `^8.3.7`, `happy-dom` para `^21.0.4` e `taskin` para `^5.3.2`
- [x] `@chromatic-com/storybook` em `devDependencies`: `ws` e `semver` deixam de chegar a quem instala o pacote
- [x] `overrides` para `body-parser`, `glob`, `minimatch` e `semver`, presos por dependências de terceiros
- [x] Auditoria, tipagem, lint, testes, build e Storybook conferidos

## Notes

- `pnpm audit` sem vulnerabilidade conhecida em 29/12/2026.
- O `dist/style.css` exportado continua fora do pacote; isso é da task-003.
