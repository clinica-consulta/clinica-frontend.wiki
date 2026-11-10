# Fluxos principais

Passo a passo dos fluxos mais importantes, do ponto de vista da interface. As regras finais são sempre aplicadas pela API; a interface repete algumas delas para responder na hora (veja [Arquitetura](Arquitetura#regras-calculadas-na-tela)).

## Ciclo de vida da consulta

```mermaid
stateDiagram-v2
    [*] --> Agendada: paciente ou recepção agenda
    Agendada --> Confirmada: paciente confirma (depois do pedido)
    Agendada --> Remarcada: remarcar
    Confirmada --> Remarcada: remarcar
    Remarcada --> Confirmada: paciente confirma a nova data
    Agendada --> Cancelada: cancelar (antes do horário)
    Confirmada --> Cancelada
    Remarcada --> Cancelada
    Agendada --> Realizada: registro
    Confirmada --> Realizada: registro ou encerramento automático
    Remarcada --> Realizada: registro
    Agendada --> NaoCompareceu: registro ou encerramento automático
    Remarcada --> NaoCompareceu: registro ou encerramento automático
    Confirmada --> NaoCompareceu: registro
    Realizada --> NaoCompareceu: correção da recepção (só se não foi paga)
    NaoCompareceu --> Realizada: correção da recepção
    NaoCompareceu: Não compareceu
```

Status existentes (`src/lib/clinic-data.ts`): **Agendada**, **Confirmada**, **Remarcada** (em aberto), **Realizada**, **Cancelada** e **Não compareceu**. Na tela da recepção, "Não compareceu" aparece como **"Não aconteceu"**.

## 1. Cadastro do paciente

1. Na tela de acesso, aba **Cadastre-se**.
2. Preencher nome, CPF (validado na hora), telefone, e-mail, senha (6+ caracteres), data de nascimento e convênio.
3. Se o convênio não for Particular, preencher a **carteirinha**: número, plano e validade.
4. **Criar conta** chama `POST /auth/cadastro`. Em caso de erro (CPF ou e-mail já usados, por exemplo), aparece a mensagem da API.
5. A aba volta para **Login** com o e-mail preenchido; a pessoa entra com a senha criada.

A lista de convênios do cadastro vem de `GET /convenios`, que não exige login. Se a API estiver dormindo, a interface tenta de novo a cada 5 segundos por cerca de 3 minutos.

A recepção também cadastra pacientes em [Pacientes](Telas-da-Recepcao#pacientes-pacientes). Para equipe interna, veja [Usuários](Telas-do-Administrador#usuários-administradorusuarios).

## 2. Agendamento

```mermaid
flowchart TD
    A[Escolher especialidade e médico] --> B[Escolher dia no calendário]
    B --> C{Há horário livre?}
    C -- não --> B
    C -- sim --> D[Escolher horário]
    D --> E{Elegível?<br/>convênio, carteirinha, cobertura}
    E -- não --> F[Botão desativado e motivo na tela]
    E -- sim --> G[Revisar no resumo]
    G --> H[POST /consultas]
    H --> I{API aceitou?}
    I -- sim --> J[Consulta Agendada, aguardando confirmação]
    I -- não --> K[Aviso com o erro e a tela se sincroniza]
```

- **Pelo paciente** (`/paciente/agendar`): canal "Paciente".
- **Pela recepção** (Dashboard, Agenda ou Consultas): busca o paciente pelo CPF; canal "Recepção". Clicar num horário vago da agenda ou do painel abre o formulário já com médico, data e hora.
- A consulta aparece na tela na hora (com id provisório) e é substituída pela versão da API depois do `refresh()`.
- Toda consulta nasce **Agendada**, com resposta "Sem resposta".

## 3. Pedido e confirmação de presença

```mermaid
sequenceDiagram
    participant R as Recepção
    participant A as API
    participant P as Paciente
    R->>A: POST /consultas/:id/lembrete (Pedir confirmação)
    A-->>P: notificação "Confirme sua consulta" (portal e e-mail)
    P->>A: PATCH /consultas/:id/status {Confirmada}
    A-->>R: consulta Confirmada
```

1. A recepção envia o **pedido de confirmação** pelo Dashboard ("Pedir confirmações" envia para todas as pendentes, `POST /consultas/lembretes`) ou pelo botão **Pedir confirmação** em Gerenciar consulta.
2. Cada consulta recebe **um único pedido**, sempre antes do horário. Depois de enviado, a consulta sai de "Aguardando confirmação" no Dashboard.
3. O paciente só vê o botão **Confirmar** depois do pedido:
   - no Início, na consulta;
   - nas Notificações, no aviso "Confirme sua consulta" (**Confirmar presença**, enquanto a consulta não começou).
4. Ao confirmar, a consulta passa a **Confirmada** e a resposta a "Confirmou".

## 4. Resultado da consulta e encerramento automático

```mermaid
flowchart LR
    A[Antes do horário] -->|chega o horário| B[Em atendimento<br/>até 1 hora]
    B -->|recepção ou médico registra| C[Realizada ou Não compareceu]
    B -->|passou 1 hora sem registro| D{Estava confirmada?}
    D -- sim --> E[API: Realizada]
    D -- não --> F[API: Não compareceu]
```

- **Recepção**: registra "Realizada" ou "Não aconteceu" **a qualquer momento** (inclusive antes do horário) e pode **corrigir depois**: "Mudar para realizada" e "Mudar para não aconteceu". Uma consulta **paga** não pode mais virar "Não aconteceu".
- **Médico**: registra "Realizada" ou "Não compareceu" só no período **Em atendimento** (do horário até 1 hora depois).
- **Encerramento automático**: a API roda de minuto em minuto e encerra as consultas em aberto cujo horário passou há mais de 1 hora. A interface percebe quando alguma consulta passa desse ponto e recarrega os dados (no máximo uma vez por minuto). Enquanto isso, o modal mostra "Esta consulta está sendo encerrada automaticamente...".
- Efeitos do resultado:
  - **Realizada** de paciente **Particular**: a API libera o pagamento e o paciente recebe a notificação com o botão **Pagar**.
  - **Não compareceu**: o paciente recebe "Sentimos sua falta" com o botão **Agendar novo horário**.

## 5. Lista de espera

```mermaid
sequenceDiagram
    participant P as Paciente
    participant I as Interface
    participant A as API
    P->>I: escolhe um horário ocupado (até 5 por horário)
    P->>I: escolhe um horário livre como alternativa
    I->>A: POST /fila-espera {profissional, data, hora, alternativa}
    A-->>I: posição na lista (a alternativa já fica marcada)
    Note over A: alguém cancela ou remarca o horário desejado
    A-->>P: notificação "Chegou a sua vez..." (vaga reservada)
    alt Ficar com este horário
        P->>A: POST /fila-espera/:id/aceitar
        A-->>P: a consulta alternativa passa para o horário desejado
    else Não quero (ou o prazo acaba)
        P->>A: DELETE /fila-espera/:id
        A-->>A: oferece ao próximo da lista
    end
```

**Entrar na lista (paciente)**
1. Em **Agendar consulta**, na área "Horários ocupados · entre na lista de espera", escolher um horário ocupado. Horários com 5 pessoas aparecem como "Lista cheia"; horários em que o paciente já está mostram "Você é o Nº".
2. Escolher um horário **livre** como alternativa e confirmar em **Entrar na lista e marcar alternativa**.
3. A interface mostra "Você é o Nº da lista de espera", com o horário desejado e a alternativa, que já fica marcada como consulta.

**Entrar na lista (recepção)**: em [Fila de espera](Telas-da-Recepcao#fila-de-espera-fila-espera), **Adicionar à fila** com paciente, médico, data e um horário ocupado com vaga. Nesse caso não há alternativa.

**Receber a vaga**
- Quando o horário desejado vaga (cancelamento ou remarcação), a API oferece ao **primeiro da lista**. A vaga fica reservada por até **2 horas** (ou até o horário da consulta, se faltar menos que isso).
- O paciente vê a oferta no **Início** ("O horário vagou e está reservado para você até as HH:MM") e na **notificação**.
- **Ficar com este horário**: a consulta alternativa passa para o horário desejado.
- **Não quero**: a vaga passa para o próximo; a alternativa continua marcada.
- Se o prazo acaba, a API passa a vaga para o próximo e avisa o paciente; a alternativa continua marcada.
- **Sair da lista** (sem oferta) também mantém a alternativa.

Horários reservados para alguém da lista não aparecem como livres nem como ocupados para os outros pacientes.

## 6. Pagamento

Só para consultas de paciente **Particular** registradas como **Realizada**. O valor é o configurado pela administração.

```mermaid
flowchart TD
    A[Paciente clica em Pagar] --> B[GET /pagamentos/config]
    B --> C{Stripe ativo na API?}
    C -- sim --> D[POST /consultas/:id/pagamento/checkout]
    D --> E[Checkout embutido do Stripe dentro do modal]
    E --> F[Pagamento concluído]
    F --> G[POST /consultas/:id/pagamento/verificar<br/>até 5 vezes, a cada 2,5 s]
    G --> H{Pago?}
    H -- sim --> I[Comprovante]
    H -- não --> J[Aguardando confirmação<br/>aviso chega nas notificações]
    C -- não --> K[Modo simulado: Pix ou cartão de teste]
    K --> L[POST /consultas/:id/pagamento]
    L --> I
```

**Com o Stripe (pagamento on-line)**
1. O modal busca a configuração (`GET /pagamentos/config`), abre a sessão (`POST /consultas/:id/pagamento/checkout`, que devolve `clientSecret` e a chave pública) e monta o **Checkout embutido** do Stripe dentro do próprio modal. As formas de pagamento disponíveis (Pix, cartão, boleto e outras) são as ativas na conta Stripe da clínica.
2. Os dados de pagamento vão direto para o Stripe; a interface nunca os recebe.
3. Ao concluir, a interface confere o pagamento na API algumas vezes. Pix e boleto podem demorar: aparece "Pagamento aguardando confirmação" e o paciente é avisado por notificação quando compensar.
4. Em ambiente de teste do Stripe, o modal avisa que nenhum valor é cobrado.
5. Métodos com redirecionamento voltam para o site com `?pagamento=...&consulta=...`; o Início confere o resultado e mostra o comprovante ou o aviso.

**Modo simulado** (API sem Stripe): o paciente escolhe Pix (código "copia e cola" de demonstração e "Já paguei") ou cartão (número, nome, validade e CVV, que **não são enviados**). A interface chama `POST /consultas/:id/pagamento` e mostra o comprovante.

**Pagamento no balcão**: a API aceita que a equipe registre o pagamento manualmente (`POST /consultas/:id/pagamento`, que grava `gateway: "Recepção"`). No **Gerenciar consulta** da recepção, uma consulta particular realizada com pagamento pendente mostra a escolha da forma (dinheiro, Pix, cartão de crédito ou débito) e o botão **Registrar pagamento**.

**Lembrete de pagamento**: em Gerenciar consulta, a recepção usa **Lembrar pagamento** para consultas realizadas, particulares e pendentes. O paciente recebe o aviso no portal e por e-mail. Só um lembrete a cada **24 horas**; o botão mostra quando o próximo pode ser enviado.

## 7. Remarcação e cancelamento

**Remarcar** (paciente ou recepção, antes do horário)
1. **Remarcar** abre o modal com nova data e os horários livres do mesmo médico (o horário atual da própria consulta não conta como ocupado).
2. **Salvar novo horário** chama `PATCH /consultas/:id/remarcar`.
3. A consulta vira **Remarcada**, a resposta volta para "Sem resposta" e o pedido de confirmação é zerado: a recepção precisa pedir a confirmação da nova data.
4. O horário antigo vaga e, se tiver lista de espera, é oferecido ao primeiro.

**Cancelar** (paciente ou recepção, antes do horário)
1. **Cancelar** pede confirmação.
2. A consulta vira **Cancelada** (`PATCH /consultas/:id/status`) e o horário volta a ficar livre; se houver lista de espera, a vaga é oferecida ao primeiro.
3. Consulta cancelada não pode mais ser alterada.

## 8. Exclusão de médico e de paciente

| Quem exclui | Onde |
|---|---|
| Paciente | Recepção (Pacientes, no modal de edição) e administrador (Usuários) |
| Médico | Só o administrador (Médicos e Usuários) |

1. O botão **Excluir** abre a confirmação, que mostra **quantas consultas** serão apagadas.
2. A exclusão apaga o cadastro, o login e **todas as consultas da pessoa, inclusive as pagas** (no médico, também os bloqueios; no paciente, também as notificações). Não dá para desfazer.
3. A interface chama `DELETE /pacientes/:id` ou `DELETE /profissionais/:id`, tira os dados da tela e recarrega tudo. Se a API recusar, aparece o motivo.
4. Desde a v1.10.0, médicos e pacientes **ativos** têm **Excluir** no lugar de "Desativar". Quem já estava inativo aparece com **Ativar** / **Reativar**. A equipe interna (recepção e administradores) continua com **Desativar** e **Ativar**.
