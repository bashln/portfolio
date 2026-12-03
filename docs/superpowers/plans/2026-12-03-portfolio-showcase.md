# Vitrine de apps Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Trocar a lista de texto de projetos por uma vitrine visual de apps, com ícones, capturas reais em carrossel e links para o site de cada app.

**Architecture:** Uma grade bento dentro do `index.html` existente, estilizada com tokens CSS já presentes. O carrossel é um trilho com `scroll-snap` nativo, melhorado por JavaScript vanilla que adiciona setas, contador e teclado. Nenhum framework, nenhum build.

**Tech Stack:** HTML, CSS, JavaScript vanilla. Playwright apenas para verificação local e geração de assets.

**Spec:** `docs/superpowers/specs/2026-12-03-portfolio-showcase-design.md`

## Global Constraints

- Zero dependência de runtime. Um `index.html`, um stylesheet, script inline.
- Toda string visível e todo `alt` novo tem par `data-pt`/`data-en` ou `data-alt-pt`/`data-alt-en`.
- Claro e escuro continuam funcionando, incluindo o seletor manual e `localStorage`.
- `make check` e `bin/trust-check .` verdes ao fim.
- Sem métrica, usuário, download ou prêmio inventado.
- Capturas: 540x1200 WebP, `loading="lazy"`, `decoding="async"`, `width` e `height` declarados.
- Nenhuma captura com dado pessoal identificável.
- `prefers-reduced-motion` desliga reveal e suavidade de scroll.

## Review Focus

- Sem JavaScript: cards, imagens e scroll horizontal continuam visíveis e utilizáveis. O reveal não pode esconder conteúdo.
- Movimento reduzido: nenhuma transição de entrada, setas saltam sem suavidade.
- i18n: trocar PT/EN atualiza textos, `alt`, `aria-label` das setas e contador.
- Mobile 390px: o trilho rola dentro do cartão e a página não ganha overflow horizontal.
- Pontas do carrossel: setas desabilitam no primeiro e no último slide, contador acompanha scroll manual e teclado.

---

### Task 1: Capturas normalizadas

**Files:**
- Create: `assets/apps/meugasto/inicio.webp`, `relatorios.webp`, `comparador.webp`
- Create: `assets/apps/tcg-colecao/inicio.webp`, `colecao.webp`, `cartas.webp`, `perfil.webp`
- Create: `assets/apps/zelo/home.webp`, `card.webp`, `ajustes.webp`

**Interfaces:**
- Produces: caminhos de imagem usados pelo HTML da Task 2. Todos 540x1200, WebP.

- [ ] **Step 1: Converter as capturas**

Origem: `meugasto/docs/screenshots/{inicio,relatorios}.jpg`, `meugasto-pages/site/screenshots/comparador.jpg`, `tcg-colecao/docs/screenshots/{inicio,colecao,cartas,perfil}.jpg`, `zelo/screenshots/{04-polished,02-card,03-settings}.png`.

Converter via Chromium headless e canvas, qualidade 0.82, 540x1200, para os caminhos acima.

- [ ] **Step 2: Verificar dimensões e peso**

Run: `file assets/apps/*/*.webp` e `ls -l`.
Expected: 540x1200 em todos, cada arquivo abaixo de 90KB.

### Task 2: Estrutura e textos

**Files:**
- Modify: `index.html`

**Interfaces:**
- Produces: `section#trabalho`, `#experiencia`, `#sobre`, `#contato`; `.apps`, `.app--feature`, `.app--compact`, `article[data-app]`; `.shots[data-shots] > .shots-track > figure.shot > img`; `.shots-btn[data-dir]`; `.shots-count`; `a[data-nav]`; `[data-reveal]`.

- [ ] **Step 1: Reordenar as seções**

Ordem no `<main>`: Trabalho, Experiência, Sobre, Formação & Contato. Cada `<section class="section">` ganha o id correspondente.

- [ ] **Step 2: Montar a grade de apps**

MeuGasto em `.app.app--feature` com `.app-copy` e `.app-media`. tcg-colecao e zelo em `.app` de uma coluna. ecorota e Lista de Presentes em `.app.app--compact` lado a lado. Nota de ferramentas de terminal depois da grade.

Cada card carrega `data-app`, ícone SVG inline, nome, frase, stack curta, descrição, carrossel quando houver captura, e links `Abrir app` e `Código`.

- [ ] **Step 3: Navegação de seção**

Adicionar `.section-nav` na sidebar, depois do tagline, com quatro links `a[data-nav]`, cada um com par PT/EN.

- [ ] **Step 4: Pares de tradução e alt**

