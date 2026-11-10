# Perfis de acesso

O site tem uma tela de acesso única (`/`). Depois do login, cada pessoa vai para a área do seu perfil e só enxerga o menu e as ações dele. Os perfis vêm da API (campo `tipo` do usuário) e são convertidos em `src/lib/api.ts`:

| Perfil na interface | `tipo` na API | Página inicial | Área |
|---|---|---|---|
| Paciente (`patient`) | `paciente` | `/paciente` | Área do paciente |
| Recepção (`receptionist`) | `recepcionista` | `/dashboard` | Área da recepção |
| Profissional de saúde (`professional`) | `profissional` | `/profissional` | Área médica |
| Administrador (`admin`) | `administrador` | `/administrador` | Administração • Clínica |

```mermaid
flowchart TD
    L["Tela de acesso /<br/>login · cadastro · recuperar senha"] --> P[Paciente: /paciente]
    L --> R[Recepção: /dashboard]
    L --> M[Médico: /profissional]
    L --> A[Administrador: /administrador]
```

Como o roteamento protege cada área está em [Arquitetura](Arquitetura#roteamento-por-perfil).

## Menus (definidos em `src/lib/role-data.ts`)

Cada item tem um nome completo (menu do computador a partir de 1280 px) e, às vezes, um nome curto (menu do celular e do tablet). Itens marcados "só computador" não aparecem na barra inferior do celular.

### Paciente

| Item | Nome curto | Rota |
|---|---|---|
| Início | | `/paciente` |
| Agendar consulta | Agendar | `/paciente/agendar` |
| Notificações | | `/paciente/notificacoes` |
| Meu perfil | Perfil | `/paciente/perfil` |

### Recepção

| Item | Nome curto | Rota | Só computador |
|---|---|---|---|
| Dashboard | | `/dashboard` | |
| Agendar | Agenda | `/agenda` | |
| Consultas | | `/consultas` | |
| Pacientes | | `/pacientes` | |
| Fila de espera | Fila | `/fila-espera` | |
| Médicos | | `/medicos` | sim |
| Horários e bloqueios | Horários | `/horarios` | sim |
| Configurações | Perfil | `/perfil` | |

As notificações da recepção (`/notificacoes`) abrem pelo sino do cabeçalho.

### Profissional de saúde (médico)

| Item | Nome curto | Rota | Só computador |
|---|---|---|---|
| Início | | `/profissional` | |
| Minha agenda | Agenda | `/profissional/agenda` | |
| Meus pacientes | Pacientes | `/profissional/pacientes` | |
| Meus horários | Horários | `/profissional/disponibilidade` | |
| Notificações | | `/profissional/notificacoes` | sim |
| Meu perfil | Perfil | `/profissional/perfil` | |

O menu do médico usa o estilo "pílulas" no computador; os outros perfis usam abas. No cabeçalho, abaixo do nome do médico aparece a especialidade dele.

### Administrador

| Item | Nome curto | Rota | Só computador |
|---|---|---|---|
| Visão geral | Visão Geral | `/administrador` | |
| Usuários | | `/administrador/usuarios` | |
| Médicos | | `/administrador/profissionais` | |
| Especialidades | | `/administrador/especialidades` | sim |
| Agendas e horários | Agendas | `/administrador/agendas` | |
| Configurações | Ajustes | `/administrador/configuracoes` | |

As notificações do administrador (`/administrador/notificacoes`) abrem pelo sino.

## O que cada perfil pode fazer

### Paciente
- Criar a própria conta pela tela de acesso (com convênio e carteirinha, quando não é particular).
- Agendar consultas em horários livres; ver o aviso de elegibilidade do convênio.
- Entrar na lista de espera de um horário ocupado, marcando junto um horário livre como alternativa; aceitar ou recusar a vaga quando ela for oferecida; sair da lista.
- **Confirmar presença** depois que a recepção envia o pedido de confirmação.
- Remarcar e cancelar (com confirmação) as próximas consultas.
- Ver o histórico, os detalhes de cada consulta e os atestados e receitas enviados pelos médicos (e imprimi-los).
- Pagar a consulta particular realizada, pelo Stripe dentro do site.
- Editar os próprios dados, o convênio e a carteirinha.

Detalhes em [Telas do paciente](Telas-do-Paciente).

### Recepção
- Ver o painel do dia, a agenda de todos os médicos e a lista completa de consultas, com filtros e consultas por dia.
- Agendar em nome do paciente (busca pelo CPF), remarcar e cancelar antes do horário.
- **Pedir a confirmação** ao paciente (um pedido por consulta), um a um ou todos de uma vez.
- Registrar **"Realizada"** ou **"Não aconteceu"** a qualquer momento e corrigir o registro depois (consulta paga não deixa de ser realizada).
- Lembrar o paciente particular do pagamento pendente (no máximo um lembrete a cada 24 horas).
- Cadastrar, editar, reativar e **excluir** pacientes; verificar a elegibilidade por especialidade; ver o histórico.
- Gerenciar a fila de espera (adicionar, remover, recusar vaga oferecida).
- Cadastrar e editar médicos (sem excluir), ajustar expedientes e bloquear períodos.
- Ajustar a antecedência do lembrete.

Detalhes em [Telas da recepção](Telas-da-Recepcao).

### Profissional de saúde
- Ver os atendimentos do dia e a agenda por data.
- Registrar "Realizada" ou "Não compareceu" **só durante o horário de atendimento** (do horário marcado até 1 hora depois).
- Consultar o prontuário dos próprios pacientes.
- Emitir atestado, receita ou pedido de exame: enviar ao paciente e imprimir.
- Ver os próprios horários e bloqueios **sem poder alterar**; pedir bloqueio ou ajuste de grade à administração.
- Editar nome, e-mail e telefone (especialidade e CRM ficam bloqueados).

Detalhes em [Telas do médico](Telas-do-Medico).

### Administrador
- Acompanhar os indicadores, o relatório completo e baixar planilhas (consultas e registro de alterações).
- Gerenciar usuários internos (recepção e administradores), ativar e desativar acessos.
- Cadastrar, editar, reativar e **excluir** médicos (a exclusão apaga as consultas dele, inclusive as pagas); excluir pacientes.
- Gerenciar especialidades, convênios com as especialidades cobertas, expedientes e bloqueios.
- Editar os dados da clínica e o valor da consulta particular.

Detalhes em [Telas do administrador](Telas-do-Administrador).

## Recursos comuns a todos os perfis

| Recurso | Onde | Comportamento |
|---|---|---|
| Busca no topo | Cabeçalho (a partir de 1024 px) | Procura nos dados que o perfil pode ver e abre a tela certa já filtrada. Veja [Componentes](Componentes#busca-do-cabeçalho-headersearch). |
| Minha conta | Nome ou ícone de pessoa no cabeçalho | Editar nome e telefone; trocar a senha (mínimo de 6 caracteres). |
| Notificações | Sino do cabeçalho | Ponto indica não lidas; dá para marcar todas como lidas. |
| Rodapé | Computador | Privacidade, Termos de Uso (não aparece para o paciente) e Suporte com telefone e e-mail da clínica. |
| Sair | Ícone no cabeçalho | Apaga o token e volta para a tela de acesso. |
