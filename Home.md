# Gestão de Consultas: interface web

Wiki da **interface web** da plataforma **Gestão de Consultas**, desenvolvida no Projeto Integrador do SENAI. A interface é o site que pacientes, recepção, médicos e administração usam para agendar e acompanhar consultas. Os dados e as regras de negócio ficam na API REST do projeto (`clinica-backend`); a interface consome essa API com uma sessão autenticada por token.

> Versão documentada: **v1.10.2** (branch `main`).

## Links

| O quê | Endereço |
|---|---|
| Site publicado (Vercel) | https://gestao-consultas.vercel.app |
| API publicada (Render) | https://clinica-senai-api.onrender.com |
| Repositório da interface | https://github.com/clinica-consulta/clinica-frontend |
| Repositório da API | https://github.com/clinica-consulta/clinica-backend |
| Versões (releases) da interface | https://github.com/clinica-consulta/clinica-frontend/releases |
| Quadro do projeto | https://github.com/orgs/clinica-consulta/projects/3 |

## O que a interface faz

- **Tela de acesso única** (`/`): login, cadastro de paciente e recuperação de senha por código de 6 dígitos enviado ao e-mail.
- **Uma área por perfil**, com menu próprio: [paciente, recepção, profissional de saúde e administrador](Perfis-de-Acesso).
- **Agendamento guiado**: especialidade, médico, data e horário livre, com a verificação de convênio e carteirinha feita na hora.
- **Ciclo da consulta**: pedido de confirmação, confirmação pelo paciente, registro de "Realizada" ou "Não aconteceu" e encerramento automático 1 hora depois do horário (feito pela API).
- **Lista de espera por horário**: até 5 pacientes por horário ocupado, cada um com uma consulta alternativa já marcada.
- **Pagamento da consulta particular** dentro do site, pelo Checkout embutido do Stripe (ou modo simulado quando o Stripe não está configurado na API).
- **Notificações** com contador de não lidas, atestados e receitas para imprimir, relatórios e planilhas CSV para a administração.

## Tecnologias (conferidas no `package.json`)

| Camada | Tecnologia | Versão no projeto |
|---|---|---|
| Linguagem | TypeScript (modo `strict`) | ^5.8.3 |
| Biblioteca de interface | React e React DOM | ^19.2.0 |
| Framework e rotas | TanStack Start + TanStack Router (rotas por arquivo) | Start 1.169.4 · Router 1.170.46 |
| Build | Vite | 8.1.5 |
| Servidor de build/SSR | Nitro | 3.0.260603-beta |
| Estilo | Tailwind CSS (via `@tailwindcss/vite`) + `tw-animate-css` | ^4.2.1 |
| Animação ao rolar | GSAP + ScrollTrigger | 3.14.2 |
| Pagamentos | `@stripe/stripe-js` (Checkout embutido) | 10.2.1 |
| Avisos na tela (toasts) | Sonner | ^2.0.7 |
| Ícones | Lucide React | ^0.575.0 |
| Base de alguns componentes | Radix UI (o código das telas usa o `Popover`, por baixo da lista de seleção e do calendário) | várias |
| Qualidade | ESLint 9 + Prettier 3 | |
| Hospedagem | Vercel | |

O estado da aplicação **não** usa Axios nem React Query para os dados: as chamadas são feitas com `fetch` por uma função própria, `api()`, em `src/lib/api.ts`, e o estado compartilhado fica num React Context em `src/lib/clinic-store.tsx`. Veja [Arquitetura](Arquitetura) e [Integração com a API](Integracao-com-a-API).

## Mapa da wiki

**Começando**
- [Instalação e configuração](Instalacao-e-Configuracao): rodar o site no seu computador.
- [Implantação](Implantacao): publicação na Vercel.

**Como o código está organizado**
- [Arquitetura](Arquitetura): pastas, arquivos, estado e roteamento.
- [Integração com a API](Integracao-com-a-API): cliente `api()`, conversão de campos e endpoints.
- [Componentes](Componentes): componentes reutilizáveis e como usar.
- [Responsividade e acessibilidade](Responsividade-e-Acessibilidade)
- [Animações](Animacoes): GSAP e ScrollTrigger.

**Como o site funciona**
- [Perfis de acesso](Perfis-de-Acesso)
- [Telas do paciente](Telas-do-Paciente)
- [Telas da recepção](Telas-da-Recepcao)
- [Telas do médico](Telas-do-Medico)
- [Telas do administrador](Telas-do-Administrador)
- [Fluxos principais](Fluxos-Principais): passo a passo com diagramas.

**Ajuda**
- [Solução de problemas](Solucao-de-Problemas)
- [Histórico de versões](Historico-de-Versoes)

## Equipe

| Integrante | GitHub |
|---|---|
| Marco Antônio | [mocotoTonin](https://github.com/mocotoTonin) |
| João Alexandre | [joaoalex4ndr3](https://github.com/joaoalex4ndr3) |
| Rafaela Silva da Paz | [Blightpb](https://github.com/Blightpb) |
| Luis Felipe Correia | [LuisFelipeCorreia](https://github.com/LuisFelipeCorreia) |
| Tuanny Thomazelli | [TuannyThomazelli](https://github.com/TuannyThomazelli) |
