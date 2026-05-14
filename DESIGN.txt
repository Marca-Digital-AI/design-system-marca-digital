---
version: "1.0"
name: "Marca Digital"
description: "Marca Digital Design System — AI-first brand for PMEs angolanas. Geist single-font system. Ink (deep navy) + Bone (warm off-white) + Gold accent. Clusters as signature decorative element. Zero gradients. Zero mono."
colors:
  ink-950: "#020910"
  ink-900: "#040E16"
  ink-800: "#06121C"
  ink-700: "#0E1F2E"
  ink-600: "#15293B"
  ink-500: "#1A3A52"
  bone-50: "#FBF9F4"
  bone-100: "#F4F1EA"
  bone-200: "#E5E0D2"
  bone-300: "#BDB6A4"
  gold-700: "#9A7E3F"
  gold-500: "#F2DCA1"
  gold-300: "#FBEFC8"
  electric: "#DAF1F9"
  cluster-dark: "#15293B"
  cluster-light: "#DDD8CE"
typography:
  display:
    fontFamily: "Geist"
    fontSize: "9.5rem"
    fontWeight: 600
    lineHeight: 0.96
    letterSpacing: "-0.045em"
  h1:
    fontFamily: "Geist"
    fontSize: "5.75rem"
    fontWeight: 600
    lineHeight: 0.96
    letterSpacing: "-0.045em"
  h2:
    fontFamily: "Geist"
    fontSize: "3.75rem"
    fontWeight: 600
    lineHeight: 1.08
    letterSpacing: "-0.025em"
  h3:
    fontFamily: "Geist"
    fontSize: "2.125rem"
    fontWeight: 600
    lineHeight: 1.08
    letterSpacing: "-0.025em"
  h4:
    fontFamily: "Geist"
    fontSize: "1.375rem"
    fontWeight: 600
    lineHeight: 1.08
    letterSpacing: "-0.01em"
  lead:
    fontFamily: "Geist"
    fontSize: "1.25rem"
    fontWeight: 400
    lineHeight: 1.45
  body:
    fontFamily: "Geist"
    fontSize: "1rem"
    fontWeight: 400
    lineHeight: 1.55
  label:
    fontFamily: "Geist"
    fontSize: "0.6875rem"
    fontWeight: 500
    lineHeight: 1.2
    letterSpacing: "0.16em"
  mono:
    fontFamily: "Geist"
    fontSize: "0.875rem"
    fontWeight: 500
    letterSpacing: "0.04em"
    fontFeature: "tnum"
rounded:
  r-1: "0px"
  r-2: "0px"
  r-3: "4px"
  r-4: "6px"
  r-5: "10px"
  r-pill: "999px"
spacing:
  s-1: "4px"
  s-2: "8px"
  s-3: "12px"
  s-4: "16px"
  s-5: "24px"
  s-6: "32px"
  s-7: "48px"
  s-8: "72px"
  s-9: "96px"
  s-10: "144px"
components:
  button-primary:
    backgroundColor: "{colors.bone-100}"
    textColor: "{colors.ink-900}"
    rounded: "{rounded.r-2}"
    padding: "12px"
  button-primary-hover:
    backgroundColor: "{colors.gold-300}"
    textColor: "{colors.ink-900}"
    rounded: "{rounded.r-2}"
    padding: "12px"
  button-ghost:
    backgroundColor: "{colors.ink-700}"
    textColor: "{colors.bone-100}"
    rounded: "{rounded.r-2}"
    padding: "12px"
  button-gold:
    backgroundColor: "{colors.gold-500}"
    textColor: "{colors.ink-900}"
    rounded: "{rounded.r-2}"
    padding: "12px"
  button-pill:
    backgroundColor: "{colors.bone-100}"
    textColor: "{colors.ink-900}"
    rounded: "{rounded.r-pill}"
    padding: "9px"
  chip:
    backgroundColor: "{colors.ink-600}"
    textColor: "{colors.bone-100}"
    rounded: "{rounded.r-2}"
    padding: "4px"
  chip-gold:
    backgroundColor: "{colors.gold-700}"
    textColor: "{colors.bone-100}"
    rounded: "{rounded.r-2}"
    padding: "4px"
  chip-electric:
    backgroundColor: "{colors.ink-700}"
    textColor: "{colors.electric}"
    rounded: "{rounded.r-2}"
    padding: "4px"
  card:
    backgroundColor: "{colors.ink-700}"
    rounded: "{rounded.r-3}"
    padding: "24px"
  card-hover:
    backgroundColor: "{colors.gold-700}"
    textColor: "{colors.ink-900}"
    rounded: "{rounded.r-3}"
    padding: "24px"
  card-light:
    backgroundColor: "{colors.bone-50}"
    textColor: "{colors.ink-900}"
    rounded: "{rounded.r-3}"
    padding: "24px"
  nav:
    backgroundColor: "{colors.ink-900}"
    rounded: "{rounded.r-1}"
    padding: "12px"
  badge-live:
    backgroundColor: "{colors.ink-900}"
    textColor: "{colors.electric}"
    rounded: "{rounded.r-1}"
    padding: "0px"
