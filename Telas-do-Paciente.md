# Telas do paciente

Telas da área do paciente (`src/components/patient-pages.tsx`) e da tela de acesso (`src/routes/index.tsx`). Menu e permissões em [Perfis de acesso](Perfis-de-Acesso).

## Tela de acesso (`/`)

Duas abas, **Login** e **Cadastre-se**, com troca animada.

### Login
- Campos: e-mail e senha (com botão para mostrar ou ocultar a senha).
- Ao entrar, vai para a página inicial do perfil e mostra "Bem-vindo(a), nome!".
- Erro da API aparece em um aviso ("Não foi possível entrar").

### Cadastre-se (só pacientes)
| Campo | Regra |
|---|---|
| Nome | obrigatório |
| CPF | máscara `000.000.000-00`; os dígitos verificadores são conferidos e o botão fica desativado com CPF inválido |
| Telefone | máscara `(00) 00000-0000` |
| E-mail | obrigatório |
| Senha | mínimo de 6 caracteres |
| Data de nascimento | digitada (dd/mm/aaaa) ou escolhida no calendário, até hoje |
| Convênio | lista dos convênios ativos vinda da API; "Particular" fica disponível enquanto a lista carrega |
| Carteirinha | só para convênio que não é Particular: número, plano e validade, todos obrigatórios |

- Enquanto os convênios não chegam aparece "Carregando os convênios aceitos pela clínica…". Ao abrir a aba sem convênios, a interface tenta buscar de novo (a API do Render pode estar acordando; veja [Solução de problemas](Solucao-de-Problemas)).
- Depois do cadastro, a aba volta para **Login** com o e-mail já preenchido.

### Esqueci minha senha
Modal em dois passos:
1. Informar **e-mail** e, para pacientes, o **CPF** do cadastro (equipe deixa em branco). A API confere e envia um código ao e-mail. Se a API não tiver envio de e-mail configurado, o código de teste aparece na própria tela.
2. Digitar o **código de 6 números**, a nova senha e a repetição. Depois disso, a pessoa entra com a nova senha.

## Início (`/paciente`)

| Bloco | O que mostra e o que dá para fazer |
|---|---|
| Saudação | "Olá, primeiro nome" e o botão **Agendar consulta**. |
| Próximas consultas | Consultas em aberto cujo horário ainda não passou, em ordem de data. Cada uma mostra horário, médico, especialidade, dia (Hoje, Amanhã ou data), local e status. Ações: **Confirmar** (só depois que a recepção enviou o pedido de confirmação e se ainda não está confirmada), **Remarcar**, **Detalhes** e **Cancelar**. O contador "confirmação pendente" mostra quantas esperam a resposta. |
| Lista de espera | Aparece só se o paciente está em alguma lista. Mostra o horário desejado, a posição ("Você é o 2º da lista") e a alternativa marcada. Se o horário vagou: "O horário vagou e está reservado para você até as HH:MM", com **Ficar com este horário** e **Não quero**. Sem oferta: **Sair da lista**. |
| Histórico | Consultas encerradas ou cujo horário já passou, das mais recentes para as mais antigas; mostra 5 e tem "Ver todas". Consulta que passou do horário sem resultado aparece como "Aguardando registro". |
| Cartões | **Atestados e receitas** (abre a lista para imprimir), **Avisos da clínica** (vai para as notificações) e **Central de Ajuda** (mostra o telefone e o e-mail da clínica). No celular, aparece também o resumo do convênio. |

Modais:
- **Cancelar consulta?**: avisa que o horário volta a ficar livre e sugere Remarcar para só mudar a data. Botões "Manter consulta" e "Cancelar consulta".
- **Remarcar consulta**: nova data e horário livre do mesmo médico (`RescheduleModal`). A consulta passa a "Remarcada" e precisa de nova confirmação.
- **Dados da consulta**: médico, especialidade, data, horário, status, sua resposta, observações e pagamento. Com pagamento pendente aparece **Pagar R$ ...**.
- **Atestados e receitas**: documentos enviados pelos médicos, com **Imprimir** (abre uma janela de impressão; se o navegador bloquear pop-ups, aparece um aviso).

