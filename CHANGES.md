# CHANGES

Histórico de iterações do loop de análise.

## Iteração 1 — 2026-05-22

### Implementado
- **`<head>` polish em `index.html`**: 8 meta tags adicionadas
  - `theme-color="#121110"` — barra do navegador mobile funde com o fundo da página
  - `color-scheme="dark"` — informa ao navegador que a UI nativa (scrollbars, controles) deve usar tema escuro
  - `og:type`, `og:title`, `og:description`, `og:locale="pt_BR"`, `og:locale:alternate="en_US"`
  - `twitter:card="summary"`

**Justificativa**: maior impacto visual por linha de código — em mobile, elimina o contraste jarring entre a chrome do navegador e a página, preservando a estética cinematográfica. Em compartilhamentos sociais, o link agora renderiza preview consistente em PT/EN.

**Risco**: zero (puramente aditivo em `<head>`, sem efeito em layout/JS).

### Descartado nesta iteração
- `og:url` / `<link rel="canonical">`: requer domínio final, fora do escopo.
- `og:image`: requer asset dedicado (1200×630), fora do escopo "tag-only".
- Demais tasks da fila: postergadas para próximas iterações.

### Pendente (priorizado)
1. **`prefers-reduced-motion`** — desativar `@keyframes surface` fade-up para usuários sensíveis a movimento. Impacto médio, esforço pequeno.
2. **CSS dead code** — `style.css` tem `padding-top: 2rem` sobrescrito por `padding-top: 3rem` na mesma regra em `@media (max-height: 820px) and (min-width: 861px)`. Impacto baixo, esforço tiny.
3. **README desatualizado** — ainda menciona "Catppuccin Mocha" e GitHub `leonamduarte`. Impacto médio, esforço pequeno.
4. **`.gitignore`** — não cobre `.playwright-mcp/` e `.claude/scheduled_tasks.lock` (artefatos da sessão). Impacto médio, esforço tiny.
5. **`aria-label="Primary"`** — label de nav em inglês numa página pt-br; deveria ser localizado. Impacto baixo, esforço pequeno.

### Decisão de continuidade
**CONTINUAR** — restam 5 tasks de impacto real (médio/baixo) e risco baixo. Loop agendado em `*/5 * * * *` continua atacando a fila.

---

## Iteração 2 — 2026-05-22

### Implementado
- **`@media (prefers-reduced-motion: reduce)` em `style.css`** (logo após `@keyframes surface`):
  - `.layout { animation: none }` — desliga o fade-up de carregamento
  - `.links a, .project { transition-property: color, background-color }` — remove transição de `padding-left`, deixando o hover indent instantâneo (sem animação posicional), mas mantém transições de cor.

**Justificativa**: alinhamento direto com o brief original ("design for focus, not stimulation", "avoid excessive animations") e a11y win real para usuários com sensibilidade vestibular. Cor continua transicionando para preservar feedback visual.

**Risco**: zero (`@media` adicional, não afeta nada quando a preferência não está ativa).

### Validação
- Regra `@media (prefers-reduced-motion: reduce)` confirmada via inspeção do stylesheet em runtime: 2 declarações parseadas corretamente pelo browser.
- `.grain` overlay reanalisado: background estático, não viola reduced-motion. Nenhum problema emergente.

### Descartado nesta iteração
- Sobrescrever globalmente `transition-duration: 0` em todos os elementos: heavy-handed; remove flicker de cor desejado.
- Disable do hover indent COMO STYLE (vs como animation): manteria a interação visual sem movimento, mas exige mais ifs e nega o feedback espacial; preferi manter o indent como style estático.

### Pendente (priorizado)
1. **CSS dead code** — `padding-top: 2rem` sobrescrito por `padding-top: 3rem` em `@media (max-height: 820px) and (min-width: 861px)`. Impacto baixo, esforço tiny.
2. **README desatualizado** — menciona "Catppuccin Mocha" e GitHub `leonamduarte`. Impacto médio, esforço pequeno.
3. **`.gitignore`** — não cobre `.playwright-mcp/` e `.claude/scheduled_tasks.lock`. Impacto médio, esforço tiny.
4. **`aria-label="Primary"`** — label em inglês na página pt-br. Impacto baixo, esforço pequeno.