---

## Overview

Marca Digital é uma marca AI-First para PMEs angolanas. A estética é "Architectural Minimalism meets Journalistic Gravitas" — precisão tipográfica, paleta sóbria de azules e off-whites, e dourado champagne como acento. Os clusters de micro-quadrados são o elemento decorativo de assinatura. Zero gradientes, zero itálico, zero mono.

## Colors

Três famílias: Ink (azules escuros, fundo dominante), Bone (off-whites quentes, secções claras), Gold (champanhe, acento). Electric (branco gelado) é micro-acento pontual para UI AI. Nenhuma cor é decorativa — cada uma tem um papel semântico.

- **Ink 950 (#020910):** Extrema profundidade — overlays, gradiente de sombra.
- **Ink 900 (#040E16):** Fundo hero / full-bleed escuro.
- **Ink 800 (#06121C):** Fundo dominante — o azul escuro base.
- **Ink 700 (#0E1F2E):** Surface elevada — cards, painéis.
- **Ink 600 (#15293B):** Cluster (dark) — quadrado do cluster, ligeiramente mais claro que o fundo.
- **Ink 500 (#1A3A52):** Terciário — bordas subtis, texturas.
- **Bone 50 (#FBF9F4):** Sutilmente mais branco que bone-100.
- **Bone 100 (#F4F1EA):** Secções claras — segunda base.
- **Bone 200 (#E5E0D2):** Bordas em secção clara, divisórias.
- **Bone 300 (#BDB6A4):** Placeholder, disabled state.
- **Gold 700 (#9A7E3F):** Gold em secção clara — texto accent em fundo claro.
- **Gold 500 (#F2DCA1):** Accent principal — usado em fundo escuro (champanhe claro).
- **Gold 300 (#FBEFC8):** Highlight — hover state, brilho.
- **Electric (#DAF1F9):** AI accent micro — badges, live indicators, UI AI.
- **Cluster Dark (#15293B):** Cluster em fundo escuro — ligeiramente mais claro que ink-800.
- **Cluster Light (#DDD8CE):** Cluster em fundo claro — ligeiramente mais escuro que bone-100.

## Typography

Sistema de fonte única: Geist para tudo — headings, body, labels, números. Hierarquia feita por peso (600/500/400) e tamanho, não por família. Proibido: mono, itálico, outras famílias.

- **Display:** Geist 9.5rem, 600. Hero display — frases de impacto máximo. (fluid via CSS clamp in production)
- **H1:** Geist 5.75rem, 600. Headlines principais. (fluid via CSS clamp in production)
- **H2:** Geist 3.75rem, 600. Subtitles de secção. (fluid via CSS clamp in production)
- **H3:** Geist 2.125rem, 600. Títulos de cards e componentes. (fluid via CSS clamp in production)
- **H4:** Geist 1.375rem, 600. Subtítulos dentro de componentes. (fluid via CSS clamp in production)
- **Lead:** Geist 1.25rem, 400. Lead paragraphs — parágrafo de abertura. (fluid via CSS clamp in production)
- **Body:** Geist 1rem, 400. Corpo de texto padrão.
- **Label:** Geist 0.6875rem, 500. Labels, badges, eyebrows — uppercase tracking.
- **Mono:** Geist 0.875rem, 500. Apenas anotações técnicas. Tabular nums.

## Layout

Grid de 1440px max-width com gutter fluido (clamp 1.25rem–3rem). Secções alternam entre fundo escuro (Ink) e claro (Bone). Clusters posicionados nos cantos superiores/diagonais como assinatura decorativa. Navegação sticky com blur backdrop. Footers em bone-100.

Spacing scale:

- **S 1 (4px):** Micro-gap, ajuste fino.
- **S 2 (8px):** Gap interno de componentes.
- **S 3 (12px):** Padding pequeno de card.
- **S 4 (16px):** Padding padrão de card.
- **S 5 (24px):** Padding largo, gap entre elementos.
- **S 6 (32px):** Stack entre grupos.
- **S 7 (48px):** Espaçamento entre secções.
- **S 8 (72px):** Padding grande de hero.
- **S 9 (96px):** Padding colossal — separação forte de secções.
- **S 10 (144px):** Hero vertical centering.

## Elevation & Depth

Sem sombras em produção. Hierarquia comunicada por background tokens (ink-800 vs ink-700) e cor do cluster. Sobreposição subtil com color-mix em hover de cards. Backdrop-blur na navegação (16px).

## Shapes

Zero radius por defeito (r-1, r-2 = 0px). Exceções controladas: r-3 = 4px para cards, r-4 = 6px para botões e inputs, r-5 = 10px para modais, r-pill = 999px para pills/badges.

Rounded scale:

- **R 1:** 0px
- **R 2:** 0px
- **R 3:** 4px
- **R 4:** 6px
- **R 5:** 10px
- **R Pill:** 999px

## Components

Componentes flat sem outline. Estado primário usa bone-100 sobre fundo escuro. Acento gold para CTAs secundárias. Ghost para navegação. Chips para tags e badges. Cards em ink-700 com hover via color-mix. O cluster é um elemento decorativo — nunca funcional.

### button-primary
CTA principal em fundo escuro — bone-100 contrasta com ink-800.

- **backgroundColor:** `{colors.bone-100}`
- **textColor:** `{colors.ink-900}`
- **rounded:** `{rounded.r-2}`
- **padding:** `12px`

### button-primary-hover
Gold-300 mais claro no hover para feedback de interacção.

- **backgroundColor:** `{colors.gold-300}`
- **textColor:** `{colors.ink-900}`
- **rounded:** `{rounded.r-2}`
- **padding:** `12px`

### button-ghost
Navegação e CTAs secundárias — border subtil, sem fill.

- **backgroundColor:** `{colors.ink-700}`
- **textColor:** `{colors.bone-100}`
- **rounded:** `{rounded.r-2}`
- **padding:** `12px`

### button-gold
CTA de destaque — gold-500 dá máxima vibração em fundo escuro.

- **backgroundColor:** `{colors.gold-500}`
- **textColor:** `{colors.ink-900}`
- **rounded:** `{rounded.r-2}`
- **padding:** `12px`

### button-pill
Badges e labels — silhouette mais suave, r-pill.

- **backgroundColor:** `{colors.bone-100}`
- **textColor:** `{colors.ink-900}`
- **rounded:** `{rounded.r-pill}`
- **padding:** `9px`

### chip
Tags e status badges — sem border, cor de fundo translúcida.

- **backgroundColor:** `{colors.ink-600}`
- **textColor:** `{colors.bone-100}`
- **rounded:** `{rounded.r-2}`
- **padding:** `4px`

### chip-gold
Tag de destaque com accent gold.

- **backgroundColor:** `{colors.gold-700}`
- **textColor:** `{colors.bone-100}`
- **rounded:** `{rounded.r-2}`
- **padding:** `4px`

### chip-electric
Badge de status AI/Live — cor electric diferenciada.

- **backgroundColor:** `{colors.ink-700}`
- **textColor:** `{colors.electric}`
- **rounded:** `{rounded.r-2}`
- **padding:** `4px`

### card
Card base escuro — ink-700, hover com color-mix gold.

- **backgroundColor:** `{colors.ink-700}`
- **rounded:** `{rounded.r-3}`
- **padding:** `24px`

### card-hover
Hover do card — gold tint subtil via color-mix.

- **backgroundColor:** `{colors.gold-700}`
- **textColor:** `{colors.ink-900}`
- **rounded:** `{rounded.r-3}`
- **padding:** `24px`

### card-light
Card em secção clara — bone-50, hover gold tint.

- **backgroundColor:** `{colors.bone-50}`
- **textColor:** `{colors.ink-900}`
- **rounded:** `{rounded.r-3}`
- **padding:** `24px`

### nav
Navegação sticky — blur backdrop, border hairline.

- **backgroundColor:** `{colors.ink-900}`
- **rounded:** `{rounded.r-1}`
- **padding:** `12px`

### badge-live
Status indicator animado — dot electric com pulse animation.

- **backgroundColor:** `{colors.ink-900}`
- **textColor:** `{colors.electric}`
- **rounded:** `{rounded.r-1}`
- **padding:** `0px`

## Do's and Don'ts

- Usar gold-500 para o CTA dominante por secção — o olho precisa de um ponto focal.
- Posicionar clusters nos cantos superiores ou diagonais das secções como assinatura decorativa.
- Aplicar backdrop-blur à navegação sticky para profundidade sem sombras.
- Usar bone-100 como cor de fundo em secções alternadas para ritmo visual.
- Manter todos os textos sem itálico — hierarquia por peso e tamanho.
- Não usar gradientes — substituídos por pattern dots e clusters.
- Não usar fonte mono para números ou versões — Geist tabular nums apenas.
- Não misturar r-3 (4px) com r-5 (10px) no mesmo componente — manter consistência.
- Não colocar cluster com opacidade front (< 0.30) sobre texto legível — usar opacidade back.
- Não usar mais do que uma família tipográfica — Geist para tudo.
