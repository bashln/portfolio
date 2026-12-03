# Portfólio: vitrine de apps com carrossel

Data: 2026-12-03
Status: proposta, aguardando aprovação

## Intent

O portfólio atual prova competência com texto. A seção de projetos é uma lista de quatro parágrafos que manda para o GitHub. Para um desenvolvedor júnior desempregado, isso perde a venda mais forte que ele tem: três apps Android reais, com site próprio, capturas reais e código aberto.

O objetivo é transformar a entrada do site em uma vitrine de produto: o recrutador vê um app funcionando antes de ler qualquer parágrafo, e consegue abrir o site de cada app em um clique.

## Por que agora

A pessoa está em busca de vaga e o portfólio é a porta de entrada. O material já existe e está pronto: MeuGasto, tcg-colecao e zelo têm site público no GitHub Pages, capturas de tela e repositórios públicos. Falta apresentação.

## Goals

- Prova visual acima da dobra no desktop: o primeiro app aparece com captura real antes do primeiro scroll.
- Cada app tem cartão com ícone, uma frase, stack, carrossel de capturas e dois links: site do app e código.
- O app web privado continua na página, em uma faixa compacta sem captura, para não perder a única prova de React e API REST.
- A página continua sem build, sem framework e sem dependência de runtime.
- Claro e escuro continuam funcionando, incluindo o seletor manual já implementado.
- Mobile com o mesmo conteúdo, carrossel por swipe, sem overflow.
- Acessibilidade: carrossel navegável por teclado, botões rotulados, movimento desligado com `prefers-reduced-motion`.

## Non-goals

- Não é um blog, nem uma timeline de carreira.
- Não inventa métricas, downloads, usuários ou prêmios.
- Não inclui app sem material visual honesto. ecorota entra como cartão menor, sem carrossel.
- Não troca a identidade visual existente por um template genérico.

## Anti-goals

- Carrossel com autoplay. Distrai, quebra leitor de tela e envelhece rápido.
- Modal ou lightbox escondendo a prova atrás de clique.
- Framework só para animar. Enfraquece o argumento do próprio portfólio.
- Screenshot de app com dado pessoal real.
- Excesso de efeito: parallax pesado, cursor customizado, texto que persegue o scroll.

## Constraints

- HTML, CSS e JavaScript vanilla, um `index.html`, um stylesheet, script inline. Zero dependência.
- i18n por `data-pt` / `data-en`, com par obrigatório. `scripts/check-i18n.mjs` fecha o gate.
- `html-validate`, `check-assets` e `trust-check` continuam verdes.
- Capturas com a mesma proporção em todos os cartões. Origem: 720x1600 ou 899x2000, normalizadas para 540x1200 WebP.
- Conteúdo dos apps: MeuGasto com capturas claras, tcg-colecao com capturas escuras, zelo com capturas claras. Um tema por app dentro do carrossel.
- O cartão social `assets/og.png` precisa ser regerado para refletir a nova entrada.

## Approaches

### A. Bento de apps com filmstrip inline (escolhido)

Grade assimétrica. MeuGasto ocupa a largura toda como app principal, com texto à esquerda e três telas à direita. tcg-colecao e zelo ficam lado a lado, cada um com palco de captura e setas. ecorota entra como faixa compacta. Abaixo, uma linha para ferramentas de terminal.

Vantagens: mostra todos os apps de uma vez, dá hierarquia ao mais completo, o carrossel é um detalhe dentro do cartão e não um evento. Funciona sem JavaScript: as capturas ficam em um trilho com scroll horizontal nativo, e as setas só melhoram.

Custo: precisa de capturas consistentes e de um grid que não quebre em 860px.

### B. Palco único com abas por app

Um palco grande no topo, abas com ícones trocando app, painel de texto ao lado.

Vantagens: impacto visual alto, muito usado em landing de produto.

Custo: esconde dois apps atrás de clique. Recrutador que não interage vê um app só. Rejeitado por isso.

### C. Carrossel de tela cheia como hero

Uma faixa horizontal de telas ocupando a primeira dobra, com rolagem.

Vantagens: movimento imediato.

Custo: empurra nome, disponibilidade e CV para baixo, e autoplay manual em carrossel cheio vira ruído. Rejeitado.

## Design

### Estrutura da página

1. Sidebar fixa (mantida): disponibilidade, nome, cargo, frase, navegação de seção em uma linha, stack, botão de CV, links, ano, tema e idioma.
2. `Trabalho`: lead curto de duas linhas e a grade de apps.
3. `Outros trabalhos`: faixa compacta com Lista de Presentes (web, React, Pix, badge Privado, sem captura) e a nota de ferramentas de terminal e temas Linux.
4. `Experiência`: mantida, com o conteúdo atual.
5. `Sobre`: dois parágrafos curtos, eletrônica, ADS, o que constrói.
6. `Formação & Contato`: mantida, com os botões atuais.