Ao voltar de um método de pagamento com redirecionamento (endereço com `?pagamento=...&consulta=...`), a tela confere o pagamento na API e mostra "Pagamento confirmado", "Pagamento não aprovado" ou "Pagamento em processamento".

## Agendar consulta (`/paciente/agendar`)

Formulário em uma página:

1. **Especialidade** (só as ativas) e **Profissional** (médicos ativos da especialidade, com CRM). Abaixo aparece o cartão do médico.
2. **Data e horário**: calendário do mês em que os dias com vaga ficam verdes com um ponto; dias passados ou sem vaga ficam desativados. Ao lado, os horários livres do dia em botões e o aviso "Manhã & Tarde disponíveis". Fuso: horário de Brasília. Duração estimada de 30 minutos.
3. **Horários ocupados · entre na lista de espera**: horários futuros já marcados por outros pacientes, com "Ocupado · N na lista", "Lista cheia" (5 pessoas) ou "Você é o Nº". Ao escolher um deles, a tela pede um horário **livre** como alternativa.
4. **Elegibilidade**: verde ("Elegibilidade confirmada") ou vermelha com o motivo. Exemplos de motivo:
   - "O convênio X não cobre Y."
   - "Cadastre a carteirinha do X (número, validade e plano) para agendar."
   - "A carteirinha do X venceu em dd/mm/aaaa. Atualize a validade no cadastro."
   - "O convênio X não é mais aceito pela clínica. Atualize o cadastro."
5. **Observações** (opcional, até 250 caracteres).
6. **Continuar para confirmação** abre o resumo (especialidade, profissional, data, horário, convênio, observações). Na lista de espera o botão vira **Entrar na lista e marcar alternativa** e o resumo mostra o horário desejado e a alternativa.

O botão fica desativado sem horário livre ou sem elegibilidade. Se o horário for ocupado nesse meio tempo, aparece "Esse horário não está mais disponível.". Depois de agendar, volta para o Início.

A busca do cabeçalho pode abrir esta tela já com a especialidade escolhida.

## Notificações (`/paciente/notificacoes`)

- Contador de novidades, **Marcar como lidas** e filtro "só não lidas".
- Clicar em um aviso marca como lido.
- Botões dentro do aviso, conforme o tipo:

| Aviso | Botão |
|---|---|
| "Confirme sua consulta" (pedido da recepção) | **Confirmar presença** enquanto a consulta não começou; depois de confirmada, selo "Confirmada". |
| Documento (atestado, receita, pedido de exame) | **Imprimir** |
| Vaga da lista de espera oferecida | **Ficar com este horário** e **Não quero** |
| "Sentimos sua falta" (paciente não compareceu) | **Agendar novo horário** (abre o agendamento) |
| Pagamento disponível | **Pagar R$ ...**; depois de pago, selo "Pago" |

- No fim, o banner "Precisa de ajuda?" mostra o contato da clínica.

## Meu perfil (`/paciente/perfil`)

- Mostra iniciais, nome, situação (Paciente Ativo ou Inativo) e um identificador com os últimos dígitos do CPF.
- Campos editáveis: nome, CPF, telefone, e-mail, data de nascimento (digitável), convênio e, se não for Particular, os três campos da carteirinha.
- Ao trocar de convênio, os campos da carteirinha voltam vazios (os dados do convênio anterior não servem).
- **Salvar alterações** grava na API (`PUT /pacientes/:id`).

## Pagamento da consulta

Abre pelo botão **Pagar** (Detalhes da consulta ou notificação). Veja o passo a passo em [Fluxos principais](Fluxos-Principais#6-pagamento) e o componente em [Componentes](Componentes#modal-de-pagamento-paymentmodal).