### Decisão de continuidade
**CONTINUAR** — 4 tasks pendentes, todas de baixo risco.

---

## Iteração 3 — 2026-05-22

### Implementado
- **`.gitignore`** ganhou bloco `# Local tooling / agent artifacts` com:
  - `.claude/` — diretório de runtime do agente (scheduled_tasks.lock etc.)
  - `.playwright-mcp/` — snapshots `.yml` que o MCP Playwright gera por chamada

**Justificativa**: melhor ratio impacto×esforço da fila (médio×tiny). Sem isso, um `git add .` futuro polui o repo com arquivos efêmeros da sessão.

**Risco**: zero (somente adições; não afeta arquivos já tracked).

### Validação
- `git status --short` deixou de listar `.claude/` e `.playwright-mcp/` como untracked.
- Confirmado que `analysis.md` (tracked) NÃO foi adicionado por engano ao gitignore.
- `CHANGES.md` corretamente permanece trackable (não está em gitignore).

### Descartado nesta iteração
- Ignorar `analysis.md`: já é tracked no repo, criaria estado inconsistente.
- Ignorar `*.png` na raiz: screenshots de validação já são deletados a cada iteração; regra global poderia ocultar assets legítimos no futuro.

### Pendente (priorizado)
1. **README desatualizado** — menciona "Catppuccin Mocha" e GitHub `leonamduarte`. Impacto médio, esforço pequeno.
2. **CSS dead code** — `padding-top: 2rem` sobrescrito por `padding-top: 3rem` em `@media (max-height: 820px) and (min-width: 861px)`. Impacto baixo, esforço tiny.
3. **`aria-label="Primary"`** — label em inglês na página pt-br. Impacto baixo, esforço pequeno.

### Decisão de continuidade
**CONTINUAR** — 3 tasks de baixo risco pendentes.

---

## Iteração 4 — 2026-05-22

### Implementado
- **README.md** sincronizado com o estado real do projeto:
  - Título: `leonamduarte portfolio` → `bashln portfolio`
  - Descrição: `Catppuccin Mocha palette` → `warm graphite palette. Bilingual content (PT-BR / EN).`
  - Overview: adicionados bullets sobre language toggle, `localStorage`, `prefers-reduced-motion`
  - Stack: adicionado `Vanilla JavaScript (language toggle)`
  - GitHub URL: `leonamduarte` → `bashln`
  - Email: removido `mailto:` em texto plano (cosmético)

**Justificativa**: único item de impacto médio na fila; documentação desatualizada engana qualquer visitante do repo. Todas as edições são factuais — sem rewrite.

**Risco**: zero (apenas README, não afeta build/runtime).

### Validação
- Diff: 8 inserções, 6 deleções em README.md.
- Cada afirmação verificada contra o código: lang toggle em `index.html`, `localStorage` no script inline, `prefers-reduced-motion` em `style.css` (iter 2), vanilla JS (~30 linhas, sem dependências).
- Nenhum outro arquivo tocado.

### Descartado nesta iteração
- Adicionar screenshot/preview: requer asset dedicado, fora do escopo "tag-only".
- Mencionar font stack (Fraunces, JetBrains Mono, Figtree): nice-to-have, não corrige nada.
- Mencionar versões de browser: vanilla HTML/CSS/JS evergreen, requisito implícito.

### Pendente (priorizado)
1. **CSS dead code** — `padding-top: 2rem` sobrescrito por `padding-top: 3rem` em `@media (max-height: 820px) and (min-width: 861px)`. Impacto baixo, esforço tiny.
2. **`aria-label="Primary"`** — label em inglês na página pt-br. Impacto baixo, esforço pequeno.

### Decisão de continuidade
**CONTINUAR** — 2 tasks pendentes, ambas de baixo impacto mas tiny/pequeno esforço; loop ainda gera valor real antes de PARAR.

---

## Iteração 5 — 2026-05-22

### Implementado
- **`<nav class="links">` ganhou `aria-label` localizado**:
  - HTML: `aria-label="Principal"` (default PT) + `data-aria-pt="Principal"` + `data-aria-en="Primary"`
  - JS (script inline em `index.html`): novo loop em `apply()` que itera `[data-aria-pt][data-aria-en]` e seta `aria-label` conforme o idioma ativo. Mecanismo reutilizável para futuros atributos a11y bilíngues.

