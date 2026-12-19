# Decisões e Backlog

Registro vivo das decisões tomadas neste projeto.

## Decisões tomadas

- **2026-12-18 — Git pessoal:** repositório inicializado na branch `main` com `user.email` local `alex.garefa@outlook.com` (sem usar e-mail corporativo HYDAC).
- **2026-12-18 — Repositório privado:** hospedado em `https://github.com/alexgarefa/alexgarefa` (privado) para guardar código, memória e skills do projeto.
- **2026-12-18 — Isolamento para Cloudflare Pages:** `index.html` movido para `public/index.html` para que apenas `public/` seja publicado (Build output directory: `public`), evitando expor `AGENTS.md`, `memory/` e `.agents/` pela URL pública.
- **2026-12-18 — Estrutura multi-agente:** `AGENTS.md` + `memory/` + `.agents/skills/` para funcionar tanto no Antigravity quanto no Codex.
- **2026-12-18 — Perfil LinkedIn consolidado:** trajetória, formação, experiências e competências extraídas do LinkedIn autenticado (`alex-garefa`) e salvas em `memory/profile.md`.
- **2026-12-18 — Identidade e tom do site:** o portfólio deve transparecer a identidade real do Alex — **boas práticas de Engenharia de Software Moderna aplicadas ao embarcado**, origem prática (SENAI → pesquisa → agro/indústria → startup), responsabilidade até a entrega (lab/JIGA/campo) e uso ativo de IA para construir sistemas. Visual mantém paleta verde/creme/limão com motivo técnico sutil de controle/sinais no Hero.
- **2026-12-18 — Confirmações do usuário:**
  - **SmartChild:** entrada em jan/2026 como cofundador/frente técnica; startup ainda sem produto lançado.
  - **UFMG — Engenharia de Software Moderna:** manter com destaque (instituição confirmada: UFMG).
  - **UFV (CEAD):** não incluir no portfólio (não concluído).

## Pontos de melhoria mapeados (backlog)

- [x] Atualizar `public/index.html` com a trajetória completa de `memory/profile.md` (HYDAC, SmartChild, Agres, AGTech, LER/UNORP, Five Sytems; graduação UNORTE; Engenharia de Software Moderna UFMG; SENAI; stack real e idiomas).
- [x] Formatar `public/index.html` para facilitar leitura, manutenção e diffs.
- [x] Reestruturar `#trajetoria` com timeline de experiências + grid 2×2 de formação (sem card órfão).
- [x] Equilibrar `#projetos` com 2 cards lado a lado + card de pesquisa em destaque (`grid-column: 1 / -1`).
- [x] Remover CSS órfão `.event`.
- [x] Estilizar `a.chip` com `text-decoration: none` e `:hover`.
- [x] Adicionar favicon SVG inline e meta tags Open Graph (`og:title`, `og:description`, `og:type`, `og:locale`).
- [ ] Conferir se a fonte `Inter` deve ser carregada (Google Fonts) ou mantida como fallback de sistema.
- [ ] Revisar se telefone pessoal e e-mail ficam em texto plano no HTML (ou usar ofuscação de e-mail na Cloudflare).
- [ ] Conferir grafia do coautor `Luis Antonio Bassora` vs `Luiz Antônio Bássora` e menção `UNORTE` vs `UNORP` na publicação CONIC/Atena.
