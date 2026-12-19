# Decisões e Backlog

Registro vivo das decisões tomadas neste projeto.

## Decisões tomadas

- **2026-12-18 — Git pessoal:** repositório inicializado na branch `main` com `user.email` local `alex.garefa@outlook.com` (sem usar e-mail corporativo HYDAC).
- **2026-12-18 — Repositório privado:** hospedado em `https://github.com/alexgarefa/alexgarefa` (privado) para guardar código, memória e skills do projeto.
- **2026-12-18 — Isolamento para Cloudflare Pages:** `index.html` movido para `public/index.html` para que apenas `public/` seja publicado (Build output directory: `public`), evitando expor `AGENTS.md`, `memory/` e `.agents/` pela URL pública.
- **2026-12-18 — Estrutura multi-agente:** `AGENTS.md` + `memory/` + `.agents/skills/` para funcionar tanto no Antigravity quanto no Codex.
- **2026-12-18 — Perfil LinkedIn consolidado:** trajetória, formação, experiências e competências extraídas do LinkedIn autenticado (`alex-garefa`) e salvas em `memory/profile.md`.

## Pontos de melhoria mapeados (backlog)

- [ ] Atualizar `public/index.html` com a trajetória completa de `memory/profile.md` (HYDAC, Agres, AGTech, LER/UNORP, Five Sytems; graduação em Engenharia Elétrica e Eletrônica; stack real com C/C++, FreeRTOS, STM32, NXP LPC, Rexroth, TTControl, ISOBUS, J1939, Qt, Python, CMake, Git).
- [ ] Confirmar dados da **SmartChild** (período e descrição pública), **Engenharia de Software Moderna** (fonte/ano) e curso da **UFV (CEAD)**.

- [ ] Formatar `public/index.html` (hoje quase minificado em uma linha por seção) para facilitar manutenção e diffs.
- [ ] Corrigir grid de `#trajetoria`: classe `.cards` é 3 colunas, mas havia 4 cards (deixando card órfão na segunda linha).
- [ ] Equilibrar altura/texto dos cards de `#projetos` (card do robô/CONIC tem parágrafo muito maior que os vizinhos).
- [ ] Remover CSS órfão `.event` no `@media (max-width: 760px)`.
- [ ] Ajustar `a.chip` com `text-decoration: none` e estado `:hover`.
- [ ] Conferir se a fonte `Inter` deve ser carregada (Google Fonts) ou mantida como fallback de sistema.
- [ ] Adicionar favicon e meta tags Open Graph (`og:title`, `og:description`) antes do lançamento final.
- [ ] Revisar se telefone pessoal e e-mail ficam em texto plano no HTML (ou usar ofuscação de e-mail na Cloudflare).
- [ ] Conferir grafia do coautor `Luis Antonio Bassora` vs `Luiz Antônio Bássora` e menção `UNORTE` vs `UNORP` na publicação CONIC/Atena.
- [ ] Revisar inclusão do curso **UFV (CEAD) — Automação e Controle de Processos Agrícolas e Industriais** (encontrado em lista pública de selecionados) após confirmar status/datas.
