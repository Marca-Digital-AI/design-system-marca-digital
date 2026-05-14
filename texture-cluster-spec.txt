# Texture Pattern Spec — “Cluster de Quadrados”

## Contexto (Design System base)
- **Skin/Background (dark)**
  - Fundo dominante (Ink 900): `#040E16`
- **Cor do “cluster”**
  - Cluster deve ser **da mesma família** do fundo (mesmo “azul escuro”), **apenas ligeiramente mais claro** que o fundo onde será aplicado.
  - Exemplo que foi usado nos previews para validar: `cluster = #15293B` (tom um pouco mais claro que o fundo).
- **Light (futuro)**
  - Fundo dominante Off-white quente (Bone 100): `#F4F1EA` (e o cluster em tom ligeiramente mais claro correspondente na família de light).
- **Tipografia**
  - Família única: Geist (headings e body).
  - **Proibir mono**: números/versões NÃO podem usar fonte mono.
  - **Proibir itálicos no sistema**.
- **Radius**
  - Radius padrão: **0**.
  - Excepções: **r-3 = 4px** e **r-4 = 6px** (controladas).
- **Gradientes**
  - Gradientes banidos; substituir por textura/seamless pattern modular.
- **Acentos (electric/gold)**
  - Electric/gold só como micro-acento; para a textura base o requisito principal é **cor semelhante ao fundo** (evitar que textura vire dourada/eléctrica dominante).

## Objectivo do pattern
Criar um detalhe visual consistente para substituir gradientes/seamless overlays, inspirado em referências de logos:
- Detalhe de **clusters** de **micro-quadrados** espalhados nas **extremidades/bordas** de conteúdo.
- Propriedades visuais:
  - **3–4 quadrados** por cluster (máximo)
  - **tamanhos ligeiramente variados**
  - **clusters “aleatórios mas ordeiros”**: sem virar grelha, mas com direção coerente
  - **orientação diagonal forte** (~45°), evitando “linha horizontal xadrez”
  - **gap pequeno**: quadrados próximos, sem encostar nem sobrepor
  - **opacidade** dependente do contexto:
    - **background/camuflado**: mais transparente
    - **front (sobre imagem/card)**: mais opaco

## Requisitos funcionais (fechados)
1) **Sem sobreposição**
   - Quadrados **nunca podem intersectar**.
   - Permitir “perto” (gap 4–10px aproximado dependendo da escala), mas sem overlap.
2) **Cluster máximo de 3–4**
   - Nunca renderizar 5+ em um cluster.
3) **Diagonal perceptível**
   - Distribuição de (x,y) deve sugerir linha diagonal (e.g. direção vetorial ~45°), com irregularidade controlada.
4) **Escala por área**
   - “Maior” (hero): cluster pode cobrir até **~1/3 da largura útil do hero** (com possibilidade até ~metade da secção, conforme layout).
   - “Médio grande”, “Médio” e “Pequeno” devem existir como variações.
5) **Opacidade back/front**
   - back.opacity < front.opacity.
6) **Cor semelhante ao fundo**
   - Ex.: fundo `#040E16` → cluster `#15293B` (ou token equivalente), ambos em tom azul escuro.
7) **Motion subtil**
   - Motion sutil e não estático (drift lento). Drift ~1–2px e duração longa (~5–8s) com easing suave.

## Problemas que surgiram nos previews anteriores
- **Sobreposição**: persistiu; necessidade explícita de validação de colisões ao posicionar.
- **Quadrados pareciam pontos**: eram pequenos e/ou espaçados.
- **Espaçamento excessivo**: gaps grandes demais.
- **Diagonal parecia horizontal**: composição “xadrez” em vez de diagonal irregular.
- **Opacidade/camuflagem**: fundo não ficou suficientemente camuflado, front não ficou suficientemente destacado.
- **Cor errada**: versões usaram gold/electric; requisito corrige para “mesma família do fundo”.

## Implementation notes (como codificar o efeito)
A outra IA deve implementar o cluster evitando overlap. Recomenda-se:
1) Definir um cluster “alvo” com N quads (N=3 ou 4) e para cada quad:
   - tamanho (largura/altura) escolhido em uma lista por preset
   - posição (x,y) aproximada ao longo de uma diagonal alvo
2) Aplicar **validação de colisões** (AABB) antes de aceitar posição.
3) Se houver colisão:
   - rejeitar e reamostrar posição (stochastic retry)
   - ou ajustar o gap ao longo da diagonal
4) Renderizar quads com `position:absolute` em um container com `overflow: visible`.
5) Aplicar drift via CSS `@keyframes` usando `translate3d` (sem mudar layout).

### Referência de geometria (diagonal ~45°)
- Aproximar a posição de cada quad pelo parâmetro `t` ao longo de uma direção:
  - `dir = normalize( {x:1, y:1} )`
  - `pos ≈ base + dir*(t) + jitter_perp*
`
- Onde `jitter_perp` é pequeno para criar irregularidade mas manter orientação.

## Parâmetros recomendados (para presets)
- `sizePreset`:
  - `maxLarge`: quads maiores
  - `large`: quads médios grandes
  - `medium`: quads médios
  - `small`: quads pequenos
