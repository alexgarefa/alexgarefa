# AGENTS.md

Regras e contexto deste repositório, compartilhados entre **Antigravity** e **Codex**.

## Projeto

- Portfólio pessoal estático de **Alex Sandro Garefa** (`pt-BR`).
- **Site publicado:** apenas o conteúdo de `public/` (`public/index.html` é o ponto de entrada; sem framework e sem build step).
- **Repositório GitHub:** `https://github.com/alexgarefa/alexgarefa` (**privado**).
- **Hospedagem:** Cloudflare Pages conectado à branch `main`, com **Build output directory: `public`** e **Build command** vazio.

## Regras obrigatórias

1. **Identidade Git pessoal:** sempre usar a identidade local configurada neste repo (`Alex Garefa <alex.garefa@outlook.com>`), nunca o e-mail corporativo da HYDAC.
2. **Isolamento do deploy:** nunca colocar arquivos de apoio (`AGENTS.md`, `memory/`, `.agents/`, `README.md`, scripts internos) dentro de `public/`. Apenas assets públicos do site vão em `public/`.
3. **Privacidade e segurança:** nunca commitar tokens, credenciais, arquivos `.env`, históricos locais do Codex (`~/.codex/`) ou informações internas/confidenciais da HYDAC.
4. **Fidelidade factual:** nunca inventar cargos, datas, certificados, métricas, projetos ou publicações. Toda informação profissional deve vir de fonte confirmada (registrada em `memory/profile.md` ou fornecida diretamente pelo usuário).
5. **Idioma:** código/nomes de pastas e mensagens de commit podem ser em inglês (Conventional Commits) ou `pt-BR`; textos do site e documentação do repo em `pt-BR`.
6. **Posicionamento sem inflar domínio:** o ofício do Alex é **firmware (C/C++), controle em malha fechada, ISOBUS e automação de máquinas**. A passagem por outras áreas (elétrica, pesquisa, indústria, Qt, MATLAB etc.) entra como bagagem prática — não como expertise central.

## Padrão visual atual

- Paleta: fundo claro `#f5f6f1`, escuro `#10231d`, destaque `#c8f169`, texto secundário `#5a6660` e verde de texto `#4f6b2e` (ajustados para contraste AA), bordas `#dce2da`.
- Tipografia: títulos em `Georgia, 'Times New Roman', serif`; corpo em `Inter, ui-sans-serif, system-ui, -apple-system, 'Segoe UI', sans-serif`.
- Estrutura: single-page estática e leve (zero JS desnecessário).

## Memória e skills

- `memory/decisions.md`: decisões tomadas (Git, deploy, estrutura, pendências de design).
- `memory/profile.md`: fatos confirmados sobre trajetória, formação, experiências, projetos e publicações (fonte de verdade para o conteúdo do site).
- `.agents/skills/update-portfolio/SKILL.md`: procedimento para editar/adicionar seções e projetos no portfólio.
- `.agents/skills/review-deploy/SKILL.md`: checklist antes de commitar/publicar alterações na `main`.
