# Telas do administrador

Telas da administração (`src/components/admin-pages.tsx`). Menu e permissões em [Perfis de acesso](Perfis-de-Acesso).

## Visão geral (`/administrador`)

- **Cartões**:
  - **Usuários**: total de pacientes, médicos e equipe interna, com quantos são da equipe e quantos pacientes.
  - **Médicos ativos**: ativos de quantos cadastrados e o número de especialidades ativas.
  - **Consultas no mês**: consultas do mês atual, quantas hoje e a taxa de presença.
- **Desempenho da clínica** (calculado por `useReports()` a partir das consultas carregadas):

| Indicador | Cálculo |
|---|---|
| Consultas registradas | total de consultas |
| Taxa de presença | realizadas ÷ (realizadas + não compareceu); selo "Meta atingida" a partir de 80% |
| Não compareceu | consultas "Não compareceu" |
| Cancelamentos | consultas "Cancelada" |

- **Ver relatório analítico completo** / **Relatório completo** abre o modal **Relatório da clínica**: realizadas, faltas, canceladas e consultas no mês; gráfico de barras dos **últimos 7 dias**; tabela **por especialidade** (médicos, consultas, realizadas, faltas, canceladas).
- **Planilhas** (CSV separado por `;`, com acentos corretos no Excel):
  - **Baixar planilha de consultas**: `consultas-AAAA-MM-DD.csv`, com código, data, hora, paciente, médico, especialidade, status, canal e pagamento.
  - **Baixar registro de alterações** / **Exportar Log**: `registro-de-alteracoes-AAAA-MM-DD.csv`, com data, consulta, paciente e a alteração (o histórico de cada consulta).
- Botão **Atualizar dados** (ícone de setas) chama `refresh()` e recarrega tudo da API.
- Cartões de atalho: equipe médica ativa (Gerenciar), especialidades ativas com o número de médicos (Ajustar horários) e "Ambiente Clínico Protegido".
- No celular: atalhos **Gerenciar Médicos**, **Ver Usuários** e **Relatório completo**.

## Usuários (`/administrador/usuarios`)

Lista única com **recepção, administradores, médicos e pacientes**.

- Busca por nome ou e-mail; filtro por perfil (Todos, Recepção, Médico, Administrador, Paciente).
- Cada linha: iniciais, nome (escudo para administradores), e-mail, perfil, especialidade (médicos) e status (Ativo, Inativo ou Pendente).
- Ações:

| Tipo | Ativo | Inativo |
|---|---|---|
| Recepção e administrador | **Editar** e **Desativar** | **Editar** e **Ativar** |
| Médico | **Excluir** | **Ativar** (reativa) |
| Paciente | **Excluir** | **Ativar** (reativa) |

- **Excluir** pede confirmação: "Excluir Fulano de vez? Serão apagados o cadastro, o login e N consulta(s), inclusive as já pagas. Não dá para desfazer." Botões **Sim, excluir de vez** e **Cancelar**.
- **Novo usuário** cadastra equipe interna: nome, e-mail e perfil (**Recepção / Equipe de marcação** ou **Administrador**). A senha inicial é **123456**; a pessoa troca no primeiro acesso em "Minha conta".
- Paginação de 4 usuários por página.

## Médicos (`/administrador/profissionais`)

Também usada pela recepção em `/medicos` (sem o botão Excluir).

- Faixa de números (a partir de 768 px): ativos, inativos, consultas registradas e especialidades cadastradas.
- Busca por nome, CRM ou especialidade e filtro por especialidade.
- Cartão do médico: iniciais, nome, especialidade, CRM, e-mail, status e número de consultas registradas.
- **Novo médico** / **Editar dados**: nome, especialidade (só as ativas), CRM, telefone e e-mail.
- **Reativar** aparece para médico inativo.
- **Excluir** (só administrador): "Excluir Fulano (especialidade) de vez? Serão apagados o cadastro, o login, os bloqueios de agenda e N consultas dele, inclusive as já pagas. Não dá para desfazer." O aviso fixo da tela lembra que a exclusão é definitiva.

## Especialidades (`/administrador/especialidades`)

- Faixa de números: ativas, inativas, médicos vinculados e convênios ativos.
- Lista com nome, número de médicos, número de consultas, convênios ativos que cobrem a especialidade e status.
- **Nova especialidade** / **Editar** (só o nome) e **Desativar** / **Ativar**.
- "Consultas anteriores preservadas": desativar tira a especialidade do agendamento, mas mantém o histórico e os médicos vinculados.

## Agendas e horários (`/administrador/agendas`)

Também usada pela recepção em `/horarios`.

- **Médico** e **Dia da agenda centralizada** no topo.
- **Horários de atendimento** do médico escolhido, de segunda a sábado: hora de início e de fim (de 06:00 a 22:00, de 30 em 30 minutos) e o botão **Atende / Não atende**. Cada mudança é gravada na hora (`PUT /profissionais/:id/disponibilidade/:dia`).
- **Bloqueios**: todos os bloqueios, com médico, datas, horários e motivo, e o botão **Remover**.
- **Bloquear período**: médico, data inicial, data final, hora inicial, hora final e motivo. Nenhuma consulta pode ser agendada no intervalo.
- **Agenda centralizada**: para o dia escolhido, as consultas (sem as canceladas) de cada médico, com horário, paciente e status.

## Configurações (`/administrador/configuracoes`)

- **Dados da clínica**: nome, CNPJ, telefone, e-mail e **valor da consulta particular (R$)** (aceita vírgula; valor negativo ou inválido é recusado). O telefone e o e-mail aparecem para os pacientes na ajuda e no rodapé.
- **Convênios e cobertura**: lista com o nome, as especialidades cobertas ("Cobre todas as especialidades" quando nenhuma está marcada) e a situação, com **Editar** e **Desativar** / **Ativar**. O botão **+** cadastra um convênio novo. Nomes repetidos são recusados.
- **Lembretes e equipe**: antecedência do lembrete (1 a 48 horas) e a lista da equipe interna.

## Notificações (`/administrador/notificacoes`)

Aberta pelo sino (não está no menu). Recebe, por exemplo, os pedidos de bloqueio e de ajuste de grade enviados pelos médicos. Clicar marca como lida; **Marcar todas como lidas** quando há não lidas.
