# Arquitetura

Como o código da interface está organizado, de onde vêm os dados e como cada perfil chega à sua área.

## Visão geral

```mermaid
flowchart LR
    U[Navegador] --> F["Interface web<br/>TanStack Start (Vercel)"]
    F -- "fetch + Bearer token<br/>VITE_API_URL" --> A["API REST<br/>clinica-backend (Render)"]
    F -- "Checkout embutido<br/>(@stripe/stripe-js)" --> S[Stripe]
    A <--> S
    A --> D[(MongoDB)]
```

- A interface é renderizada pelo **TanStack Start** (React 19). As telas são componentes React; os dados chegam depois, do navegador, chamando a API.
- Toda chamada à API passa por **uma única função**, `api()`, em `src/lib/api.ts`.
- O estado compartilhado (pacientes, consultas, notificações etc.) fica num **React Context**, `ClinicProvider`, em `src/lib/clinic-store.tsx`. As telas leem e alteram esse estado com o hook `useClinic()`.
- Os dados de pagamento vão do navegador direto para o Stripe; a interface só pede à API a sessão de pagamento e depois confere o resultado.

## Estrutura de pastas

```
clinica-frontend/
├── public/                 Arquivos servidos como estão
│   ├── favicon.png
│   ├── robots.txt
│   └── email/logo.png      Logo usada nos e-mails enviados pela API
├── src/
│   ├── routes/             Uma rota por arquivo (TanStack Router)
│   ├── components/         Telas de cada perfil, modais e componentes reutilizáveis
│   │   └── ui/             Componentes base (botão, popover, toasts e outros)
│   ├── lib/                Cliente da API, estado, regras, utilitários
│   ├── hooks/              use-mobile.tsx
│   ├── assets/             Logos (PNG)
│   ├── router.tsx          Cria o roteador
│   ├── routeTree.gen.ts    Árvore de rotas gerada automaticamente (não editar)
│   ├── server.ts           Entrada do servidor: trata erros graves do SSR
│   ├── start.ts            Configuração do TanStack Start
│   └── styles.css          Tailwind, tokens de cor, utilitários próprios
├── docs/desenvolvimento.md Guia curto de execução e publicação
├── .env.example            Modelo da variável VITE_API_URL
├── vite.config.ts
├── tsconfig.json
├── eslint.config.js
└── package.json / bun.lock
```

## Arquivos importantes

### `src/routes/`: rotas

O TanStack Router cria uma rota para cada arquivo (o ponto no nome vira barra: `paciente.agendar.tsx` → `/paciente/agendar`). Cada arquivo de rota é curto: define o título e a descrição da página (`head`) e aponta para o componente da tela.

| Arquivo | Endereço | Componente |
|---|---|---|
| `__root.tsx` | todas | Documento HTML, fontes, `ClinicProvider`, `AppShell` e `Toaster` |
| `index.tsx` | `/` | `LoginPage` (login, cadastro e recuperação de senha) |
| `dashboard.tsx` | `/dashboard` | `DashboardPage` |
| `agenda.tsx` | `/agenda` | `AgendaPage` |
| `consultas.tsx` | `/consultas` | `ConsultasPage` |
| `pacientes.tsx` | `/pacientes` | `PacientesPage` |
| `fila-espera.tsx` | `/fila-espera` | `WaitlistPage` |
| `medicos.tsx` | `/medicos` | `ReceptionProfessionalsPage` |
| `horarios.tsx` | `/horarios` | `ReceptionSchedulesPage` |
| `notificacoes.tsx` | `/notificacoes` | `ReceptionNotificationsPage` |
| `perfil.tsx` | `/perfil` | `ProfilePage` |
| `paciente.tsx` + `paciente.*.tsx` | `/paciente`, `/paciente/agendar`, `/paciente/notificacoes`, `/paciente/perfil` | `PatientDashboardPage`, `PatientBookingPage`, `PatientNotificationsPage`, `PatientProfilePage` |
| `profissional.tsx` + `profissional.*.tsx` | `/profissional`, `/profissional/agenda`, `/profissional/pacientes`, `/profissional/disponibilidade`, `/profissional/notificacoes`, `/profissional/perfil` | `ProfessionalDashboardPage`, `ProfessionalAgendaPage`, `ProfessionalPatientsPage`, `ProfessionalAvailabilityPage`, `ProfessionalNotificationsPage`, `ProfessionalProfilePage` |
| `administrador.tsx` + `administrador.*.tsx` | `/administrador`, `/administrador/usuarios`, `/administrador/profissionais`, `/administrador/especialidades`, `/administrador/agendas`, `/administrador/configuracoes`, `/administrador/notificacoes` | `AdminDashboardPage`, `AdminUsersPage`, `AdminProfessionalsPage`, `AdminSpecialtiesPage`, `AdminSchedulesPage`, `AdminSettingsPage`, `AdminNotificationsPage` |

