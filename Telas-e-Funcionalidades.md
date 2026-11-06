# Telas e Funcionalidades da Interface

A interface foi projetada considerando a usabilidade, com navegação clara e feedback em tempo real para o usuário[cite: 1].

### Fluxos Principais
1. **Autenticação:**
   * Login com e-mail e senha.
   * Recuperação de senha com envio de código OTP via e-mail.
   * Cadastro de novos pacientes com validação de CPF e convênio.

2. **Dashboard (Visão Geral):**
   * Exibição de estatísticas: consultas registradas, taxa de presença, não comparecimentos e cancelamentos.
   * Resumo da equipe médica ativa e capacidade de atendimento.

3. **Gestão Cadastral (Admin):**
   * **Usuários:** Cadastro e controle de permissões da equipe interna.
   * **Médicos e Especialidades:** Associação de médicos às suas áreas e configuração de horários de atendimento (dias da semana e bloqueios).
   * **Configurações:** Dados da clínica e cadastro de convênios (ex: Unimed, Particular).

4. **Agendamento e Atendimento:**
   * **Nova Consulta:** Modal interativo para escolha de especialidade, médico, data e horário.
   * **Fila de Espera:** Adição de pacientes que desejam tentar um encaixe, priorizando por ordem e necessidade.