**Justificativa**: a11y win — screen readers em pt-br agora anunciam "Principal" em vez de "Primary", batendo com o idioma visual da página e com o `<html lang>`.

**Risco**: zero (atributo adicional + 5 linhas de JS isoladas do fluxo de troca de `textContent`).

### Validação
- Toggle exercido via Playwright: PT → `aria-label="Principal"` + `lang="pt-br"`; EN → `aria-label="Primary"` + `lang="en"`; round-trip PT → consistente.
- `localStorage` persistence respeitado.
- Nenhuma race condition entre `textContent` e `aria-label` (ambos no mesmo `apply()`).

### Descartado nesta iteração
- Localizar `<title>` / `meta description` / `og:*` em runtime: SEO sempre lê o HTML estático (PT por default), e usuários veem o `<title>` apenas brevemente. Custo-benefício ruim.
- CSS dead code (`padding-top` duplicado): adiada para próxima iteração — único item restante de impacto não-zero.

### Pendente (priorizado)
1. **CSS dead code** — `padding-top: 2rem` sobrescrito por `padding-top: 3rem` em `@media (max-height: 820px) and (min-width: 861px)` no `style.css`. Impacto baixo (cosmético de código, sem efeito visual), esforço tiny.

### Decisão de continuidade
**CONTINUAR** — última task pendente é tiny e remove ruído real do código.

---

## Iteração 6 — 2026-05-22

### Implementado
- **`style.css`** em `@media (max-height: 820px) and (min-width: 861px)`:
  - Removida a linha `padding-top: 2rem` morta (era imediatamente sobrescrita por `padding-top: 3rem` 3 linhas abaixo).
  - Reordenadas as declarações restantes em ordem lógica: `align-items: flex-start` → `padding-top: 3rem` → `padding-bottom: 2rem`. Intenção do bloco fica clara à primeira leitura.

**Justificativa**: única task restante da fila; ruído real de código que confundia o leitor sem efeito no rendering.

**Risco**: zero (a linha removida nunca tinha efeito).

### Validação
- Computed style em viewport 1280×700 (que aciona o `@media`):
  - `padding-top: 48px` = 3rem ✓
  - `padding-bottom: 32px` = 2rem ✓
  - `align-items: flex-start` ✓
  - `matchMedia(...).matches === true` ✓
- Renderização visualmente idêntica à anterior (3rem já era o valor final aplicado).

### Reanálise final da base
Após esta iteração, todos os itens objetivos da fila inicial foram resolvidos:

| Iter | Tema |
|---|---|
| 1 | Meta tags (`theme-color`, `color-scheme`, OG, Twitter) |
| 2 | `prefers-reduced-motion` |
| 3 | `.gitignore` para artefatos de agente |
| 4 | README sincronizado |
| 5 | `aria-label` localizado (PT/EN) |
| 6 | CSS dead code removido |

### Itens restantes — fora do escopo deste loop
Tudo o que sobra requer **decisão humana ou asset externo**:
- `og:image` (asset 1200×630 dedicado)
- `og:url` / `<link rel="canonical">` (domínio final desconhecido)
- Skip link a11y (página única, sem fragmentos — opcional)
- JSON-LD Person schema (enhancement SEO, não bug)
- Tap target maior no lang-toggle mobile (subjetivo)

### Decisão de continuidade
**PARAR** — fila objetiva exaurida. Itens restantes dependem de decisão humana ou asset externo, fora do critério "melhorias objetivas relevantes".

---

## Iteração 7 (manual, fora do loop) — 2026-05-22

Decisões humanas tomadas pelo usuário (URL final + assets aprovados) liberaram 4 dos 5 itens "out-of-scope" para execução.