Ordem escolhida porque a prova vem antes da biografia. Quem escaneia vê app funcionando; quem lê encontra contexto depois.

### Grade de apps

- Desktop: duas colunas.
  - MeuGasto: largura total, layout interno de duas colunas (texto 40%, capturas 60%).
  - tcg-colecao e zelo: uma coluna cada, texto em cima, capturas embaixo.
  - ecorota: faixa de largura total, sem capturas, badge Pré-alpha, link só para o código.
- Mobile: uma coluna, cartões empilhados, capturas em trilho horizontal.

### Cartão de app

Cabeçalho com ícone SVG desenhado para o app, nome, badge de estado quando houver, e uma frase de valor. Uma linha de stack com três ou quatro tecnologias, não a lista inteira.

Rodapé com dois alvos: `Abrir app` aponta para o GitHub Pages do app, `Código` para o repositório. Ícone de seta externa, `rel="noopener noreferrer"`, `target="_blank"` e texto acessível.

Cada app recebe uma cor de identidade aplicada só no bloco do ícone e no marcador ativo do carrossel, com `color-mix` a 12% de fundo. A paleta quente do site continua mandando no resto.

### Carrossel de capturas

Trilho com `overflow-x: auto`, `scroll-snap-type: x mandatory`, sem barra visível. Cada slide é uma moldura de telefone em CSS: raio 18px, borda de 1px, sombra curta, sem notch falso.

Controles: setas circulares aparecem no hover e no foco no desktop, sempre visíveis no toque. Um contador `1/3` em mono ao lado das setas. Sem autoplay.

Comportamento:

- Setas rolam um slide por clique e desabilitam nas pontas.
- Teclado: setas esquerda e direita quando o trilho tem foco.
- `aria-label` no grupo, `aria-label` nas setas, contador com `aria-live="polite"`.
- `prefers-reduced-motion` troca o scroll suave por salto.
- Sem JavaScript: o trilho continua arrastável e rolável.

### Movimento

- Entrada por `IntersectionObserver`: cartões sobem 12px e aparecem, uma vez, com atraso escalonado por coluna.
- Hover: cartão sobe 2px e a moldura ganha sombra levemente maior.
- Nada anima em loop e nada segue o cursor.
- Tudo desligado em `prefers-reduced-motion: reduce`.

### Navegação de seção

Uma linha mono com `Trabalho · Experiência · Sobre · Contato`, dentro da sidebar. Estado ativo por `IntersectionObserver`. Âncoras com `scroll-margin-top`. No mobile, a linha aparece no topo do conteúdo, não fixa.

### Capturas e dados

- MeuGasto: `inicio`, `compras`, `relatorios` e `comparador`, tema claro.
- tcg-colecao: `inicio`, `colecao`, `detalhe` e `perfil`, tema escuro.
- zelo: `home` com rotina ativa, `card` e `ajustes`, tema claro.
- ecorota: sem capturas. A tela atual mostra aviso de permissão de localização e estado vazio, não vende o produto.
- Nenhuma captura pode conter compra, rotina ou coleção real identificável. As capturas existentes usam dados de exemplo; conferir antes de publicar.

### Conteúdo

Copy nova em PT e EN, específica e sem adjetivo de vitrine. Exemplos de lead:

- PT: "Três apps Android com site próprio, mais um app web privado. Todos construídos por mim."
- EN: "Three Android apps with their own sites, plus a private web app. All built by me."

Nada de "apaixonado por tecnologia", "soluções inovadoras" ou contagem de usuários.

## Riscos

- Capturas de apps em temas diferentes lado a lado podem parecer inconsistentes. Mitigação: mesma proporção, mesma moldura, um tema por app.
- O grid bento quebra fácil em 860px. Mitigação: breakpoint único para uma coluna, testado em 390, 768, 1024 e 1440.
- Peso de imagem. Mitigação: WebP 540x1200, `loading="lazy"`, `decoding="async"`, `width` e `height` declarados.
- O `og.png` desatualizado. Mitigação: regerar a partir de `assets/og-card.html` atualizado.

## Cartão social

Decisão do autor: compor, não só trocar texto. `assets/og-card.html` ganha uma moldura de telefone com a captura `inicio` do MeuGasto ao lado da tipografia atual, fundo warm graphite, nome, cargo e a linha "3 apps Android · código aberto". Render em 1200x630 via Chromium headless, exportado como PNG. QA visual em tamanho real antes de substituir `assets/images/og.png`.

## Verificação

- `make check` e `bin/trust-check`.
- Playwright: claro e escuro, desktop e mobile, carrossel por clique e teclado, contador, setas desabilitadas nas pontas, sem overflow em 390 e 1440, `prefers-reduced-motion` sem animação.
- Aparelho real via adb: Galaxy A32 (`SM-A325M`, `100.119.207.12:33017`), com os quatro apps instalados. Abrir o site, conferir os dois temas e o swipe.
- Conferir cada captura publicada contra dado pessoal.