`paciente.tsx`, `profissional.tsx` e `administrador.tsx` são rotas de agrupamento que só renderizam `<Outlet />`. O arquivo `routeTree.gen.ts` é gerado pelo plugin do roteador e não deve ser editado à mão.

### `src/components/`: telas e componentes

| Arquivo | Conteúdo |
|---|---|
| `app-shell.tsx` | Moldura de todas as páginas logadas: cabeçalhos (computador e celular), menu, rodapé, barra inferior, proteção por perfil, tela de carregamento e animação ao rolar. |
| `clinic-pages.tsx` | Telas da recepção (painel, agenda, consultas, pacientes, fila de espera, perfil) e os modais `ManageModal` (gerenciar consulta) e `RescheduleModal` (remarcar). |
| `patient-pages.tsx` | Telas do paciente, lista de espera do paciente e retorno do pagamento. |
| `professional-pages.tsx` | Telas do médico e o modal de atestado, receita e pedido de exame. |
| `admin-pages.tsx` | Telas do administrador (visão geral, usuários, médicos, especialidades, agendas, configurações). |
| `staff-pages.tsx` | Notificações da recepção e da administração; a recepção reaproveita as telas de médicos e de horários do administrador. |
| `role-pages.tsx` | Reexporta as telas acima (as rotas importam daqui). |
| `role-shared.tsx` | `usePatientScope`, `useProfessionalScope` e pequenos componentes comuns. |
| `page-kit.tsx` | Kit visual: `PageHeader`, `Field`, `SelectField`, `Modal`, `StatusBadge`, `Section` etc. |
| `appointment-form.tsx` | Formulário de agendamento da equipe (busca o paciente pelo CPF). |
| `payment-modal.tsx` | Pagamento da consulta (Stripe embutido ou modo simulado). |
| `date-picker.tsx` | `DatePicker` (escolher no calendário) e `DateInput` (digitar dd/mm/aaaa). |
| `site-select.tsx` | `SiteSelect`, lista de seleção no estilo do site no lugar do `<select>` nativo. |
| `insurance-card-fields.tsx` | Campos da carteirinha do convênio. |
| `mini-calendar.tsx` | `MiniCalendar` e `SlotPicker` (dias com vagas e horários). |
| `header-search.tsx` | Busca do cabeçalho. |
| `account-modal.tsx` | "Minha conta": nome, telefone e troca de senha. |
| `info-links.tsx` | Privacidade, Termos de Uso e Suporte do rodapé. |
| `loading-screen.tsx`, `welcome-toast.tsx` | Tela de carregamento e aviso de boas-vindas após o login. |

Detalhes de uso em [Componentes](Componentes).

### `src/lib/`: lógica