### Implementado
- **`assets/og-card.html`** (fonte) + **`assets/images/og.png`** (1200×630, 572KB) — card tipográfico com `bashln` em Fraunces itálico sobre warm graphite, ambient glow, grain, label `PORTFOLIO`, tagline e stack chips.
- **`index.html` `<head>`**:
  - `<link rel="canonical" href="https://bashln.github.io/portfolio/">`
  - `og:url`, `og:image` (URL absoluta), `og:image:width=1200`, `og:image:height=630`, `og:image:alt`
  - `twitter:card` upgrade de `summary` → `summary_large_image`
  - **JSON-LD `Person` schema** com `name`, `url`, `email`, `jobTitle`, `description`, `sameAs: [github]`
- **`style.css` `.lang-toggle button`**: `padding: 0.65rem 0.4rem` + `margin: -0.65rem -0.4rem` — hit area expandida de ~10×10px para 27×38px (WCAG 2.2 AA ≥24×24), zero shift visual.

### Validado em runtime
- Todas meta tags presentes e corretas.
- JSON-LD parseado como objeto válido.
- Tap target medido em `getBoundingClientRect()`: 27×38px.
- Screenshot da página: layout idêntico ao anterior.

### Descartado nesta rodada
- **Skip link a11y** (item 3 das opções): usuário disse NÃO; página é única, sem fragmentos, baixo retorno.

### Estado final da branch
Todas as decisões humanas pendentes foram resolvidas. Nada objetivo restante. Branch pronta para commit/PR.

---

## Iteração 8 — 2026-05-22

Diagnóstico fresco identificou assets órfãos no `<head>`.

### Implementado
- **`index.html` `<head>`** — 5 novos `<link>` apontando para ícones já presentes em `assets/images/`:
  - `favicon-32x32.png` (PNG moderno preferido por browsers desktop)
  - `favicon-16x16.png` (fallback)
  - `android-chrome-192x192.png` + `android-chrome-512x512.png` (alta resolução, Android e PWA fallback)
  - `apple-touch-icon.png` 180×180 (iOS quando adiciona à home screen)

**Justificativa**: 44KB de assets já no repo nunca eram referenciados. iOS/Android caíam para favicon genérico ao bookmarkar. Zero código novo, só ligação.

**Risco**: zero (apenas `<link>` adicionais; browser escolhe automaticamente o melhor).

### Validação
- `curl` confirmou que os 6 paths de ícone retornam HTTP 200 servidos localmente.
- Estrutura segue convenção padrão de favicon suite.

### Descartado nesta iteração
- `<link rel="manifest">` + `manifest.json` — exige criar arquivo novo (nome, short_name, ícones, theme_color, background_color, display). Próximo candidato se quiser PWA-lite.
- `<meta name="robots" content="noindex">` em `og-card.html` — pequena win SEO, próxima iteração.

### Pendente
1. **`og-card.html` indexável** — atualmente Google pode crawlear `/assets/og-card.html` como página separada. Adicionar `<meta name="robots" content="noindex">` resolve. Impacto baixo, esforço tiny.
2. **`manifest.json` (PWA-lite)** — aproveitaria os ícones android-chrome para experiência "instalável". Impacto baixo, esforço pequeno.

### Decisão de continuidade
**CONTINUAR** — 1 item de tiny esforço ainda gera valor real (limpeza SEO).

---

## Iteração 9 — 2026-05-23 (eliminar scroll do conteúdo)

Usuário relatou que o painel direito gerava scroll desnecessário em viewports comuns de laptop.

### Diagnóstico
A 1280×800 o `.content` media 942px (152px de padding + conteúdo). 142px de overflow → página rolava enquanto sidebar (sticky 100vh) ficava fixa, dando impressão de "scroll do painel direito".

### Implementado em `assets/style/style.css`
Compressão em 3 níveis:

**Base (viewports altos ≥820px)**:
- `.content` padding: `4.5rem 3rem 5rem 4rem` → `3.25rem 3rem 3.5rem 4rem`
- `.section` margin-bottom: `3.25rem` → `2.5rem`
- `.section h2` margin-bottom: `1.35rem` → `1.1rem`
- `.project` padding vertical: `1.2rem` → `1rem`

**`@media (max-height: 820px)`** ganhou compressão do `.content` (além do sidebar que já tinha):
- `.content` padding: `2.25rem 3rem 2.5rem 4rem`
- `.section` margin-bottom: `1.75rem`
- `.section h2` margin-bottom: `0.85rem`
- `.project` padding vertical: `0.8rem`

