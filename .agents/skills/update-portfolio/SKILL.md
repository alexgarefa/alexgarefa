---
name: update-portfolio
description: >-
  Use this skill when updating, adding, or refactoring sections, projects,
  experience entries, education, skills, or styling in public/index.html for
  Alex Sandro Garefa's portfolio.
---

# Update Portfolio

Procedimento para atualizar o conteúdo e o layout de `public/index.html` preservando fidelidade factual e o padrão visual do site.

## Passos

1. Ler `memory/profile.md` e `memory/decisions.md` antes de alterar textos ou fatos profissionais.
2. Editar apenas arquivos dentro de `public/` (`public/index.html` e eventuais assets estáticos públicos).
3. Nunca inventar cargos, datas, certificados, resultados ou informações internas da HYDAC. Se algum dado estiver ausente ou incerto, confirmar com o usuário.
4. Manter o equilíbrio visual:
   - Verificar quantidade de cards por linha em cada seção (não deixar card órfão em grids de 3 colunas).
   - Manter títulos, descrições e chips consistentes entre cards vizinhos.
   - Garantir links externos com `target="_blank" rel="noreferrer"`.
   - Conferir responsividade em desktop e mobile (`<= 760px`).
5. Ao concluir uma alteração relevante ou decisão de design, atualizar `memory/decisions.md` (e `memory/profile.md` se houver novos fatos confirmados).
