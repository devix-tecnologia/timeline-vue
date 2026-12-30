# 🧩 Task 008 — Banner, README e pacote no padrão da devix-stack

- Status: in-review
- Type: docs
- Assignee: sidartaveloso

## Description

Banner pelo kit @devix-tecnologia/marca, README e licença conferidos, e o pacote publicado só com o que ele usa.

## Tasks

- [x] `docs/banner.png` gerado de `docs/banner.html` por `pnpm banner`, com o kit `@devix-tecnologia/marca`
- [x] README abre com o banner; `LICENSE` incluído
- [x] README sem a orientação de abrir o servidor de desenvolvimento para a internet
- [x] `date-fns`, `wrap-ansi` e `@fontsource/material-icons` fora das dependências publicadas: nada no pacote os usa
- [x] `dist/style.css`, que o README manda importar, resolve para o CSS gerado
- [x] `pnpm build` não abre mais o `stats.html`; a análise fica no `pnpm build:analise`
- [x] `dist` limpo a cada build e sem o `vite.svg`
- [ ] `vue` como `peerDependencies` e fim do formato UMD — adiado: muda o pacote para quem usa, decisão de Sidarta
- [ ] `utils`, `type.ts` e `typeDetalhado.ts` na estrutura de módulos (`padroes analyze`) — adiado: migração em task própria