**Nova `@media (max-height: 760px)`**:
- `.sidebar` padding-top/bottom apertados
- `.sidebar-inner` gap: `1.35rem`
- `.content` padding: `1.75rem 3rem 2rem 4rem`
- `.section` margin-bottom: `1.25rem`
- `.section h2` margin-bottom: `0.7rem`
- `.project` padding vertical: `0.65rem`

### Validação (overflow vertical)
| Viewport | Antes | Depois |
|---|---|---|
| 1280×1080 | 0 | **0 ✓** |
| 1280×900 | 42 | **0 ✓** |
| 1280×800 | 142 | **0 ✓** |
| 1280×768 | 174 | **0 ✓** |
| 1280×700 | 242 | **0 ✓** |
| 1280×650 | 292 | 34 (raro — janela parcial) |

Página agora cabe em todos os tamanhos comuns de laptop (1366×768, 1440×900, 1920×1080) sem scroll.

### Estado final
Branch pronta para commit/PR. CHANGES.md documenta 9 entradas.

---

## Iteração 10 — 2026-11-17 (reposicionamento para busca de vaga)

Contexto: fim de ciclo na empresa atual, objetivo é usar a página para conseguir
vaga Júnior (Full Stack ou Frontend), remoto ou híbrido/presencial em Caxias do Sul.

### Conteúdo (index.html)
- Status de disponibilidade no topo da sidebar, com `@bashln` e stack primária separada.
- Sobre reescrito: ADS em andamento + experiência em sistemas de produção.
- Experiência substitui "Foco" e descreve o trabalho real: ordens de conserto,
  integração recebimento → assistência → expedição, widgets e consultas Oracle,
  testes automatizados em JavaScript.
- Projetos: entram tcg-colecao e ecorota (badge Pré-alpha); matteblack e dotfiles
  descem para uma nota de rodapé; stacks corrigidas (MeuGasto é Kotlin/Compose, não React Native).
- Nova seção final "Formação & Contato".
- `sameAs`/meta/JSON-LD atualizados com LinkedIn e X.
- Botão "Copiar" e-mail com fallback e `aria-live`, toggle PT/EN persistido.

### CSS (assets/style/style.css)
- Estilos para os elementos novos: status dot, role line, grupos de stack,
  linha de e-mail + botão copiar, bloco de experiência, badge de projeto e nota.
- Contraste: `--text-mid` #897d6c → #a89b86 (4.68 → 6.91) e `--text-dim`
  #4e4740 → #8a8074 (2.07 → 4.87). Todos os textos pequenos passam WCAG AA.
- Botões e links de projeto com alvo ≥24px; `focus-visible` no copiar.
- Scrollbar fina visível no desktop (conteúdo agora excede 900px; esconder
  scrollbar escondia que havia mais conteúdo).
- `prefers-reduced-motion` também desliga o pulso do status dot.

### Validação
| Checagem | Resultado |
|---|---|
| Overflow horizontal 320–1920px | nenhum |
| Toggle EN → textos, title, description, aria-label | ok, persiste após reload |
| Botão copiar | "Copiado ✓" + live region |
| Erros de console | nenhum |
| Tags HTML balanceadas | ok |

### Pendente (precisa de decisão do usuário)
1. Período e empresa na experiência (hoje só "Sistemas em produção").
2. CV em PDF para download — principal CTA que falta.
3. Nenhum projeto web/Go API em destaque, apesar do posicionamento Full Stack/Frontend.
4. `og.png` ainda com a copy antiga ("focado em sistemas simples").

---

## Iteração 11 — 2026-11-17 (vitrine técnica: auditoria, CI e README)

### Auditoria
- Varredura de segredos no Working Tree e em todo o histórico (`git log -p`, 14 arquivos
  históricos): nenhuma chave, token, DSN, senha, IP interno ou `.env` jamais comitado.
- `.gitignore` passou a cobrir `.env*` (com exceção de `.env.example`), `node_modules/`,
  `dist/`, `build/`, `coverage/`, bancos locais (`*.db`, `*.sqlite*`), `Thumbs.db` e
  artefatos de teste.
- E-mail e perfis sociais permanecem: são contato público intencional do portfólio.