- `opacityPreset`:
  - `back`: opacidade baixa
  - `front`: opacidade maior
- `colorMode`: `sameFamily` (dark blue lift de 1 nível)
- `motion`:
  - `driftAmp`: 1–2px
  - `duration`: 5–8s

## Snippets de código (como estamos a codificar o efeito nos previews)
Abaixo está o “núcleo” usado nos previews como referência. A outra IA pode usar como ponto de partida, mas deve corrigir o requisito crítico: **não sobrepor**.

### 1) Estrutura HTML/CSS (render com absolute e drift)
```html
<div class="cl-layer" aria-hidden="true">
  <div class="cluster" style="left: ...; top: ...; width: ...; height: ...; --op: var(--op-front); --c: var(--cluster);
  ">
    <div class="q" style="--q: 140px; left: ...px; top: ...px; --dx: 2px; --dy: -1px; --d: 6.2s; --i:0;"></div>
    <div class="q" style="--q: 110px; left: ...px; top: ...px; --dx: -1px; --dy: 1px; --d: 5.8s; --i:1;"></div>
    <!-- ... 3–4 quads no total ... -->
  </div>
</div>
```

```css
.q{
  position:absolute;
  width: var(--q);
  height: var(--q);
  background: var(--c);
  opacity: var(--op);
  border-radius:0;
  animation: drift var(--d) cubic-bezier(.2,.8,.2,1) infinite alternate;
  animation-delay: calc(var(--i) * -110ms);
}
@keyframes drift{
  from{ transform:translate3d(0,0,0); }
  to{ transform:translate3d(var(--dx),var(--dy),0); }
}
```

### 2) Regra de cor (cluster ~ fundo mais claro)
Nos previews:
- fundo: `#040E16`
- cluster: `#15293B`
- opacidade back: ~0.18–0.11
- opacidade front: ~0.30–0.22

### 3) Como evitar sobreposição (AABB collision check)
O preview atual foi manual/estático; para resolver o problema de overlap a IA deve gerar posições e validar:

```js
function intersects(a, b){
  return !(a.x + a.w <= b.x || b.x + b.w <= a.x ||
           a.y + a.h <= b.y || b.y + b.h <= a.y);
}

function placeCluster({N, quads, bounds, gap=4, maxTries=200}){
  // quads: [{size, colorToken}] in ordem, ou permuta
  // bounds: {w,h}
  const placed=[];

  for (let k=0;k<N;k++){
    const {size} = quads[k];

    let ok=false;
    for (let tries=0; tries<maxTries && !ok; tries++){
      // base diagonal placement
      // dir = (1,1) normalized
      const t = (k+1)/(N+1); // distribuição ao longo da diagonal
      const baseX = bounds.w * 0.08;
      const baseY = bounds.h * 0.10;
      const tx = baseX + t*bounds.w*0.75;
      const ty = baseY + t*bounds.h*0.75;

      // add jitter so it looks random but ordered
      const jitterX = (Math.random()-0.5) * bounds.w*0.07;
      const jitterY = (Math.random()-0.5) * bounds.h*0.07;

      const x = Math.max(0, Math.min(bounds.w - size, tx + jitterX));
      const y = Math.max(0, Math.min(bounds.h - size, ty + jitterY));

      const candidate = { x:x+gap, y:y+gap, w:size-2*gap, h:size-2*gap };
      ok = placed.every(p => !intersects(candidate, p));
      if (ok) placed.push({x,y,w:size,h:size});
    }

    if (!ok) {
      // fallback: reduce jitter or gap and retry cluster generation
      return null;
    }
  }

  return placed; // array of {x,y,w,h}
}
```

### 4) Motion drift sem quebrar “no overlap”
Mesmo sem overlap inicial, drift pode causar overlap. Para garantir:
- amplitude de drift precisa ser <= gap real mínimo entre quads
- ou computar drift vetores de forma que não invertam relações de colisão

Guideline:
- se gapMin=6px e driftAmp=1.5px, overlap dificilmente ocorre.

## Contextos de aplicação (presets)
- **Hero**
  - Cluster maior (cobrir até ~1/3 da largura útil do hero)
  - + opcional: cluster médio no canto oposto
  - back opacidade baixa
  - front se existir card/figura: opacidade maior
- **Imagem / frame**
  - Cluster pequeno a médio
  - opacidade front moderada
- **Fundo com texto**
  - Cluster no fundo (camuflado)
  - opacidade mínima e contraste muito baixo

## Checklist de aceitação (para a outra IA)
- [ ] Nenhum quad se sobrepõe (collision validado)
- [ ] Cada cluster tem 3–4 quadrados
- [ ] Quadrados são claramente quadrados (não pontos)
- [ ] Gaps são pequenos e consistentes
- [ ] Direção diagonal é perceptível e não parece grelha horizontal
- [ ] Opacidade back < front
- [ ] Cor do cluster é semelhante ao fundo (dark blue lift)
- [ ] Drift é subtil e não causa colisão visível
- [ ] Pré-visualização em escala real mostra hero + imagem + fundo com texto