| Arquivo | Responsabilidade |
|---|---|
| `api.ts` | `API_URL`, `tokenStore` (token no `localStorage`), `api()` (chamada HTTP), `ApiError` e a conversão de campos `toApi`/`fromApi`. |
| `clinic-store.tsx` | `ClinicProvider` e `useClinic()`: sessão, carga de dados, todas as ações (agendar, remarcar, pagar...), regras calculadas na tela (`checkEligibility`, `availableSlots`) e atualizações periódicas. Também `useReports()` para os indicadores. |
| `clinic-data.ts` | Tipos (`Patient`, `Appointment`, `WaitlistEntry`...), status, constantes (`WAITLIST_LIMIT = 5`, `ATTENDANCE_WINDOW_MINUTES = 60`, intervalo de 24 h do lembrete de pagamento) e funções de data e horário (`isoDate`, `slotRange`, `appointmentPhase`...). |
| `role-data.ts` | Perfis (`roleProfiles`): menu, página inicial, textos do cabeçalho e do rodapé, e `roleFromPath()`. |
| `scroll-reveal.ts` | `useScrollReveal()`: animação ao rolar com GSAP. Veja [Animações](Animacoes). |
| `search-handoff.ts` | Passa o texto da busca do cabeçalho para a tela de destino. |
| `cpf.ts` | `maskCpf`, `isValidCpf` (dígitos verificadores) e `maskPhone`. |
| `export.ts` | `downloadCsv` (planilha com `;` e BOM para o Excel) e `printDocument` (abre o documento numa janela e imprime). |
| `error-capture.ts`, `error-page.ts` | Captura de erros e página de erro usadas por `src/server.ts`. |
| `utils.ts` | `cn()` para juntar classes CSS. |

## Como o estado é carregado

```mermaid
sequenceDiagram
    participant N as Navegador
    participant P as ClinicProvider
    participant A as API
    N->>P: abre o site
    alt existe token no localStorage
        P->>A: GET /auth/me
        A-->>P: usuário (tipo, paciente, profissional)
        P->>P: startSession (guarda o perfil)
        P->>A: refresh(): 11 GETs em paralelo
        A-->>P: listas do perfil
    else sem token (ou token inválido)
        P->>A: GET /convenios (público, para o cadastro)
    end
    P->>N: hydrated = true (as telas aparecem)
```

1. **Sessão.** O token JWT fica no `localStorage` na chave `gestao-consultas-token`. Ao abrir o site, se houver token, a interface chama `GET /auth/me`. Se o token não vale mais (a API responde 401/403), ele é apagado e a pessoa vê a tela de acesso. Se a API não responde (por exemplo, acordando no Render), a interface tenta de novo a cada 5 segundos, por até 1 minuto, sem apagar a sessão.
2. **Login.** `POST /auth/login` devolve `{ token, usuario }`. O token é guardado e a sessão começa (`startSession`).
3. **`refresh()`.** Busca tudo o que o perfil pode ver, em paralelo, e converte os campos do português da API para o formato da interface. O médico não busca a lista de espera e só o administrador busca `/usuarios` (as outras chamadas recebem uma lista vazia, para que uma resposta 403 não derrube a carga inteira). Veja a lista completa em [Integração com a API](Integracao-com-a-API).
4. **Alterações.** As ações atualizam a tela na hora (com um id provisório `tmp-...` quando é um cadastro novo), mandam a alteração para a API e, ao terminar (com sucesso ou erro), chamam `refresh()` para sincronizar com o banco. Em caso de erro, aparece um aviso com a mensagem da API.
5. **Sessão expirada.** Se o `refresh()` receber **401**, a interface faz logout e mostra "Sua sessão expirou".
6. **Logout.** Apaga o token, limpa o estado e volta a carregar os convênios públicos.
7. **Atualizações automáticas** (ligadas só com alguém logado):
   - a cada **30 s** um relógio interno avança, para os horários de hoje acompanharem a hora atual;
   - a cada **60 s** a interface busca `GET /consultas/ocupados`, porque outra pessoa pode ter marcado um horário com a tela aberta;
   - quando alguma consulta em aberto passa de 1 hora depois do horário, a interface chama `refresh()` (no máximo uma vez por minuto) para mostrar o resultado do encerramento automático feito pela API.

## Regras calculadas na tela

Para a tela responder sem esperar a API, o `clinic-store.tsx` repete algumas regras da API:

- **`checkEligibility(paciente, especialidade, data)`**: paciente cadastrado e ativo; especialidade ativa; particular sempre pode; convênio precisa estar ativo; carteirinha completa (número e validade) e válida no dia da consulta; o convênio precisa cobrir a especialidade (lista de coberturas vazia = cobre todas).
- **`availableSlots(médico, data)`**: horários de 30 em 30 minutos dentro do expediente do dia da semana, sem datas passadas, sem horários de hoje que já passaram, sem horários ocupados (consultas não canceladas e a lista `busy` vinda de `/consultas/ocupados`) e sem horários dentro de bloqueios.

A API confere tudo de novo ao gravar; se o horário já foi ocupado, a tela mostra o erro e se sincroniza.

## Roteamento por perfil

```mermaid
flowchart TD
    A[Rota aberta] --> B{É a tela de acesso /?}
    B -- sim --> C[Mostra login]
    B -- não --> D{Sessão carregada?}
    D -- ainda não --> E[Tela de carregamento]
    D -- sem sessão --> F[Redireciona para /]
    D -- com sessão --> G{O perfil da rota é o da pessoa?}
    G -- sim --> H[Mostra a tela]
    G -- não --> I[Redireciona para a página inicial do perfil]
```

- `roleFromPath()` descobre o perfil pelo endereço: `/paciente...` é paciente, `/profissional...` é médico, `/administrador...` é administrador e **qualquer outro endereço é da recepção** (`/dashboard`, `/agenda`, `/consultas` etc.).
- O `AppShell` compara esse perfil com o da sessão. Quem abre uma área que não é a sua vai para a própria página inicial (`home` em `role-data.ts`): `/paciente`, `/dashboard`, `/profissional` ou `/administrador`.
- Depois do login, a tela de acesso navega para a página inicial do perfil e mostra o aviso de boas-vindas.

Essa proteção é de navegação. Quem garante o acesso aos dados é a API, que confere o perfil em cada rota.

## Moldura das páginas (`AppShell`)

Toda página logada é desenhada dentro do `AppShell`:

| Parte | Computador (a partir de 768 px) | Celular (até 767 px) |
|---|---|---|
| Cabeçalho | Logo, busca (a partir de 1024 px), data do sistema (a partir de 1280 px), sino de notificações, nome do usuário, sair e o menu do perfil em abas ou "pílulas" | Logo, nome da área, título da tela, sino, "Minha conta" e sair |
| Menu | No cabeçalho, com todos os itens; nomes curtos abaixo de 1280 px | Barra fixa no rodapé, sem os itens marcados `desktopOnly` |
| Conteúdo | `<main>` com largura máxima de 1280 px | `<main>` com espaço embaixo para a barra |
| Rodapé | Texto do perfil, "Ambiente Seguro & Criptografado" e os links Privacidade, Termos de Uso e Suporte | Não aparece |

Outros comportamentos do `AppShell`:

- **Tela de carregamento** de cerca de 0,5 s a cada troca de rota.
- **"Minha conta"** abre ao clicar no nome (computador) ou no ícone de pessoa (celular).
- **Ponto no sino** quando há notificação não lida do perfil.
- **Animação ao rolar** aplicada ao `<main>` depois que a tela de carregamento some.
- O `<main>` é recriado quando a busca do cabeçalho aponta para a tela já aberta, para que ela recomece com o filtro novo.

## Raiz da aplicação (`__root.tsx`)

- Define `<html lang="pt-BR">`, o título padrão "Gestão de Consultas", o favicon e as fontes **Plus Jakarta Sans** (texto) e **Montserrat** (títulos), carregadas do Google Fonts.
- Envolve tudo em `QueryClientProvider`, `ClinicProvider` e `AppShell`.
- Mostra os toasts (Sonner) no canto superior direito, com botão de fechar.
- Tem uma página 404 ("Página não encontrada") e uma página de erro com "Tentar de novo" e "Voltar ao início".