### Verificação
- `html-validate@9` sobre `index.html` e `assets/og-card.html`, configurado em
  `.htmlvalidate.json` (`void-style` e `doctype-style` desligados: formatação é do Prettier).
- `scripts/check-assets.mjs` resolve todos os `href`/`src`/`url()` locais e falha em
  referência quebrada. Testado com caminho inválido (exit 1) e com o estado atual (exit 0).
- `make check` encadeia os dois; `.github/workflows/ci.yml` roda o mesmo em push/PR.

### Correções vindas do lint
- `aria-label="Stack"` em `<div>` sem role → `role="group"`, para que leitores de tela
  realmente anunciem o agrupamento.
- `&` cru em texto (`Desenvolvimento & Automação`, `Formação & Contato`) → `&amp;`.

### Documentação
- `README.md` reescrito: problema resolvido, decisões técnicas reais, instalação em um
  comando, tabela de comportamentos observáveis, limites da verificação.
- `analysis.md` sincronizado com o estado atual (números de linha, JS de i18n, CI, riscos).

---

## Iteração 12 — 2026-11-18 (verificação de i18n e imagens sincronizadas)

### Verificação nova
- **`scripts/check-i18n.mjs`** (76 linhas): exige o gêmeo preenchido para todo
  atributo `data-*-pt`/`data-*-en`. Uma tabela `PAIRS` é a única fonte de verdade,
  então um sufixo novo (`data-copied-*`) não pede bloco de código novo. Saída aponta
  `arquivo:linha` do atributo e diferencia valor vazio de atributo ausente.
- **`Makefile`**: alvo `i18n`; `check` passou a rodar `lint`, `assets` e `i18n`.
- **`.github/workflows/ci.yml`**: step `Check translation pairs` depois de assets.

### Imagens
- **`assets/og-card.html`**: copy alinhada ao posicionamento atual ("Do banco SQL à
  interface, ferramentas para sistemas em produção") e stack corrigida (Go,
  JavaScript, TypeScript, Vue, React, SQL / Oracle). Ganhou
  `<meta name="robots" content="noindex">`, fechando a pendência de indexação.
- **`assets/images/og.png`** regerada a partir do card, em 1200×630, 599KB.
- **`docs/screenshots/`**: desktop 1280×1300 e mobile 390×844, em JPEG (160KB e 35KB).
  O PNG equivalente do desktop tinha 1,07MB por causa da textura de grain, então a
  conversão foi por tamanho, não por gosto.

### README
- Placeholders `TODO screenshot` trocados pelas imagens reais.
- `make i18n` documentado, estrutura atualizada com `docs/` e os dois checkers.
- Comando de regeração das três imagens (Chrome headless por viewport).
- Afirmação de "cabe sem scroll" corrigida: media o overflow e o número real entrou
  no lugar.

### Medições de overflow (2026-11-18)

| Viewport | scrollHeight | overflowY |
|---|---|---|
| 1920×1080 | 1293 | 213 |
| 1440×900 | 1293 | 393 |
| 1366×768 | 1183 | 415 |
| 1280×800 | 1183 | 383 |
| 390×844 | 2280 | 1436 |

Nenhum overflow horizontal em nenhum tamanho (`scrollWidth` 10px menor que
`innerWidth` por causa da scrollbar).

### Validação
- `node scripts/check-i18n.mjs`: 26 elementos traduzíveis, exit 0.
- Fixture quebrada: `data-en` vazio em `<h2>Sobre</h2>` → `index.html:224: data-pt sem
  data-en (valor vazio)`, exit 1; arquivo restaurado com md5 idêntico.
- `make check`: exit 0 (html-validate, assets 7 caminhos, i18n 26 elementos).
- Asset `og.png` conferido em 1200×630 por leitura do header PNG.

---

## Iteração 11 — 2026-11-19 (conversão A + credibilidade B)

### CV e contato
- `assets/cv/leonam-duarte-cv-dev-jr-2026.pdf` adicionado (cópia do CV enviado).
- Botão "Baixar CV" na sidebar e no fecho, com atributo `download` e rótulo PT/EN.
- Fecho virou bloco de contato real: e-mail (mailto) e LinkedIn, além do CV.
- Formação detalhada: ADS (2º semestre), Full Stack Jr. 260h (Codifica+ / +praTi, 11/2025) e Técnico em Eletrônica (SENAI).

