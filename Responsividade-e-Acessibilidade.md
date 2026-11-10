# Responsividade e acessibilidade

A interface foi pensada para pessoas de todas as idades, no celular e no computador. Esta página resume os cuidados que estão no código.

## Breakpoints

O projeto usa os breakpoints padrão do Tailwind CSS 4 (não há breakpoints personalizados em `src/styles.css`):

| Prefixo | A partir de | Uso principal na interface |
|---|---|---|
| (nenhum) | 0 px | Layout do celular: uma coluna, cartões, barra de navegação no rodapé. |
| `sm:` | 640 px | Formulários em duas colunas dentro dos modais; textos um pouco maiores na tela de acesso. |
| `md:` | **768 px** | **Troca principal**: cabeçalho grande com menu, rodapé, tabelas e grades no lugar de cartões; some a barra inferior. O hook `useIsMobile()` usa o mesmo limite. |
| `lg:` | 1024 px | Aparece a **busca do cabeçalho**; grades com mais colunas (painéis em 2 ou 3 colunas). |
| `xl:` | 1280 px | **Nomes completos no menu**, data do sistema e nome do usuário no cabeçalho; grades de 3 ou 4 colunas. |

O conteúdo tem largura máxima de 1280 px (`max-w-[1280px]`).

## Navegação no celular, no tablet e no computador

```mermaid
flowchart LR
    A["Celular<br/>até 767 px"] --> A1["Cabeçalho compacto<br/>+ barra fixa no rodapé"]
    B["Tablet e notebook pequeno<br/>768 a 1279 px"] --> B1["Menu no topo<br/>com nomes curtos"]
    C["Computador<br/>1280 px ou mais"] --> C1["Menu no topo<br/>com nomes completos"]
```

### Celular (até 767 px)
- **Cabeçalho** de 64 px: logo, nome da área ("Área do paciente"), título da tela atual, sino, "Minha conta" e sair. O título usa o `mobileTitle` do item do menu (por exemplo, "Espera" para a Fila de espera).
- **Barra inferior fixa** com os itens do perfil, ícone e nome curto (`short`). Itens marcados `desktopOnly` ficam de fora: Médicos e Horários (recepção), Notificações (médico, que usa o sino) e Especialidades (administrador).
- O conteúdo tem espaço embaixo (`pb-24`) para não ficar escondido atrás da barra.
- Telas trocam tabelas por cartões (Consultas), a grade da agenda por uma linha do tempo (Agenda) e mostram "Carregar mais" no lugar da paginação.

### Tablet e notebook pequeno (768 a 1279 px)
- Cabeçalho grande com o menu horizontal.
- Para o menu caber inteiro, cada item mostra o **nome curto**, o mesmo da barra do celular (por exemplo, "Fila" em vez de "Fila de espera", "Ajustes" em vez de "Configurações"):

```tsx
<span className="xl:hidden">{item.short ?? item.label}</span>
<span className="hidden xl:inline">{item.label}</span>
```

- Se mesmo assim não couber, o menu rola na horizontal sem mostrar barra de rolagem (`.horizontal-nav`).
- A busca do cabeçalho aparece a partir de 1024 px.

### Computador (1280 px ou mais)
- Menu com os nomes completos, data do sistema e nome e cargo do usuário no cabeçalho.

### Tela de acesso
- Altura mínima da tela, **não fixa**: quando o formulário de cadastro não cabe (celular, convênio com carteirinha), a página rola até o botão **Criar conta** (correção da v1.10.2).

## Acessibilidade

### Movimento reduzido
- Com "reduzir movimento" ligado no sistema (`prefers-reduced-motion: reduce`):
  - `src/styles.css` reduz animações e transições a quase zero e desliga a rolagem suave;
  - a animação ao rolar (GSAP) **não roda** (veja [Animações](Animacoes)).

### Semântica e ARIA
| Onde | Cuidado |
|---|---|
| `<html lang="pt-BR">` | Leitores de tela usam a pronúncia em português. |
| Navegação | Menus com `aria-label="Navegação principal"`; abas da tela de acesso com `role="tablist"`, `role="tab"` e `aria-selected`. |
| Botões só com ícone | `aria-label` (Notificações, Minha conta, Sair, Dia anterior, Próximo dia, Gerenciar, Prontuário, Fechar, Mostrar senha...). |
| `Modal` | `role="dialog"` e `aria-modal="true"`, botão Fechar com rótulo. |
| `SiteSelect` | `aria-haspopup="listbox"`, `role="listbox"`, `role="option"` com `aria-selected`, setas do teclado. |
| Calendários | Botões de mês com rótulo; campo de data com `aria-label`; validação com a mensagem do navegador (`setCustomValidity`). |
| Filtros que ligam e desligam | `aria-pressed` ("Mostrar só em aberto", "só não lidas"). |
| Pagamento simulado | Formas de pagamento com `role="radiogroup"` e `role="radio"` com `aria-checked`. |
| Interruptores do administrador | `role="switch"` com `aria-checked`. |
| Erros de formulário | CPF inválido aparece com `role="alert"` e o campo recebe `aria-invalid`. |
| Carregamento | Tela de carregamento com `role="status"`. |
| Busca | Rótulos escondidos visualmente (`sr-only`) nos campos de busca. |
| Ícones decorativos | `aria-hidden` nos ícones dentro dos campos. |

### Foco e teclado
- Campos e listas mostram anel de foco (`focus:ring` / `focus-visible:ring`).
- A busca do cabeçalho abre o primeiro resultado com **Enter** e fecha com **Esc**.
- A lista de seleção foca a opção atual ao abrir e navega com as setas.

### Leitura e tamanhos
- Fontes **Plus Jakarta Sans** (texto) e **Montserrat** (títulos), carregadas do Google Fonts.
- Títulos de página de 26 a 32 px; botões principais de 40 a 48 px de altura no celular; botões da barra inferior com 44 px de altura e 56 px de largura mínima.
- Cores definidas como tokens em `src/styles.css` (formato `oklch`), com pares de fundo e texto para cada tom (`success`/`success-soft`, `destructive`/`destructive-soft` etc.). Os selos de status combinam cor, ponto e texto, sem depender só da cor.
- Datas em formato brasileiro (dd/mm/aaaa) e textos relativos ("Hoje", "Amanhã").

### Prevenção de erros
- Opções indisponíveis não aparecem ou ficam desativadas (dias sem vaga, horários ocupados, botões fora do momento certo).
- Ações destrutivas pedem confirmação (cancelar consulta, excluir paciente ou médico).
- Mensagens explicam o motivo de cada bloqueio (convênio, carteirinha vencida, lista cheia...).
- Máscaras de CPF, telefone e data enquanto se digita.

> A auditoria completa de acessibilidade (WCAG 2.1 AA) está listada como trabalho futuro no README do repositório.
