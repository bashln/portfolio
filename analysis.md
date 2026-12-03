# Analysis

## Overview
Portfolio pessoal single-page em HTML5 e CSS puro, sem build step. Objetivo: converter visita de recrutador em contato. A prova visual vem primeiro: a seção Trabalho abre com apps reais, capturas e link para o site de cada um, antes da experiência e do texto biográfico.

## Structure
- `index.html` — página única, conteúdo bilíngue via atributos `data-pt` / `data-en`
- `assets/style/style.css` — tokens, layout split, grade de apps, carrossel, responsivo e utilitários
- `assets/apps/<app>/*.webp` — capturas 540x1200 usadas no carrossel
- `assets/cv/leonam-duarte-cv-dev-jr-2026.pdf` — CV para download
- `assets/og-card.html` + `assets/images/og.png` — card social 1200×630
- `assets/images/` — favicons e apple-touch-icon
- `CHANGES.md` — histórico de iterações
- `README.md` — uso e atualização

## Hotspots
- Tradução em runtime: `apply(lang)` percorre `[data-pt][data-en]` e `[data-aria-pt][data-aria-en]`; qualquer texto novo precisa dos dois atributos.
- Texto dentro de elementos traduzidos não pode ter markup aninhado — o `textContent` apaga. Use nós separados (ex.: `<strong data-pt…>` + `<span data-pt…>`).
- Layout: grid de duas colunas, sidebar sticky; quebra em 860px. Conteúdo passou de 900px de altura, então a página rola.
- Contraste sobre `--bg`: tema escuro — `--text` 12.7:1, `--text-mid` 6.9:1, `--text-dim` 4.9:1; tema claro sobre `#f6f2ea` — `--text` 14.87:1, `--text-mid` 7.17:1, `--text-dim` 5.25:1, `--accent` 5.79:1. Todos passam AA.
- Carrossel: contrato em `.shots[data-shots] > .shots-track > figure.shot`, com `.shots-btn[data-dir]` e `.shots-count`. O índice sai de `scrollLeft / (scrollWidth - clientWidth)`, então funciona com 2 ou 3 telas visíveis.
- Reveal: só ativa quando o JavaScript adiciona `js-reveal` ao `<html>`. Sem script, nada fica oculto.
- Ordem das seções: Trabalho, Experiência, Sobre, Contato. A navegação da sidebar depende dos ids `#trabalho`, `#experiencia`, `#sobre` e `#contato`.
- `alt` das capturas usa `data-alt-pt`/`data-alt-en` e é aplicado dentro de `apply(lang)`.
- Nota técnica de cada app fica em `<details class="app-note">`, sem JavaScript. `beforeprint` abre todas as notas, e `@media print` remove carrossel, botões e controles.
- CV e links externos usam caminho relativo; funciona em GitHub Pages e em `file://`.

## Risks
- Conteúdo duplicado em PT e EN no HTML: edição precisa tocar os dois.
- `assets/og-card.html` é fonte do `og.png`; mudar copy exige re-render manual do PNG.
- Dependência de Google Fonts (3 famílias) — bloqueia primeiro paint se a rede falhar; CSS já declara fallbacks.
- Peso das capturas: 10 WebP somam cerca de 340KB. Todas usam `loading="lazy"`, mas a primeira dobra baixa as do MeuGasto.
- Capturas de apps podem mostrar dado de exemplo. Antes de trocar uma imagem, conferir se não há compra, rotina ou coleção identificável.

## Invariants
- Zero dependências de build e zero framework.
- Um único `index.html` público.
- Toda string visível tem par PT/EN e `aria-label` traduzido quando aplicável.
- Toda captura tem par `data-alt-pt`/`data-alt-en`.
- Nenhum carrossel tem autoplay.

## Recommended Next Steps
- Print stylesheet para recrutador que imprime em PDF.
- Self-host das fontes para cortar requests de terceiros.
- Lighthouse/axe automatizado no CI.
