# Frontend Mentor - Solução do Bento Grid

Esta é uma solução para o [desafio Bento Grid do Frontend Mentor](https://www.frontendmentor.io/challenges/bento-grid-RMydElrlOj). Os desafios do Frontend Mentor ajudam você a aprimorar suas habilidades de codificação construindo projetos realistas.

## Sumário

- [Visão geral](#visão-geral)
  - [Captura de tela](#captura-de-tela)
  - [Links](#links)
- [Meu processo](#meu-processo)
  - [Ferramentas utilizadas](#ferramentas-utilizadas)
  - [O que aprendi](#o-que-aprendi)
  - [Desenvolvimento futuro](#desenvolvimento-futuro)
  - [Recursos úteis](#recursos-úteis)
- [Autor](#autor)

## Visão geral

### Captura de tela

| Mobile                             | Desktop                              |
| ---------------------------------- | ------------------------------------ |
| ![Mobile](./mobile-screenshot.jpg) | ![Desktop](./desktop-screenshot.jpg) |

### Links

- URL da solução: [https://github.com/Davilla07/Bento-Grid-Challenge.git](https://github.com/Davilla07/Bento-Grid-Challenge.git)
- URL do site ao vivo: [https://davilla07.github.io/Bento-Grid-Challenge/](https://davilla07.github.io/Bento-Grid-Challenge/)

## Meu processo

### Ferramentas utilizadas

- HTML5 semântico (<main>, <section>, <article>, atributos ARIA)
- Variáveis CSS (sistema de design tokens profissional)
- Flexbox (layouts internos dos cards)
- CSS Grid Layout com grid-template-areas (reordenamento responsivo)
- Workflow mobile-first com reordenamento visual
- Função clamp() para tipografia fluida
- Google Fonts (DM Sans)
- Metodologia BEM completa (estrutura bloco\_\_elemento--modificador)

## O que aprendi

Este projeto representou um salto significativo na minha jornada com CSS Grid avançado e arquitetura de código profissional. Aqui estão meus principais aprendizados:

1. Reordenamento visual com grid-template-areas
   Dominei a técnica profissional de reordenar elementos visualmente entre breakpoints sem comprometer a estrutura HTML semântica:

```css
/* Layout mobile (ordem semântica) */
.bento {
  display: grid;
  grid-template-columns: 1fr;
  grid-template-areas:
    "hero"
    "platforms"
    "consistent"
    "schedule"
    "followers"
    "growth"
    "create"
    "ai";
}

/* Layout desktop (reordenamento visual) */
@media (min-width: 900px) {
  .bento {
    grid-template-columns: repeat(4, 1fr);
    grid-template-areas:
      "create hero hero schedule"
      "create hero hero schedule"
      "create hero hero schedule"
      "create hero hero schedule"
      "create platforms consistent schedule"
      "ai platforms consistent schedule"
      "ai platforms consistent schedule"
      "ai growth followers followers"
      "ai growth followers followers"
      "ai growth followers followers";
  }
}

/* Associação dos elementos às áreas */
.card--hero {
  grid-area: hero;
}
.card--platforms {
  grid-area: platforms;
}
/* ... demais cards ... */
```

## Por que isso importa:

Essa abordagem mantém a acessibilidade perfeita (leitores de tela seguem a ordem lógica do HTML) enquanto alcança layouts visuais complexos. É o padrão profissional usado em ambientes de produção — muito superior a hacks como a propriedade order ou posicionamento absoluto.

2. Sistema profissional de design tokens
   Evoluí meu sistema de variáveis para uma arquitetura de design tokens seguindo padrões da indústria:

```css
:root {
  /* Paleta de cores */
  --purple-500: hsl(256, 67%, 59%);
  --yellow-500: hsl(39, 100%, 71%);

  /* Escala de espaçamento */
  --space-1: 0.5rem;
  --space-2: 1rem;
  --space-3: 1.5rem;
  --space-4: 2rem;

  /* Tokens de layout */
  --radius: 0.75rem;
  --container-w: 1440px;
}
```

## Vantagens:

- Escalabilidade para projetos maiores
- Consistência visual garantida em toda a interface
- Facilidade de manutenção (alterar um token afeta todo o sistema)
- Alinhamento com padrões profissionais de design systems

3. Metodologia BEM aplicada com maestria
   Estruturei o código com uma aplicação impecável da metodologia BEM:

<article class="card card--hero card--bg-purple-500 card--text-white">
  <div class="card__content card__content--center">
    <h1 class="card__title card__title--hero">...</h1>
    <img class="card__img card__img--stars" ...>
    <p class="card__text">...</p>
  </div>
</article>

## Padrões aplicados:

- bloco = .card (componente independente)
- bloco**elemento = .card**content, .card\_\_title (partes do componente)
- bloco--modificador = .card--hero, .card\_\_content--center (variações do componente)

## Benefícios:

- Escalabilidade para projetos complexos
- Previsibilidade na nomenclatura
- Facilidade de manutenção por equipes
- Separação clara entre estrutura e variações

4. Tipografia responsiva com clamp()
   Implementei tipografia verdadeiramente fluida usando a função clamp():

```css
.card__title--hero {
  font-size: clamp(2.3rem, 5vw + 2.1rem, 3.4rem);
  line-height: 0.9;
}
```

## Como funciona:

- clamp(min, preferred, max) define um valor mínimo, preferido e máximo
- O valor "preferred" usa vw para escalar suavemente com a viewport
- Em telas pequenas, usa o valor mínimo; em telas grandes, usa o valor máximo
- Elimina a necessidade de múltiplas media queries para tamanhos de fonte

## Desenvolvimento futuro

## Pontos fortes consolidados:

✅ CSS Grid avançado - Reordenamento visual com grid-template-areas
✅ Arquitetura de código - BEM completo + sistema de tokens
✅ Semântica HTML - Estrutura hierárquica com atributos ARIA
✅ Tipografia responsiva - clamp() para fluidez verdadeira
✅ Mobile-first - Reordenamento sem quebrar acessibilidade

## Áreas para aprimorar nos próximos projetos:

🔧 Transições e animações - Adicionar micro-interações suaves (estados hover/focus)
🔧 Acessibilidade avançada - Testar com leitores de tela, garantir contraste mínimo WCAG AA
🔧 Performance - Otimizar carregamento de fontes (preload), lazy loading de imagens
🔧 Custom Properties avançadas - Variáveis para breakpoints, funções de cor HSL
🔧 Container Queries - Responsividade baseada no container, não viewport

## Próximos conceitos a dominar:

- Pré-processadores CSS (SASS) - Variáveis aninhadas, mixins, funções personalizadas
- Bootstrap - Componentes responsivos e grid system profissional
- Tailwind CSS - Utility-first para desenvolvimento ágil
- Metodologia BEM avançada - Namespaces para componentes complexos
- CSS Container Queries - Responsividade baseada no container
- Transições e animações CSS - Keyframes, timing functions, performance
- Acessibilidade avançada - WCAG 2.1, testes com VoiceOver/JAWS
- Design Systems - Documentação de componentes, tokens escalonáveis

## Recursos úteis

- MDN Web Docs - CSS Grid Layout - Guia completo com exemplos práticos
- CSS-Tricks - Complete Guide to Grid - Referência definitiva para posicionamento
- Google Fonts - DM Sans - Fonte usada no projeto
- BEM Methodology - Guia oficial da metodologia BEM
- MDN - clamp() - Documentação oficial da função clamp()
- WebAIM - ARIA Landmarks - Diretrizes para acessibilidade com ARIA

## Autor

- Frontend Mentor - @Davilla07
- GitHub - @Davilla07
