# Decisões e Backlog

Registro vivo das decisões tomadas neste projeto.

## Decisões tomadas

- **2026-12-18 — Git pessoal:** repositório inicializado na branch `main` com `user.email` local `alex.garefa@outlook.com` (sem usar e-mail corporativo HYDAC).
- **2026-12-18 — Repositório privado:** hospedado em `https://github.com/alexgarefa/alexgarefa` (privado) para guardar código, memória e skills do projeto.
- **2026-12-18 — Isolamento para Cloudflare Pages:** `index.html` movido para `public/index.html` para que apenas `public/` seja publicado (Build output directory: `public`), evitando expor `AGENTS.md`, `memory/` e `.agents/` pela URL pública.
- **2026-12-18 — Estrutura multi-agente:** `AGENTS.md` + `memory/` + `.agents/skills/` para funcionar tanto no Antigravity quanto no Codex.
- **2026-12-18 — Perfil LinkedIn consolidado:** trajetória, formação, experiências e competências extraídas do LinkedIn autenticado (`alex-garefa`) e salvas em `memory/profile.md`.
- **2026-12-18 — Identidade e tom do site:** o portfólio deve transparecer a identidade real do Alex — **boas práticas de Engenharia de Software Moderna aplicadas ao embarcado**, origem prática (SENAI → pesquisa → agro/indústria → startup), responsabilidade até a entrega (lab, campo e firmware de jiga de testes) e uso ativo de IA para construir sistemas. Visual mantém paleta verde/creme/limão com motivo técnico sutil de controle/sinais no Hero.
- **2026-12-18 — Confirmações do usuário:**
  - **SmartChild:** entrada em jan/2026 como cofundador/frente técnica; startup ainda sem produto lançado.
  - **UFMG — Engenharia de Software Moderna:** manter com destaque (instituição confirmada: UFMG).
  - **UFV (CEAD):** não incluir no portfólio (não concluído).
- **2026-12-18 — Posicionamento focado (instrução direta do usuário):** não forçar domínio sobre todas as áreas. O ofício é **firmware (C/C++), controle em malha fechada, ISOBUS e automação de máquinas**; a passagem por elétrica, pesquisa, indústria, Qt, MATLAB etc. entra como bagagem prática, não como expertise. Site ajustado (eyebrow, Hero, Sobre, foco das Competências, `og:image`) e dados estruturados alinhados.
- **2026-12-18 — Card Open Graph próprio:** `public/og-image.png` (1200×630, ~94 KB) gerado com PowerShell + `System.Drawing` (sem dependência no site), paleta e tipografia do site, motivo de resposta ao degrau. Meta tags `og:image*` e `twitter:*` usam caminho relativo `og-image.png` — funciona quando o domínio não é conhecido; trocar por URL absoluta quando o domínio público for definido.
- **2026-12-18 — Dados estruturados:** JSON-LD `Person` (schema.org) no `<head>` com cargo, foco (`knowsAbout`), formação (UNORTE, UFMG), `sameAs` (GitHub, LinkedIn), `worksFor` (HYDAC) e contato.
- **2026-12-18 — Fonte `Inter`:** mantida apenas como preferência opcional no stack; vale o fallback de sistema (`Segoe UI`, etc.). Sem request ao Google Fonts (privacidade, zero dependência externa, sem CLS).
- **2026-12-18 — E-mail e telefone:** mantidos em texto plano no HTML (contato profissional intencional). Se quiser, ativar o *Email Address Obfuscation* no painel da Cloudflare sem alterar código.
- **2026-12-18 — Grafia e instituição confirmadas em fonte oficial:**
  - Coautor: **Luis Antonio Bassora** (confirmado na página da Atena Editora, 2020).
  - **UNORP → atual UNORTE** (mesma instituição, Rua Ipiranga 3460, São José do Rio Preto). Site usa "UNORP, atual UNORTE" no LER e "UNORTE" na formação.
