# Integração com a API

Como a interface conversa com a API (`clinica-backend`). Todo o código está em `src/lib/api.ts` (cliente e conversão) e `src/lib/clinic-store.tsx` (quem chama o quê).

## Endereço

```ts
export const API_URL =
  (import.meta.env["VITE_API_URL"] as string | undefined)?.replace(/\/$/, "") ?? "http://localhost:3000/api";
```

- Configurado pela variável `VITE_API_URL` (veja [Instalação e configuração](Instalacao-e-Configuracao#2-configurar-o-endereço-da-api)).
- Em produção: `https://clinica-senai-api.onrender.com/api`.

## O cliente `api()`

```ts
api<T>(method: "GET" | "POST" | "PUT" | "PATCH" | "DELETE", path: string, body?: unknown): Promise<T>
```

O que ele faz:

1. Lê o token salvo (`tokenStore.get()`) e, se houver, manda `Authorization: Bearer <token>`.
2. Com `body`, envia JSON (`Content-Type: application/json`).
3. Se a rede falhar (API fora do ar, endereço errado, CORS), lança `ApiError` com status **0** e a mensagem "Não foi possível falar com a API em ... Ela está rodando?".
4. Lê a resposta como JSON (resposta vazia vira `{}`).
5. Se o status não for 2xx, lança `ApiError(mensagem, status)`. A mensagem é, nesta ordem: os `detalhes` da API juntos, a `mensagem` da API ou "Erro N".

```ts
const consultas = await api<Doc[]>("GET", "/consultas");
await api("PATCH", `/consultas/${id}/status`, { status: "Confirmada", observacao: "Paciente confirmou presença" });
```

### Token

`tokenStore` guarda o token no `localStorage`, na chave **`gestao-consultas-token`**. Se o navegador bloquear o armazenamento, as funções simplesmente não fazem nada (a pessoa precisa entrar de novo a cada carga).

## Conversão português ↔ inglês

A API usa nomes em português (`nome`, `telefone`, `dataNascimento`...) e a interface usa nomes em inglês (`name`, `phone`, `birthDate`...). A conversão é feita por mapas de campos:

- **`toApi`**: da interface para a API, usado ao enviar. Só os campos presentes são enviados, o que permite atualizações parciais.
- **`fromApi`**: da API para a interface, usado depois de cada leitura.

| Tipo | Campos da interface → API |
|---|---|
| Paciente | `name→nome`, `cpf`, `phone→telefone`, `email`, `birthDate→dataNascimento`, `insurance→convenio`, `status`; `card {number, validUntil, plan}` → `carteirinha {numero, validade, plano}` |
| Médico | `name→nome`, `specialty→especialidade`, `crm`, `phone→telefone`, `email`, `color→cor`, `active→ativo`; `availability[dia] {active, start, end}` ← `disponibilidade[dia] {ativo, inicio, fim}` |
| Configurações | `name→nome`, `cnpj`, `phone→telefone`, `email`, `reminderHours→antecedenciaLembreteHoras`, `autoConfirm→confirmacaoAutomatica`, `appointmentPrice→valorConsulta` |
| Usuário interno | `name→nome`, `email`, `status`, `role→tipo` |
| Bloqueio | `professionalId→profissional`, `startDate→dataInicio`, `endDate→dataFim`, `startTime→horaInicio`, `endTime→horaFim`, `reason→motivo` |
| Fila de espera | `patientId→paciente`, `specialty→especialidade`, `preference→preferencia`, `priority→prioridade` |

Conversões só de leitura (`fromApi`):

| Tipo | Campos da API → interface |
|---|---|
| Consulta | `codigo→code`, `data→date`, `hora→time`, `paciente→patientId`, `profissional→professionalId`, `especialidade→specialty`, `status`, `observacoes→notes`, `canal→channel`, `lembreteEnviadoEm→reminderSentAt`, `respostaConfirmacao→confirmationReply`, `historico[{em, texto}]→history[{at, text}]`, `pagamento→payment` |
| Pagamento | `status` ("Pago" ou "Pendente"), `valor→amount`, `metodo→method`, `codigo→code`, `pagoEm→paidAt`, `lembreteEm→reminderSentAt`, `gateway`, `situacaoGateway→gatewayStatus` |
| Fila de espera | `profissional`, `data`, `hora`, `consultaAlternativa→alternativeId`, `posicao→position`, `oferta.expiraEm→offerExpiresAt`, `entradaEm→createdAt`, `prioridade`, `status` (Aguardando, Oferecido ou Convidado) |
| Notificação | `titulo→title`, `texto→text`, `createdAt` (convertido para a data local), `publico[]→audience[]`, `lida→read`, `consulta→appointmentId`, `acao→action` (`pagamento`, `documento`, `remarcar` ou `fila`), `fila→waitlistId` |
| Especialidade | `nome→name`, `ativo→active` |
| Convênio | `nome→name`, `coberturas→covered`, `ativo→active` |
| Horário ocupado | `profissional`, `data`, `hora`, `fila` (tamanho da lista), `reservado` (oferecido a alguém da lista) |

Perfis: `patient↔paciente`, `receptionist↔recepcionista`, `professional↔profissional`, `admin↔administrador` (`toApiRole` / `fromApiRole`).

Para incluir um campo novo, acrescente-o ao mapa correspondente em `api.ts` e ao tipo em `clinic-data.ts`.

## Carga de dados por perfil (`refresh()`)

`refresh()` faz 11 chamadas em paralelo e substitui as listas do estado:

| Chamada | Paciente | Recepção | Médico | Administrador |
|---|---|---|---|---|
| `GET /pacientes` | sim | sim | sim | sim |
| `GET /profissionais` | sim | sim | sim | sim |
| `GET /especialidades` | sim | sim | sim | sim |
| `GET /convenios` | sim | sim | sim | sim |
| `GET /consultas` | sim | sim | sim | sim |
| `GET /consultas/ocupados` | sim | sim | sim | sim |
| `GET /bloqueios` | sim | sim | sim | sim |
| `GET /fila-espera` | sim | sim | **não** (lista vazia) | sim |
| `GET /notificacoes` | sim | sim | sim | sim |
| `GET /usuarios` | não | não | não | **sim** |
| `GET /configuracoes` | sim | sim | sim | sim |

O que cada perfil recebe em cada lista é decidido pela API (por exemplo, o paciente só recebe as próprias consultas). Por isso existe `/consultas/ocupados`: o paciente não vê as consultas dos outros, mas precisa saber quais horários estão tomados.

As chamadas que o perfil não pode fazer não são enviadas: a API responderia 403 e o `Promise.all` derrubaria a carga inteira.

## Endpoints usados pela interface

### Autenticação

| Método e rota | Função no `useClinic()` | Onde é usado |
|---|---|---|
| `POST /auth/login` | `login` | Tela de acesso |
| `GET /auth/me` | (ao abrir o site) | `ClinicProvider` |
| `PUT /auth/me` | `updateMyAccount` | Minha conta, Configurações da recepção |
| `PATCH /auth/senha` | `changePassword` | Minha conta |
| `POST /auth/cadastro` | `signup` | Tela de acesso, aba Cadastre-se |
| `POST /auth/recuperar-senha` | `requestPasswordReset` | Esqueci minha senha (passo 1) |
| `POST /auth/redefinir-senha` | `resetPassword` | Esqueci minha senha (passo 2) |

### Consultas e pagamento

| Método e rota | Função | Onde é usado |
|---|---|---|
| `POST /consultas` | `createAppointment` | Agendar consulta (paciente), formulário da equipe |
| `PATCH /consultas/:id/status` | `setAppointmentStatus` | Confirmar (paciente), cancelar, Realizada, Não aconteceu |
| `PATCH /consultas/:id/remarcar` | `rescheduleAppointment` | Modal Remarcar |
| `POST /consultas/:id/lembrete` | `sendReminder` | Pedir confirmação |
| `POST /consultas/lembretes` | `sendAllReminders` | Dashboard, "Pedir confirmações" |
| `POST /consultas/:id/pagamento/lembrete` | `sendPaymentReminder` | Gerenciar consulta, "Lembrar pagamento" |
| `GET /pagamentos/config` | `onlinePayment` | Modal de pagamento |
| `POST /consultas/:id/pagamento/checkout` | `startCheckout` | Modal de pagamento (Stripe) |
| `POST /consultas/:id/pagamento/verificar` | `verifyPayment` | Modal de pagamento e retorno do redirecionamento |
| `POST /consultas/:id/pagamento` | `payAppointment` | Modal de pagamento (modo simulado) e "Registrar pagamento" da recepção |

### Cadastros

| Método e rota | Função | Onde é usado |
|---|---|---|
| `POST /pacientes` · `PUT /pacientes/:id` | `addPatient` · `updatePatient` | Pacientes (recepção), Meu perfil (paciente) |
| `PATCH /pacientes/:id/status` | `togglePatientStatus` | Usuários (reativar paciente) |
| `DELETE /pacientes/:id` | `deletePatient` | Pacientes (recepção), Usuários (admin) |
| `POST /profissionais` · `PUT /profissionais/:id` | `addProfessional` · `updateProfessional` | Médicos, Meu perfil (médico) |
| `PATCH /profissionais/:id/status` | `toggleProfessional` | Médicos e Usuários (reativar) |
| `DELETE /profissionais/:id` | `deleteProfessional` | Médicos e Usuários (só admin) |
| `PUT /profissionais/:id/disponibilidade/:dia` | `setAvailability` | Agendas e horários |
| `POST /especialidades` · `PUT /especialidades/:id` · `PATCH /especialidades/:id/status` | `addSpecialty` · `updateSpecialty` · `toggleSpecialty` | Especialidades |
| `POST /convenios` · `PUT /convenios/:id` · `PATCH /convenios/:id/status` | `saveInsurance` · `toggleInsurance` | Configurações (admin) |
| `POST /bloqueios` · `DELETE /bloqueios/:id` | `addBlock` · `removeBlock` | Agendas e horários |
| `POST /usuarios` · `PUT /usuarios/:id` | `addStaff` · `updateStaff` | Usuários |
| `PUT /configuracoes` | `updateSettings` | Configurações (admin), antecedência do lembrete (recepção) |

### Fila de espera e notificações

| Método e rota | Função | Onde é usado |
|---|---|---|
| `POST /fila-espera` | `joinWaitlist` | Agendar consulta (com `alternativa`), Fila de espera (recepção, com `paciente`) |
| `POST /fila-espera/:id/aceitar` | `acceptWaitlistOffer` | "Ficar com este horário" |
| `DELETE /fila-espera/:id` | `removeFromWaitlist` | Sair da lista, "Não quero", Remover, Recusar vaga |
| `POST /notificacoes` | `notify`, `sendDocument` | Pedidos do médico à administração; atestado e receita (`acao: "documento"`) |
| `PATCH /notificacoes/:id/lida` | `markNotificationRead` | Clique na notificação |
| `PATCH /notificacoes/lidas` | `markAllNotificationsRead` | "Marcar todas como lidas" |

## Atualização otimista e sincronização

A maioria das ações segue o mesmo padrão (função `send` no `clinic-store.tsx`):

```mermaid
sequenceDiagram
    participant T as Tela
    participant S as ClinicProvider
    participant A as API
    T->>S: ação (ex.: setAppointmentStatus)
    S->>S: atualiza o estado na hora
    S->>A: chamada à API
    alt erro
        A-->>S: ApiError
        S->>T: toast "Não foi possível ..." com a mensagem da API
    end
    S->>A: refresh() (sempre, no fim)
    A-->>S: dados do banco
```

- Cadastros novos recebem um id provisório (`tmp-...`) até o `refresh()` trazer o id real.
- Algumas ações esperam a resposta antes de mudar a tela: login, cadastro, recuperação de senha, pagamento, lembrete de pagamento, exclusões e lista de espera (elas devolvem `true`/`false` ou a posição, para a tela saber se deu certo).

## Tratamento de erros

| Situação | O que a interface faz |
|---|---|
| Rede falhou (status 0) | Mostra "Não foi possível falar com a API em ...". |
| **401** durante o `refresh()` | Faz logout e mostra "Sua sessão expirou. Entre novamente para continuar." |
| Token inválido ao abrir o site | Apaga o token e mostra a tela de acesso, sem aviso. |
| Erro de validação ou regra (4xx) | Mostra um toast com o título da ação ("Não foi possível agendar", "Não foi possível excluir o paciente"...) e a mensagem da API. |
| Erro no `refresh()` (outros) | Mostra "Não foi possível carregar os dados" com a mensagem. |
| Pop-up bloqueado na impressão | Mostra "Libere as janelas pop-up para imprimir". |

## Atualização periódica

Com alguém logado, o `ClinicProvider` mantém a tela em dia sozinho:

| Intervalo | O quê | Por quê |
|---|---|---|
| 30 s | Avança um relógio interno | Os horários livres de hoje somem conforme a hora passa; as fases "antes", "atendimento" e "encerrada" são recalculadas. |
| 60 s | `GET /consultas/ocupados` | Outra pessoa pode ter marcado um horário com a tela aberta. |
| Quando uma consulta em aberto passa de 1 hora depois do horário | `refresh()` (no máximo uma vez por minuto) | A API encerra sozinha a consulta; a tela busca o resultado. |

Fora isso, os dados são recarregados depois de cada alteração e pelo botão **Atualizar dados** da Visão geral do administrador. Notificações novas criadas por outras pessoas só aparecem na próxima recarga (alteração, encerramento automático, botão de atualizar ou recarregar a página).

## API dormindo no Render

O plano gratuito do Render "dorme" a API depois de um tempo parada, e ela leva perto de 1 minuto para acordar. Para a tela de cadastro não ficar sem convênios:

- `loadPublicInsurances()` chama `GET /convenios` sem login; se falhar, **tenta de novo a cada 5 s, até 36 vezes (cerca de 3 minutos)**, enquanto ninguém estiver logado.
- Enquanto isso, o campo Convênio mostra só "Particular" e o aviso "Carregando os convênios aceitos pela clínica…".
- Ao abrir a aba **Cadastre-se** sem convênios carregados, a busca recomeça.
- Também é chamada ao sair (logout).

Para as demais telas, a primeira chamada depois de a API dormir pode falhar com "Não foi possível falar com a API". Espere alguns segundos e tente de novo. Veja [Solução de problemas](Solucao-de-Problemas).
