# Animações

A interface tem uma animação sutil ao rolar a página: cada cartão ou seção **sobe 12 px e aparece** quando entra na tela, uma única vez. Ela foi adicionada na v1.9.0 e usa **GSAP 3.14.2** com o plugin **ScrollTrigger**. Todo o código está em `src/lib/scroll-reveal.ts`.

## Onde é usada

O hook `useScrollReveal` é chamado no `AppShell` (`src/components/app-shell.tsx`), sobre o `<main>` de todas as páginas logadas:

```tsx
const mainRef = useRef<HTMLElement>(null);
useScrollReveal(mainRef, !loading, searchVersion);
// ...
<main key={searchVersion} ref={mainRef}>{children}</main>
```

- `active = !loading`: a animação só começa depois que a tela de carregamento some.
- `resetKey = searchVersion`: quando a busca do cabeçalho recria o `<main>`, a animação recomeça do zero.

A tela de acesso (`/`) não usa esse hook; ela tem animações próprias em CSS (troca das abas Login e Cadastre-se, `auth-slide-left` e `auth-slide-right`).

## Como funciona

```mermaid
flowchart TD
    A[useScrollReveal ativo] --> B{prefers-reduced-motion?}
    B -- sim --> Z[Não anima nada]
    B -- não --> C[Procura blocos: .surface, article, data-reveal]
    C --> D[Ignora os já vistos, os de dentro de janelas e menus, e os internos a outro bloco]
    D --> E{Já ficou para trás na rolagem?}
    E -- sim --> F[Aparece direto]
    E -- não --> G[Esconde: opacidade 0 e 12 px abaixo]
    G --> H[ScrollTrigger.batch: ao entrar em 94% da tela]
    H --> I[Sobe e aparece em 0,45 s, cascata de 0,05 s]
    J[MutationObserver: conteúdo novo] --> C
```

Detalhes:

| Item | Valor |
|---|---|
| Blocos animados | `.surface`, `article` e qualquer elemento com `data-reveal` |
| Nunca anima dentro de | `[role="dialog"]`, `[role="listbox"]`, `[role="menu"]` e `[data-no-reveal]` |
| Bloco dentro de bloco | Só o mais externo anima; o de dentro acompanha |
| Início | Quando o topo do bloco chega a 94% da altura da tela (`start: "top 94%"`) |
| Movimento | `autoAlpha` de 0 para 1 e `y` de 12 para 0, `duration: 0.45`, `ease: "power2.out"` |
| Listas | Aparecem em cascata (`stagger: 0.05`) |
| Repetição | Uma vez só por bloco (`once: true`) |
| Conteúdo que chega depois | Um `MutationObserver` agenda nova busca (com `requestAnimationFrame`) quando entram elementos: dados da API, mais itens da lista, troca de página |

Segurança contra conteúdo invisível:

- O bloco só é escondido no instante em que a animação é preparada; se algo falhar, ele continua visível.
- Ao terminar a animação, as propriedades aplicadas são removidas (`clearProps: "opacity,visibility,transform"`).
- Ao sair da página no meio da animação, a limpeza do hook desliga o observador, mata os triggers e remove as propriedades de todos os blocos.

## Como excluir um bloco da animação

Coloque `data-no-reveal` no elemento (ou em um ancestral dele). Tudo o que estiver dentro fica de fora:

```tsx
<section className="surface" data-no-reveal>
  {/* este cartão e o conteúdo dele não animam */}
</section>
```

Janelas (`Modal`, com `role="dialog"`), listas de seleção (`role="listbox"`) e menus (`role="menu"`) já ficam de fora automaticamente.

## Como incluir um bloco

Elementos com a classe `surface` e as tags `<article>` já entram. Para outro elemento, use `data-reveal`:

```tsx
<div data-reveal>...</div>
```

## Reduzir movimento

Com "reduzir movimento" ligado no sistema operacional ou no navegador (`prefers-reduced-motion: reduce`):

- o hook sai logo no começo e **nada é escondido nem animado**;
- `src/styles.css` também reduz as animações e transições de CSS a quase zero.

Para testar no Chrome: DevTools → menu "⋮" → More tools → **Rendering** → "Emulate CSS media feature prefers-reduced-motion" → `reduce`.

## Usar em outra parte do código

```tsx
import { useRef } from "react";
import { useScrollReveal } from "@/lib/scroll-reveal";

function MinhaArea() {
  const ref = useRef<HTMLDivElement>(null);
  useScrollReveal(ref);            // active = true por padrão
  return <div ref={ref}>...</div>;
}
```

Assinatura: `useScrollReveal(root, active = true, resetKey?)`. Não aplique o hook em uma área que já está dentro do `<main>` do `AppShell`, para não animar o mesmo bloco duas vezes.