- **2026-12-18 — Acessibilidade e básicos:** skip link "Pular para o conteúdo", `@media (prefers-reduced-motion: reduce)` e `public/robots.txt` liberando tudo.
- **2026-12-18 — Imagens no site (referências do usuário):** o usuário enviou 3 imagens (retrato conceitual ISOBUS, selfie real e banner "Tecnologia que conecta o campo ao futuro"). O gerador de imagens do OpenCode (`opencode/muse-image-2.0`) falhou com `Invalid credential` — conta do app sem acesso válido aos modelos de imagem (`muse-image-2.0`, `seedream-5.5`, `grok-imagine-image-2.0`). Solução aplicada: usar as próprias imagens do usuário, processadas localmente (PowerShell + `System.Drawing`):
  - `public/assets/retrato.jpg` (800×1000, crop 4:5, ~142 KB) — **arte/ilustração gerada por IA** (retrato conceitual ISOBUS) no hero, card de 340 px com barra verde; `alt` deixa claro que é ilustração. O selfie real foi testado antes e descartado a pedido do usuário ("a foto não ficou legal"), assim como o banner em faixa (removido: "a foto grande não combinou").
  - A arte do hero ficou ao lado do nome e foi aprovada pelo usuário ("ficou legal ali na frente do lado do nome").
  - Pendente opcional: gerar retrato limpo (sem texto embutido) quando a credencial de imagem funcionar.
- **2026-12-18 — Manutenção de computadores na trajetória:** usuário confirmou que trabalhou um ano com manutenção de computadores após o SENAI e antes dos projetos elétricos. Adicionado item `Genesys Informática — Técnico de TI · manutenção de computadores (Ago 2013 – Ago 2014)` na timeline e citação no parágrafo "Sobre".
- **2026-12-18 — Revisão de tom ("autoridade sem mentir, nada exagerado"):** conferido o texto inteiro. Ajustes: Hero ("cofundador na frente técnica" da SmartChild); Atuação card 1 ("Desenvolvimento de firmware em C/C++ apoiado em boas práticas..."); card 3 ("Integração e diagnóstico entre ECUs..."); Pesquisa ("O tema também foi publicado como capítulo... em coautoria com..."); Competências reorganizada em **foco** (Firmware, controle e ISOBUS no centro) x **bagagem** ("Também já utilizei: Python · SQL · AutoCAD"), sem misturar tudo como expertise.
- **2026-12-18 — Base atual e SmartChild (contexto do usuário):**
  - **Localização atual:** entre **Ribeirão Preto, SP** e **São José do Rio Preto, SP** (mais em Ribeirão Preto, confirmado pelo usuário em 2026-12-18). Item no Sobre: "Localização — Ribeirão Preto, SP · São José do Rio Preto, SP" (o rótulo "Base" foi rejeitado pelo usuário por soar estranho); JSON-LD `addressLocality` = "Ribeirão Preto". Localizações históricas (AGTech, LER, Five Sytems) mantidas como estavam.
  - **SmartChild:** startup com **5 sócios**, produtos focados em **segurança infantil e familiar**; Alex é sócio fundador e atua na frente técnica (engenheiro). **Tom:** destacar apenas a frente de Alex, **nunca** escrever "único sócio técnico" nem comparar com os outros sócios (usuário considerou ofensivo aos demais — "não quero parecer melhor que ninguém, apenas vender meu peixe sem parecer arrogante nem prepotente").