### Experiência
- Empresa e período: Inova Sistemas Eletrônicos, 04/2022 — 11/2026.
- Bullets reescritas com escopo real: automação de ordens em Go, integração de 3 setores, widgets/consultas Oracle, testes em JavaScript, backup offsite com GPG e causa-raiz em hardware/firmware.
- "Histórico anterior" compacto: Saluto (2021–2022), Vertex (2017–2021) e Inova (2014–2016).

### Projetos
- Novo card "Lista de Presentes" (React/Web, Pix QR), marcado como privado por não ter repositório público.
- pomotui desce para a nota de utilitários, junto de matteblack e dotfiles.
- Stack do site alinhada ao CV: sai Vue, entram React Native, Node.js e Docker.

### Metadados
- `description`, `og:description`, JSON-LD (`knowsAbout` + `hasCredential`) e textos do JS atualizados.
- `og.png` regerado a partir de `og-card.html` com a nova copy (nome, cargo e disponibilidade).

### Validação
| Checagem | Resultado |
|---|---|
| 46 nós traduzíveis com par PT/EN, sem vazio ou divergência | ok |
| Overflow horizontal 320–1920px | nenhum |
| Links locais (CV, CSS, og.png) servidos por HTTP | 200 |
| Erros de console | nenhum |
| Tags HTML balanceadas | ok |
| `og.png` 1200×630 | ok |

### Pendente
1. Link ou demo pública da Lista de Presentes (hoje "Privado").
2. Print stylesheet e self-host das fontes.

---

## Iteração 13 — 2026-12-03 (tema claro/escuro seguindo o sistema)

### O que mudou
- `:root` passou a uma tabela única de tokens com `light-dark(light, dark)` e `color-scheme: light dark`. Sem escolha salva, o tema segue `prefers-color-scheme` e continua seguindo quando o SO muda.
- Botão de tema no rodapé, ao lado do seletor de idioma, alterna claro/escuro e grava `bashln-theme` em `localStorage`. Valor salvo vence o sistema.
- Bootstrap síncrono no `<head>`, antes do stylesheet, aplica `data-theme` quando há valor salvo. Elimina flash de tema errado no reload.
- `meta[name=theme-color]` duplicado por media query (`#121110` escuro, `#f6f2ea` claro); o script sincroniza `media` e `content` com o tema ativo e cacheia o esquema de cada meta em `data-scheme`, porque `media` é reescrito a cada toggle.
- `aria-label` do botão nomeia a ação no idioma ativo (`Ativar modo claro` / `Switch to dark mode`) e troca a cada toggle.
- `.lang-toggle` foi envolvido em `.meta-actions` para dividir a linha com o botão de tema.

### Decisão: `light-dark()` com fallback
Um único bloco de tokens com `light-dark()` evita duplicar o mapa inteiro de cores em dois seletores (`[data-theme=light]` / `[data-theme=dark]`) que precisariam ser editados em sincronia. `color-scheme` resolve o valor e também acerta controles nativos (scrollbar, form controls). O bloco `@supports not (color: light-dark(#fff, #000))` repete a paleta escura original para navegadores sem a função, então a página continua legível em vez de herdar valores inválidos.

Quatro tokens extras (`--accent-line-mid`, `--accent-line-emphasis`, `--accent-wash-emphasis`, `--wash-mid`) mantêm os alfas do tema escuro idênticos. O mapeamento direto colapsaria 0,45→0,38, 0,7→0,6, 0,18→0,16 e 0,05→0,04; os tokens extras evitam essa diferença.

### Paleta clara e contraste medido
Fundo `#f6f2ea`. Contraste WCAG calculado sobre ele:

| Token | Cor | Contraste |
|---|---|---|
| `--text` | `#211e19` | 14.87:1 |
| `--text-mid` | `#57503f` | 7.17:1 |
| `--text-dim` | `#6b6457` | 5.25:1 |
| `--accent` | `#855318` | 5.79:1 |
| `--accent-hover` | `#6d4615` | 7.41:1 |
| `--status` | `#4e7a35` | 4.52:1 |

