---
name: review-deploy
description: >-
  Use this skill before committing or pushing changes to main for Cloudflare
  Pages deployment, to verify HTML structure, links, privacy boundaries,
  repository cleanliness, and personal git identity.
---

# Review & Deploy Checklist

Verificação antes de enviar mudanças para `origin/main` (deploy automático no Cloudflare Pages).

## Checklist

1. **Identidade Git local:** confirmar que `git config --local user.email` é `alex.garefa@outlook.com` (não o e-mail da HYDAC).
2. **Fronteira pública (`public/`):**
   - Confirmar que nenhum arquivo interno (`AGENTS.md`, `memory/`, `.agents/`, `README.md`, PDFs, segredos) está dentro de `public/`.
   - Confirmar que o Cloudflare Pages usa **Build output directory: `public`**.
3. **Validação do HTML/CSS:**
   - Abrir `public/index.html` no navegador ou checar estrutura básica (tags fechadas, links de âncora `#inicio`, `#sobre`, `#atuacao`, `#trajetoria`, `#projetos`, `#competencias`, `#contato`, meta tags e título).
   - Conferir links externos e ausência de regras CSS mortas.
4. **Privacidade:**
   - Garantir que não há tokens, credenciais ou detalhes confidenciais da HYDAC em nenhum arquivo rastreado.
   - Checar se dados pessoais expostos no HTML (e-mail/telefone) continuam intencionais.
5. **Commit e push:**
   - Revisar `git status` e `git diff --staged` antes do commit.
   - Fazer push em `origin main` apenas após validação.
