---
name: FutStats
description: Futebol do dia, ao vivo e em tabela, com direção visual Broadcast Precision e degradês sutis nas cores de cada clube.
colors:
  stadium-obsidian: "#080a0e"
  carbon-panel: "#10141b"
  carbon-raised: "#161c26"
  grid-line: "#212a38"
  grid-strong: "#324055"
  chalk: "#f2f5fa"
  chalk-dim: "#92a0b5"
  chalk-muted: "#76859b"
  signal-lime: "#c8f135"
  signal-ink: "#080a0e"
  trophy-gold: "#f5b301"
  flare-red: "#ff3b4e"
  highlights-red: "#dc2626"
  crest-plate: "#edf1f7"
  live-win: "#6ee7b7"
  live-draw: "#fde047"
  live-lose: "#fda4af"
  club-fallback: "#1d2a45"
typography:
  display:
    fontFamily: "Big Shoulders Display, sans-serif"
    fontSize: "24px"
    fontWeight: 800
    letterSpacing: "0.03em"
    lineHeight: 1.14
  score:
    fontFamily: "Big Shoulders Display, sans-serif"
    fontSize: "62px"
    fontWeight: 900
    lineHeight: 0.95
  title:
    fontFamily: "Big Shoulders Display, sans-serif"
    fontSize: "21px"
    fontWeight: 800
    letterSpacing: "0.04em"
  body:
    fontFamily: "Space Grotesk, system-ui, -apple-system, Segoe UI, sans-serif"
    fontSize: "14px"
    fontWeight: 400
  team-label:
    fontFamily: "Space Grotesk, system-ui, sans-serif"
    fontSize: "14px"
    fontWeight: 600
  mono:
    fontFamily: "JetBrains Mono, monospace"
    fontSize: "12px"
    fontWeight: 600
rounded:
  bar: "6px"
  row: "8px"
  card: "14px"
  hero: "14px"
  pill: "8px"
spacing:
  row-gap: "4px"
  row-pad: "10px 14px"
  card-pad: "16px 18px"
  page-gutter-mobile: "12px"
  page-gutter: "28px"
components:
  tab-active:
    backgroundColor: "{colors.signal-lime}"
    textColor: "{colors.signal-ink}"
    rounded: "7px"
  card:
    backgroundColor: "{colors.carbon-panel}"
    rounded: "{rounded.card}"
    padding: "{spacing.card-pad}"
  match-row:
    textColor: "{colors.chalk}"
    typography: "{typography.team-label}"
    rounded: "{rounded.row}"
    padding: "{spacing.row-pad}"
  club-bar:
    textColor: "{colors.chalk}"
    rounded: "{rounded.bar}"
  league-header:
    backgroundColor: "{colors.carbon-raised}"
    textColor: "{colors.chalk}"
    typography: "{typography.title}"
---

# Design System: FutStats — Broadcast Precision

## Overview

**Creative North Star: "Broadcast Precision"**

FutStats combina precisão de telemetria de transmissão esportiva internacional com a identidade viva dos clubes. A base é carbono fosco arquitetônico (`#080a0e` / `#10141b`) com grade de 1px (`#212a38`) e zero papel de parede fotográfico. As cores de cada clube entram como **degradês atmosféricos sutis** (`color-mix` de 24–34% sobre `#10141b`) nos destaques do dia, linhas de partida, tabelas de classificação e perfis — preservando o reconhecimento instantâneo de cada time com contraste AAA e leitura confortável em sessões longas.

## Colors

- **Carbono & Grade:** `#080a0e` (fundo), `#10141b` (cartões), `#161c26` (cabeçalhos e superfícies elevadas), `#212a38` / `#324055` (bordas 1px).
- **Sinalização (`signal-lime`):** `#c8f135` com tinta escura `#080a0e` (>14:1 de contraste) para aba ativa, filtros ativos, foco de teclado e barra de progresso de 15s.
- **Ao Vivo (`flare-red`):** `#ff3b4e` para partidas em andamento e alertas de erro.
- **Cores dos Clubes:** geradas em tempo de execução por `public/js/team-colors.js` (`--h1`/`--a1`, `--c1`/`--c2`) e aplicadas como degradês sutis sobre `#10141b`:
  - **Heróis:** `linear-gradient(115deg, color-mix(in srgb, var(--h1) 34%, #10141b) 0%, #10141b 36%, #10141b 64%, color-mix(in srgb, var(--a1) 34%, #10141b) 100%)`
  - **Linhas de partida:** `26%` de mistura nas laterais convergindo para `#10141b` no placar central.
  - **Linhas da tabela:** `28%` à esquerda (`--c1`) suavizando via `14%` (`--c2`) até `#10141b` na direita (e mantido na célula fixa mobile, garantindo contraste ≥ 9:1 mesmo para clubes amarelos ou celestes).
- **Placa de escudos (`crest-plate`):** `#edf1f7` atrás de logos de competições para impedir que escudos escuros desapareçam sobre superfícies escuras.

## Typography

- **Display & Placares:** `Big Shoulders Display` (700/800/900), `line-height: 1.14` (`1.18` no celular) para folga completa de acentos em português (`Ã`, `Á`, `Ç`).
- **Interface & Corpo:** `Space Grotesk` (400/500/600/700).
- **Telemetria, Relógios & Tabelas:** `JetBrains Mono` (500/600/700) com `font-variant-numeric: tabular-nums` global em números.

## Layout & Interaction

- **Container editorial:** `max-width: 1420px` centralizado no desktop; `12px` de respiro lateral no celular.
- **Navegação direta:** 4 destinos fixos no desktop e na barra inferior mobile (`Jogos do Dia`, `Ao Vivo`, `Ligas & Copas`, `Seu Time`), busca rápida no topo com atalho `/`, e seletor rápido `‹ Ontem | Hoje | Amanhã ›`.
- **Acessibilidade:** alvos de toque `>= 44×44px` no mobile, divulgação progressiva e auto-save na Central de Notificações, legenda `? Legenda` acionável por toque nas tabelas e respeito integral a `prefers-reduced-motion`.

## Do's and Don'ts

### Do:
- **Do** aplicar cores dos clubes via `color-mix(..., #10141b)` com `teamColorVars`/`matchColorVars` para manter contraste alto sem véus cinzentos.
- **Do** usar `tabular-nums` em placares, relógios, tabelas e métricas.
- **Do** manter placas neutras `#edf1f7` atrás de escudos de competições.

### Don't:
- **Don't** usar `backdrop-filter: blur(...)`, glows neon (`box-shadow: 0 0 ...`) ou papel de parede fotográfico atrás do app.
- **Don't** interromper a primeira visita com modais automáticos; use prompts inline não-bloqueantes.
- **Don't** inventar dados ou mapas de calor sintéticos (`Math.random()`).