Todos passam AA. A paleta escura não mudou de valor computado; os literais antigos viraram tokens equivalentes.

### Rejeitado
- Blocos de token duplicados por tema: dobra a manutenção e desincroniza na primeira cor nova.
- Tema só em JS, aplicando estilos inline: perde `prefers-color-scheme` antes do script, perde `color-scheme` nativo e cria flash.

### Verificação
- `make check`: html-validate, assets e i18n verdes.
- `bin/trust-check .`: sem regressão contra o baseline.
- Sem literal de cor fora de `:root`, do bloco `@supports` e da textura de grão.

---

## Iteração 14 — 2026-12-03 (vitrine de apps)

### O que mudou
- A seção Projetos virou Trabalho e ganhou uma grade bento. MeuGasto ocupa a largura toda com três telas reais; tcg-colecao e zelo ficam lado a lado com carrossel próprio; ecorota e Lista de Presentes entram como cards compactos.
- Cada app tem ícone SVG, frase de valor, stack curta, links `Abrir app` e `Código`, e uma cor de identidade aplicada só no bloco do ícone.
- O carrossel usa trilho com `scroll-snap`, setas de 24px, contador `1/3`, teclado (setas, Home, End) e nenhum autoplay.
- Trabalho passou para antes de Experiência, e Sobre foi para depois. A sidebar ganhou uma linha de navegação que marca a seção ativa com `IntersectionObserver`.
- Reveal por scroll só existe quando o JavaScript marca `<html class="js-reveal">`. Sem script, todo o conteúdo continua visível.
- `alt` das capturas entrou no i18n por `data-alt-pt`/`data-alt-en`.
- O card social foi refeito com uma moldura de telefone exibindo a tela inicial do MeuGasto.

### Decisão: carrossel nativo com JS de reforço
O trilho rola, encaixa e funciona sem JavaScript. O script só adiciona setas, contador e teclado, então uma falha de script não esconde captura nem trava navegação. O índice sai da fração de scroll (`scrollLeft / maxScroll`), não do número de slides, porque em 1440px duas telas e meia ficam visíveis e um passo por slide nunca alcançaria o fim.

### Capturas
Dez imagens convertidas para WebP 540x1200, qualidade 0.82, entre 20KB e 75KB, cerca de 340KB no total. Fontes: `meugasto`, `tcg-colecao` e `zelo`, com dados de exemplo. ecorota ficou sem carrossel porque a tela atual mostra aviso de permissão de localização e estado vazio.

### Rejeitado
- Autoplay: distrai, quebra leitor de tela e envelhece rápido.
- Lightbox ou modal: esconde a prova atrás de um clique.
- Palco único com abas por app: reduz a vitrine a um app por vez.
- Carrossel de tela cheia como hero: empurra nome, disponibilidade e CV para baixo.

### Verificação
- `make check` verde: html-validate, 19 referências de asset e 85 pares de tradução.
- Playwright, 25 checagens: ordem das seções, links dos três sites, 10 capturas, carrossel por clique e teclado, pontas desabilitadas, `alt` e `aria-label` traduzidos, navegação ativa, movimento reduzido, sem JavaScript, mobile 390px sem overflow.
- Paridade do tema escuro mantida; nenhum token antigo mudou.


---

## Iteração 15 — 2026-12-03 (nota técnica e impressão)

### O que mudou
- Cada app ganhou uma nota técnica em `<details>`, com o problema de engenharia concreto daquele projeto. MeuGasto fala da estratégia por estado da NFC-e e do bloqueio de redirect; tcg-colecao fala da convergência Room/IndexedDB; zelo fala da janela de descanso com notificações locais; ecorota fala do score explicável.
- `beforeprint` abre todas as notas, e `@media print` remove carrossel, botões de copiar e baixar CV, tema e idioma, evitando PDF com conteúdo escondido ou peso inútil.
- O texto da nota é extraído dos READMEs dos próprios apps, sem inventar métrica.

### Verificação
- `make check`: 93 pares de tradução, 20 referências de asset.
- Playwright: 4 notas, abre e fecha por teclado, texto em PT e EN, PDF gerado com as notas abertas.
- Nenhum framework, nenhum script novo de build.
