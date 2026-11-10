# Telas do médico

Telas da área médica (`src/components/professional-pages.tsx`). O médico vê só as próprias consultas e os pacientes que atende. Menu e permissões em [Perfis de acesso](Perfis-de-Acesso).

> Regra principal: o médico registra o resultado ("Realizada" ou "Não compareceu") **só durante o horário de atendimento**, do horário marcado até 1 hora depois. Antes disso aparece "A partir das HH:MM". Depois, a consulta é encerrada automaticamente pela API e só a recepção pode corrigir.

## Início (`/profissional`)

- Saudação com o nome do médico ("Bom dia, Dr. Fulano").
- Contadores: **Consultas hoje** (e quantas confirmadas), **Em aberto**, **Realizadas** e **Meus pacientes**.
- **Atendimentos de hoje**: consultas do dia que ainda não foram encerradas, em ordem de horário. Cada uma mostra horário, paciente, especialidade e status, com:
  - **Realizada** e **Não compareceu** (no celular, **Ausente**) durante o horário de atendimento;
  - botão **Prontuário**, que abre "Meus pacientes" já filtrado pelo nome do paciente.
- **Resumo do dia**: avisos de "Confirmação pendente" para pacientes que ainda não responderam e o total de consultas realizadas.
- Atalhos: **Emitir Atestado ou Receita** e **Ver escala semanal completa** (vai para Meus horários).

## Minha agenda (`/profissional/agenda`)

- **Abre no dia de hoje** e vira o dia sozinha à meia-noite. Data escolhida no calendário; no celular há também **Hoje** e setas de dia anterior e próximo.
- Busca por nome do paciente e o filtro **Mostrar só em aberto**.
- Mostra os períodos bloqueados do dia ("Período bloqueado: HH:MM–HH:MM · motivo").
- Cada consulta: horário, paciente, status, **Realizada** e **Não compareceu** (só no horário de atendimento; no celular os botões ficam desativados fora dele) e **Ficha** (paciente, data, horário, especialidade, status, convênio e observações).
- Resumo: **Confirmadas**, **Aguardando** (Agendada ou Remarcada) e a especialidade; no celular também o percentual confirmado e o total de pacientes do dia.

## Meus pacientes (`/profissional/pacientes`)

- Pacientes que têm ou tiveram consulta com o médico, com busca por nome ou contato e ordenação **Mais recente** ou **Nome (A–Z)**.
- Cartão: iniciais, nome, telefone, convênio, número de atendimentos e data do último atendimento realizado.
- **Prontuário**: telefone, e-mail e a lista das consultas (data, horário, observações ou especialidade, status), com o botão **Emitir atestado ou receita**.

### Emitir atestado ou receita (modal)

| Campo | Detalhe |
|---|---|
| Paciente | só pacientes do médico |
| Tipo | **Atestado**, **Receita** ou **Pedido de exame** |
| Texto do documento | vem preenchido com um modelo do tipo escolhido e a assinatura "Nome · CRM"; pode ser editado |

- **Enviar ao paciente**: grava uma notificação para o paciente com a ação "documento" (`POST /notificacoes`). O paciente vê e imprime pelas notificações ou pelo cartão "Atestados e receitas".
- **Imprimir**: abre o documento numa janela com o nome da clínica e chama a impressão.
- O título enviado é "Atestado médico", "Receita" ou "Pedido de exame".

## Meus horários (`/profissional/disponibilidade`)

- **Horários da semana** (segunda a sábado) em modo **somente leitura**, com o dia de hoje destacado e a **carga horária semanal** calculada.
- Aviso: "Somente a administração pode alterar agendas médicas."
- **Bloqueios registrados** do médico (datas, horários e motivo).
- **Solicitar Bloqueio** e **Falar com Administração** enviam um aviso à administração ("Solicitação de bloqueio" ou "Ajuste de grade solicitado"). O ajuste em si é feito pela administração em [Agendas e horários](Telas-do-Administrador#agendas-e-horários-administradoragendas).

## Notificações (`/profissional/notificacoes`)

Lista "Recentes" com título, texto e dia; clicar marca como lida; **Marcar todas como lidas** quando há não lidas. No celular, abre pelo sino (o item não está na barra inferior).

## Meu perfil (`/profissional/perfil`)

- Editáveis: **nome**, **e-mail** e **telefone** (`PUT /profissionais/:id`).
- Bloqueados (com cadeado): **especialidade**, **CRM** e **perfil de acesso**.
- Para trocar a senha, use "Minha conta" no cabeçalho.
