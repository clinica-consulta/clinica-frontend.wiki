# Histórico de versões

As versões seguem o **versionamento semântico** (`MAIOR.MENOR.CORREÇÃO`). Cada entrega é publicada na `main` com a tag `vX.Y.Z` e uma release no GitHub. As datas abaixo são as das tags.

| Versão | Data | Entregas |
|---|---|---|
| [1.11.0](https://github.com/clinica-consulta/clinica-frontend/releases/tag/v1.11.0) | 09/11/2026 | Pagamento no balcão pela recepção, sessão mantida enquanto a API acorda, botão **Gerenciar** no lugar do Check-in, textos corrigidos e bordas sutis nos cards. |
| [1.10.2](https://github.com/clinica-consulta/clinica-frontend/releases/tag/v1.10.2) | 09/11/2026 | Cadastro no celular rola até o botão **Criar conta**. |
| [1.10.1](https://github.com/clinica-consulta/clinica-frontend/releases/tag/v1.10.1) | 09/11/2026 | Site responsivo em tablet e celular (menu com nomes curtos no tablet) e área do médico voltando a carregar (sem a chamada da lista de espera). |
| [1.10.0](https://github.com/clinica-consulta/clinica-frontend/releases/tag/v1.10.0) | 09/11/2026 | Lista de espera por horário (até 5, com alternativa), **Excluir** no lugar de Desativar para médicos e pacientes e convênios no cadastro (com nova tentativa enquanto a API acorda). |
| [1.9.0](https://github.com/clinica-consulta/clinica-frontend/releases/tag/v1.9.0) | 06/11/2026 | Animação sutil ao rolar com GSAP. |
| [1.8.0](https://github.com/clinica-consulta/clinica-frontend/releases/tag/v1.8.0) | 06/11/2026 | Botão **Excluir paciente** no cadastro. |
| [1.7.1](https://github.com/clinica-consulta/clinica-frontend/releases/tag/v1.7.1) | 06/11/2026 | Horário já marcado some da agenda para todos, inclusive na tela do paciente. |
| [1.7.0](https://github.com/clinica-consulta/clinica-frontend/releases/tag/v1.7.0) | 06/11/2026 | Consultas por dia, botão **Realizada** à vista, confirmação só depois do pedido e data digitável. |
| [1.6.0](https://github.com/clinica-consulta/clinica-frontend/releases/tag/v1.6.0) | 06/11/2026 | Pedido de confirmação ao paciente, resultado a qualquer momento e carteirinha do convênio no cadastro. |
| [1.5.0](https://github.com/clinica-consulta/clinica-frontend/releases/tag/v1.5.0) | 06/11/2026 | Telas seguem o ciclo da consulta, com lembrete de pagamento e convite para remarcar após ausência. |
| [1.4.0](https://github.com/clinica-consulta/clinica-frontend/releases/tag/v1.4.0) | 06/11/2026 | Recepção: lembrete, confirmação e registro de consulta realizada aparecem uma única vez. |
| [1.3.0](https://github.com/clinica-consulta/clinica-frontend/releases/tag/v1.3.0) | 05/11/2026 | Pagamento da consulta particular pelo Stripe dentro do site (Pix, cartão e boleto) e documentação no formato acadêmico. |
| [1.2.2](https://github.com/clinica-consulta/clinica-frontend/releases/tag/v1.2.2) | 04/11/2026 | Documentação e padronização de issues, labels e cards. |
| [1.2.1](https://github.com/clinica-consulta/clinica-frontend/releases/tag/v1.2.1) | 04/11/2026 | Documentação do projeto e padronização do Git Flow. |
| [1.2.0](https://github.com/clinica-consulta/clinica-frontend/releases/tag/v1.2.0) | 29/10/2026 | Revisão geral: busca no topo, rodapé, agendamento preenchido, relatórios e documentos médicos. |
| [1.1.1](https://github.com/clinica-consulta/clinica-frontend/releases/tag/v1.1.1) | 29/10/2026 | Campo do código de redefinição aceita apenas 6 números. |
| [1.1.0](https://github.com/clinica-consulta/clinica-frontend/releases/tag/v1.1.0) | 29/10/2026 | Exclusão de médico pelo administrador. |
| [1.0.1](https://github.com/clinica-consulta/clinica-frontend/releases/tag/v1.0.1) | 28/10/2026 | Correção de segurança do TanStack Start. |
| [1.0.0](https://github.com/clinica-consulta/clinica-frontend/releases/tag/v1.0.0) | 28/10/2026 | Interface completa dos quatro perfis integrada à API. |

Todas as releases: https://github.com/clinica-consulta/clinica-frontend/releases

## Fluxo de trabalho (Git Flow)

| Branch | Finalidade | Sai de | Volta para |
|---|---|---|---|
| `main` | Versão publicada (produção na Vercel), com tag a cada entrega | | |
| `develop` | Integração das funcionalidades concluídas | `main` | |
| `feature/nome` | Nova funcionalidade | `develop` | `develop` |
| `bugfix/nome` | Correção não urgente | `develop` | `develop` |
| `release/X.Y.Z` | Preparação da versão | `develop` | `main` e `develop` |
| `hotfix/X.Y.Z` | Correção urgente no site publicado | `main` | `main` e `develop` |
| `docs/nome` | Documentação | `develop` | `develop` |

Mensagens de commit no formato `tipo: descrição` (`feat`, `fix`, `docs`, `test`, `chore`). Ao fechar uma versão, a release atualiza o campo `version` do `package.json` (hoje `1.11.0`).
