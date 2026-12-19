# Alex Sandro Garefa — Portfólio

Repositório **privado** que guarda o site estático do portfólio pessoal, a memória do projeto e as instruções/skills para agentes de IA (Antigravity e Codex).

## Estrutura

```text
.
├── AGENTS.md                           # Regras e contexto para agentes (Antigravity / Codex)
├── memory/
│   ├── decisions.md                    # Decisões técnicas e backlog do projeto
│   └── profile.md                      # Dados profissionais confirmados (fonte de verdade)
├── .agents/
│   └── skills/
│       ├── update-portfolio/SKILL.md   # Runbook para atualizar o site
│       └── review-deploy/SKILL.md      # Checklist pré-deploy
└── public/
    ├── index.html                      # Página do portfólio (Cloudflare Pages)
    ├── og-image.png                    # Card de compartilhamento (1200×630)
    ├── robots.txt                      # Indexação liberada
    └── assets/
        ├── retrato.jpg                 # Arte de Alex Garefa (hero, 800×1000)
        └── banner-campo.jpg            # Banner "campo" full-bleed (1600×800)
```

## Deploy (Cloudflare Pages)

1. Conectar o repositório `alexgarefa/alexgarefa` (branch `main`).
2. Configurações:
   - **Framework preset:** `None`
   - **Build command:** *(em branco)*
   - **Build output directory:** `public`
3. Apenas os arquivos dentro de `public/` ficam acessíveis publicamente na web.

## Git local

Este repo usa a identidade pessoal configurada localmente (sem alterar o global):

```powershell
git config --local user.name "Alex Garefa"
git config --local user.email "alex.garefa@outlook.com"
```