Toda string nova ganha `data-pt`/`data-en`. Todo `img` ganha `data-alt-pt`/`data-alt-en`.

- [ ] **Step 5: Rodar os gates de HTML**

Run: `make lint && make i18n`
Expected: PASS nos dois.

### Task 3: Estilos

**Files:**
- Modify: `assets/style/style.css`

**Interfaces:**
- Consumes: classes da Task 2.

- [ ] **Step 1: Grade e cartões**

`.apps` em duas colunas, `.app--feature` ocupando a linha toda com layout interno de duas colunas, `.app--compact` menor. Em `max-width: 860px`, uma coluna.

- [ ] **Step 2: Visual dos cartões**

Superfície `--card-bg` nova (leve diferença de `--bg`), borda `--border`, raio 8px, padding. Ícone em bloco de 40x40 com `color-mix` da cor do app. `[data-app]` define `--app` com `light-dark()` por app.

- [ ] **Step 3: Carrossel**

`.shots-track` com `display:flex`, `gap`, `overflow-x:auto`, `scroll-snap-type:x mandatory`, `scrollbar-width:none`. `.shot` com `flex:0 0 clamp(120px,34%,190px)`, `aspect-ratio:9/19.5`, moldura, raio 18px, sombra curta. Setas de 24px, desabilitadas com `opacity` e `cursor`. Contador em mono.

- [ ] **Step 4: Navegação e movimento**

`.section-nav` em mono, linha única, item ativo com `aria-current="true"`. Reveal só sob `html.js-reveal`, `[data-reveal]` e `.is-in`. `(prefers-reduced-motion: reduce)` zera transições.

- [ ] **Step 5: Verificar build**

Run: `make lint`
Expected: PASS.

### Task 4: Comportamento

**Files:**
- Modify: `index.html` (script inline)

**Interfaces:**
- Consumes: markup da Task 2.
- Produces: `initShots()`, `initReveal()`, `initNav()`; tradução de `alt` dentro de `apply(lang)`.

- [ ] **Step 1: Carrossel**

Para cada `[data-shots]`: setas rolam um slide, contador atualiza em `scroll`, pontas desabilitadas, teclado ArrowLeft/ArrowRight/Home/End. `aria-live="polite"` no contador. `behavior: 'smooth'` só sem `prefers-reduced-motion`.

- [ ] **Step 2: Reveal**

Se `IntersectionObserver` existir, adicionar `js-reveal` ao `<html>`, observar `[data-reveal]`, adicionar `.is-in` com atraso por índice e parar de observar.

- [ ] **Step 3: Seção ativa**

Observar as quatro seções e marcar `aria-current="true"` no link correspondente.

- [ ] **Step 4: Alt traduzido**

Em `apply(lang)`, percorrer `[data-alt-pt][data-alt-en]` e definir `alt` com `dataset.altPt` ou `dataset.altEn`.

- [ ] **Step 5: Verificar sintaxe e gates**

Run: extrair o script inline para `/tmp/portfolio-inline.js` e `node --check`, depois `make check`.
Expected: sem erro de sintaxe, gates verdes.

### Task 5: Cartão social

**Files:**
- Modify: `assets/og-card.html`
- Modify: `assets/images/og.png`

- [ ] **Step 1: Compor o cartão**

Fundo warm graphite, nome, cargo, linha "3 apps Android · código aberto", e uma moldura de telefone com `assets/apps/meugasto/inicio.webp` ao lado da tipografia.

- [ ] **Step 2: Renderizar e conferir**

Renderizar 1200x630 via Chromium headless para `assets/images/og.png`.
Expected: dimensões corretas, texto legível, telefone sem corte, abaixo de 700KB.

### Task 6: Documentação

**Files:**
- Modify: `README.md`, `analysis.md`, `CHANGES.md`

- [ ] **Step 1: Atualizar**

README descreve a vitrine e o carrossel. `analysis.md` lista hotspots novos, incluindo o contrato `data-shots` e o par de `alt`. CHANGES registra a iteração com as decisões e o que foi rejeitado.

### Task 7: Verificação final

- [ ] **Step 1: Gate**

Run: `make check && bin/trust-check .`
Expected: PASS.

- [ ] **Step 2: Playwright**

Cobrir claro e escuro, 1440 e 390, setas, contador, teclado, pontas, `prefers-reduced-motion`, ausência de overflow, i18n de `alt` e `aria-label`. Expected: todas as asserções passam.

- [ ] **Step 3: Aparelho real**

Servir o site, abrir no Galaxy A32 via adb, conferir os dois temas, o swipe e o toque nas setas. Capturas de conferência.

- [ ] **Step 4: Commit final e PR**

Commit único por task, PR para `main`, CI verde.
