# Telas da recepção

Telas da área da recepção (`src/components/clinic-pages.tsx` e `src/components/staff-pages.tsx`). Menu e permissões em [Perfis de acesso](Perfis-de-Acesso).

## Momento da consulta

Várias telas mudam conforme o **momento** da consulta, calculado por `appointmentPhase()` em `src/lib/clinic-data.ts` (a mesma regra da API):

| Momento | Quando | O que a recepção pode fazer |
|---|---|---|
| **antes** | Consulta em aberto (Agendada, Confirmada ou Remarcada) antes do horário | Pedir confirmação, remarcar, cancelar, registrar o resultado |
| **atendimento** | Do horário marcado até 1 hora depois | Registrar "Realizada" ou "Não aconteceu" (aparece em "Em atendimento") |
| **encerrada** | Resultado registrado, cancelada ou passou 1 hora | Corrigir o resultado e, para particular, lembrar o pagamento |

Sem registro, 1 hora depois do horário a **API encerra a consulta sozinha**: confirmada vira "Realizada"; sem confirmação vira "Não compareceu". A tela se atualiza sozinha (veja [Integração com a API](Integracao-com-a-API#atualização-periódica)).

## Gerenciar consulta (modal usado em várias telas)

Abre pelo botão de "três pontos" ou por "Detalhes". Mostra código, paciente, médico, dia e horário, o status e um aviso conforme o momento:

- antes, confirmada: "O paciente confirmou a presença."
- antes, pedido enviado: "Pedido de confirmação enviado. A consulta fica confirmada quando o paciente responder."
- antes, sem pedido: "Aguardando a confirmação do paciente. Envie o pedido de confirmação..."
- atendimento: "Horário em andamento... Sem registro, às HH:MM ela é encerrada automaticamente."
- encerrada: resultado registrado, com "Se o registro estiver errado, corrija abaixo."; ou "Consulta cancelada. Não é mais possível alterá-la."

Botões:

| Botão | Aparece quando |
|---|---|
| **Pedir confirmação** | antes do horário, ainda não confirmada e sem pedido enviado (um único pedido por consulta) |
| **Remarcar** | antes do horário |
| **Cancelar consulta** | antes do horário; pede confirmação ("Sim, cancelar" ou "Voltar") e o horário volta a ficar livre |
| **Registrar realizada** / **Mudar para realizada** | consulta em aberto, a qualquer momento; ou "Não compareceu", para corrigir |
| **Não aconteceu** / **Mudar para não aconteceu** | consulta em aberto, a qualquer momento; ou "Realizada" **ainda não paga** |
| **Lembrar pagamento** | consulta "Realizada", particular, com pagamento pendente e já encerrada; fica desativado até 24 h depois do último lembrete ("Novo lembrete a partir de ...") |

Consulta realizada e paga mostra: "Esta consulta já foi paga, por isso não pode mais ser marcada como não aconteceu."

Embaixo ficam os **dados da consulta** (especialidade, convênio, carteirinha com aviso "(vencida)", canal do agendamento, resposta do paciente, pedido de confirmação, pagamento) e as **alterações registradas** (histórico).

Ao registrar "Realizada" de um particular, a interface avisa: "O pagamento foi liberado para o paciente.". Ao registrar "Não aconteceu", avisa que o paciente recebeu um convite para agendar outro dia.

## Dashboard (`/dashboard`)

| Bloco | Conteúdo |
|---|---|
| Saudação | "Bom dia/Boa tarde/Boa noite, nome" e **Nova consulta**. |
| Em atendimento: registre o resultado | Aparece só quando há consultas no momento "atendimento". Cada linha tem **Realizada**, **Não aconteceu** e **Detalhes**, e o horário em que ela será encerrada. |
| Consultas hoje | Consultas do dia (sem as canceladas), quantas confirmadas e o percentual "prontas". Consulta em aberto tem o botão **Realizada** à vista. |
| Aguardando confirmação | Consultas antes do horário, sem resposta e **sem pedido enviado**. Somem assim que o pedido é enviado. **Pedir confirmações** envia para todas de uma vez; no celular há um botão por consulta. |
| Horários disponíveis | Escolha o médico; o mini calendário destaca os dias com vagas e mostra os horários livres. **Agendar neste horário** abre o agendamento já com médico, data e hora. |

## Agenda (`/agenda`)

- Filtro por **especialidade** e botões por **médico** ("Todos os médicos" ou um).
- Barra de data com dia anterior, próximo dia e **Hoje**.
- **Computador**: grade com uma coluna por médico e uma linha por horário. Consulta marcada mostra paciente, status e horário (clique abre **Gerenciar consulta**). Horário livre vazio: clique abre o agendamento rápido já preenchido.
- **Celular**: linha do tempo por horário, com contadores de atendimentos, vagas livres e pessoas "Em Espera". Cada consulta tem o botão **Check-in** (marca a consulta como Confirmada) e "três pontos" para gerenciar; horário vago mostra "Disponível em N consultório(s)". No fim, a "Dica de Atendimento" mostra o próximo paciente.
- **Agendar consulta** no topo abre o formulário com a data escolhida.

## Consultas (`/consultas`)

- **Abre no dia de hoje** e vira o dia sozinha à meia-noite (o filtro "hoje" não guarda a data). Setas para o dia anterior e o próximo, **Hoje** e **Todas as datas**.
- Busca por paciente, CPF, médico ou especialidade e filtros por data, médico, especialidade e status. "Limpar filtros" volta para hoje.
- Um dia: ordem de horário. Todas as datas: mais recentes primeiro.
- Bloco **Em atendimento** no topo (igual ao Dashboard).
- **Computador**: tabela com horário, paciente (código e canal: Recepção ou Paciente), médico, status e ações (**Realizada** para consultas em aberto e "três pontos"). Paginação de 5 por página.
- **Celular**: cartões com **Realizada** e **Gerenciar**; "Carregar mais consultas" mostra mais 5.
- **Nova consulta** abre o formulário de agendamento.

### Formulário de agendamento da equipe (`AppointmentForm`)
1. **CPF do paciente**: ao completar os 11 números, mostra "Nome · Convênio", "Nome está com cadastro inativo." ou "Nenhum paciente encontrado com esse CPF.".
2. Especialidade, profissional, mini calendário e horários livres.
3. Caixa de elegibilidade (mesmas regras da tela do paciente).
4. Observações e **Confirmar agendamento**. O canal da consulta fica "Recepção".

## Pacientes (`/pacientes`)

- Busca por nome, CPF, telefone, e-mail ou convênio; abas **Todos**, **Ativos** e **Inativos** com contagem.
- Cartão de cada paciente: iniciais, nome, CPF, telefone, convênio, status e data da última consulta.
- Botões:
  - **Histórico (N)**: consultas do paciente com médico, especialidade, canal e status.
  - **Verificar**: elegibilidade em cada especialidade ativa ("Elegível" ou "Não elegível" com o motivo).
  - **Editar cadastro** (ativo) ou **Reativar cadastro** (inativo).
- **Novo paciente** / **Editar paciente**: nome, CPF e telefone com máscara, e-mail, data de nascimento digitável, convênio e carteirinha (quando não é Particular).
- **Excluir paciente** (no modal de edição), em dois passos: mostra "Excluir Fulano de vez? Serão apagados o cadastro, o acesso ao portal, N consulta(s) (inclusive N paga(s)) e as notificações. O CPF e o e-mail ficam livres para um novo cadastro. Não dá para desfazer." e os botões **Sim, excluir de vez** e **Voltar**.
- Paginação de 6 cartões por página no computador.

## Fila de espera (`/fila-espera`)

"Cada horário marcado pode ter até 5 pacientes esperando. Se ele vagar, o primeiro da lista recebe a oferta por 2 horas."

- Contadores: **Esperando**, **Vagas oferecidas** e **Horários com lista**.
- Uma seção por horário (médico + data + hora), com "N/5 na lista". Cada pessoa aparece com a posição, a vaga oferecida ("Vaga oferecida até HH:MM"), a alternativa ("Alternativa: data às hora" ou "Sem consulta alternativa") e a data de entrada.
- **Remover** tira a pessoa da lista; para quem tem vaga oferecida, o botão vira **Recusar vaga** e o horário passa para o próximo.
- **Adicionar à fila**: paciente ativo, médico, data e um **horário ocupado** com vaga na lista (só horários futuros, não reservados e com menos de 5 pessoas). A recepção adiciona sem alternativa.
- Entradas antigas sem horário (por especialidade, de versões anteriores) aparecem à parte, só com **Remover**.

## Médicos (`/medicos`, só no computador)

Reaproveita a tela [Médicos do administrador](Telas-do-Administrador#médicos-administradorprofissionais): cadastro, edição, filtro por especialidade e reativação. **A recepção não vê o botão Excluir** (a API também só permite a exclusão ao administrador).

## Horários e bloqueios (`/horarios`, só no computador)

Reaproveita a tela [Agendas e horários do administrador](Telas-do-Administrador#agendas-e-horários-administradoragendas): expediente semanal de cada médico, bloqueios e agenda centralizada.

## Notificações (`/notificacoes`)

Aberta pelo sino. Lista "Recentes" com título, texto e dia; clicar marca como lida; **Marcar todas como lidas** quando há não lidas.

## Configurações (`/perfil`)

- **Dados do perfil**: nome e telefone (com máscara) editáveis; e-mail e perfil de acesso só leitura.
- **Anotações**: texto livre que fica salvo **só neste navegador** (`localStorage`, por e-mail).
- **Confirmações**: antecedência do lembrete (1, 2, 3, 6, 12, 24 ou 48 horas antes), gravada nas configurações da clínica.