- **2026-12-18 — Sobre reescrito (v4, específico):** título "Olho para a máquina inteira — não só para o código."; subtítulo "Firmware em C/C++ para ECUs de máquinas agrícolas e industriais — do controle PID ao ISOBUS."; P1 com marcos concretos (SENAI, manutenção de computadores, projetos elétricos e **primeiro contato com firmware no laboratório de robótica** — confirmado pelo usuário em 2026-12-18); P2 com HYDAC (ECUs TTControl, ISOBUS Sprayer e Multidoser, PID, sensores, telemetria CAN/J1939), SmartChild (segurança infantil e familiar, frente técnica) e **uso de IA para construir sistemas** ("do firmware ao aplicativo"); P3 curto ("Meu compromisso é simples: entender o problema e ficar até a máquina funcionar."). Também atualizados: Competências ("IA no dia a dia: uso para construir sistemas") e HYDAC na trajetória ("uso ativo de IA no desenvolvimento e na construção de sistemas"). Regra: evitar virtudes genéricas ("código limpo", "olhar a máquina inteira" etc.) sem um fato concreto que as sustente.
- **2026-12-18 — Correção sobre JIGA (contexto do usuário):** Alex **não construiu a jiga física**; a experiência é com o **firmware que roda na jiga de testes de produção** (na Agres), usada na fábrica em lotes grandes para detectar falhas de hardware. Site ajustado: Sobre ("no firmware que roda na jiga de produção"), Atuação card 02 ("firmware de teste para a jiga de produção"), linha da Agres e card "Hardware & validação" ("Laboratório · campo · firmware de jiga"). Nunca escrever que ele construiu/opera a jiga ou que fez "validação em JIGA" de forma genérica.
- **2026-12-18 — Contexto de ECUs (Rexroth × TTControl):** TTControl (grupo HYDAC, fornecido pela HYDAC no Brasil) e Rexroth (Bosch Rexroth) são concorrentes diretos em ECUs programáveis. Alex trabalhou com **Rexroth** na AGTech e com **TTControl** na AGTech, na Agres e na HYDAC. Site atualizado: linha da AGTech ("ECUs Rexroth (Bosch) e TTControl"), linha da Agres ("STM32, NXP LPC e TTControl") e card "Hardware & validação" ("TTControl (TTC32 / TTC2000) · Rexroth (Bosch) · STM32 / NXP LPC").
- **2026-12-18 — Revisão de narrativa ("storytelling muito longo e não conectando"):** copy enxugada e encadeada em história única: Hero (2 frases: quem sou + o que faço, "do sensor ao atuador, do laboratório ao campo") → Sobre ("Comecei na elétrica. Hoje escrevo firmware.") → Atuação ("Do sensor ao atuador.") → Trajetória ("Do SENAI ao firmware de máquina.") → Projetos ("Código aberto, startup e pesquisa.") → Competências ("Com o que trabalho.") → Contato. Removidos parágrafos longos, listas repetidas e títulos de artigos do card de pesquisa; foco list do Sobre reduzido a 4 itens (Como trabalho, Método, Base, Idiomas).

## Pontos de melhoria mapeados (backlog)

- [x] Atualizar `public/index.html` com a trajetória completa de `memory/profile.md` (HYDAC, SmartChild, Agres, AGTech, LER/UNORP, Five Sytems; graduação UNORTE; Engenharia de Software Moderna UFMG; SENAI; stack real e idiomas).
- [x] Formatar `public/index.html` para facilitar leitura, manutenção e diffs.
- [x] Reestruturar `#trajetoria` com timeline de experiências + grid 2×2 de formação (sem card órfão).
- [x] Equilibrar `#projetos` com 2 cards lado a lado + card de pesquisa em destaque (`grid-column: 1 / -1`).
- [x] Remover CSS órfão `.event`.
- [x] Estilizar `a.chip` com `text-decoration: none` e `:hover`.
- [x] Adicionar favicon SVG inline e meta tags Open Graph (`og:title`, `og:description`, `og:type`, `og:locale`).
- [x] Fonte `Inter`: mantida como fallback opcional no stack de sistema (sem Google Fonts).
- [x] E-mail e telefone: mantidos em texto plano (contato intencional; ofuscação fica como opção no painel da Cloudflare).
- [x] Grafia do coautor confirmada (`Luis Antonio Bassora`) e UNORP/UNORTE esclarecido (mesma instituição, nome atual UNORTE).
- [x] `og:image` próprio (`public/og-image.png`), `twitter:card`, `og:site_name`, JSON-LD `Person`, skip link, `prefers-reduced-motion`, `robots.txt`.
- [x] Posicionamento ajustado: foco em firmware, controle, ISOBUS e automação de máquinas.
- [ ] Confirmar o domínio público do Cloudflare Pages e então adicionar `og:url`, `canonical`, `sitemap.xml` e usar URL absoluta em `og:image` / `twitter:image`.
- [ ] Confirmar se o deploy no Cloudflare Pages está ativo (nenhum `*.pages.dev` testado resolveu em 2026-12-18).
- [ ] (Opcional) Ativar Email Address Obfuscation no painel da Cloudflare.
- [ ] (Opcional) Gerar uma versão limpa do retrato do hero (sem texto embutido) quando a credencial do provider de imagem estiver válida.
