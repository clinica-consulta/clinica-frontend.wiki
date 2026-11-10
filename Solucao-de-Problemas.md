# Solução de problemas

Problemas comuns e o que fazer.

## A API está dormindo (Render)

**Sintomas:** a primeira ação demora muito ou aparece "Não foi possível falar com a API em https://clinica-senai-api.onrender.com/api. Ela está rodando?".

**Causa:** no plano gratuito, o Render desliga a API depois de um tempo sem uso. Ela leva perto de **1 minuto** para acordar.

**O que fazer:**
1. Espere de 30 segundos a 1 minuto e tente de novo.
2. Para acordar a API antes de usar o site, abra https://clinica-senai-api.onrender.com no navegador e aguarde a resposta.
3. Se demorar muito mais que isso, a API pode estar fora do ar: confira o painel do Render.

> Se você abrir o site com a API dormindo e já estiver logado, a interface espera a API acordar (tenta de novo a cada 5 segundos, por até 1 minuto) e mantém a sessão. Se mesmo assim não conectar, recarregue a página depois de alguns instantes.

## Os convênios não aparecem no cadastro

**Sintomas:** na aba **Cadastre-se**, o campo Convênio só tem "Particular" e aparece "Carregando os convênios aceitos pela clínica…".

**Causa:** a lista vem de `GET /convenios`. Com a API dormindo, a primeira chamada falha.

**O que a interface já faz:** tenta de novo a cada 5 segundos, por cerca de 3 minutos, e recomeça ao abrir a aba Cadastre-se.

**O que fazer:**
1. Espere a API acordar (até 1 minuto); os convênios aparecem sozinhos.
2. Se não aparecerem depois de 3 minutos, recarregue a página.
3. Ainda vazio? Pode ser que não haja convênio **ativo** cadastrado. Um administrador confere em **Configurações → Convênios e cobertura**.
4. Quem é particular pode se cadastrar com "Particular" sem esperar.

## "Sua sessão expirou"

**Causa:** o token de acesso venceu ou não é mais aceito pela API (resposta 401). A interface faz logout sozinha.

**O que fazer:** entre de novo com e-mail e senha.

## Não consigo entrar

| Mensagem ou situação | O que fazer |
|---|---|
| Erro de e-mail ou senha | Confira os dados. Use "Esqueci minha senha" na tela de acesso. |
| Esqueci a senha (paciente) | Informe o e-mail **e o CPF** do cadastro. |
| Esqueci a senha (equipe) | Informe só o e-mail; o CPF pode ficar em branco. |
| O código não chega por e-mail | Confira a caixa de spam. Se a API não tiver envio de e-mail configurado, o código de teste aparece na própria tela de redefinição. |
| Usuário interno novo | A senha inicial é **123456**. Troque em "Minha conta" depois de entrar. |
| Entrei e caí em outra tela | Cada perfil só acessa a própria área; a interface leva para a página inicial do seu perfil. |

## Os dados parecem desatualizados

**Causa:** a interface recarrega tudo depois de cada alteração feita na própria tela, mas o que outras pessoas fazem só aparece em alguns momentos:

- horários ocupados: a cada 60 segundos;
- encerramento automático das consultas: logo depois de 1 hora do horário;
- o resto (notificações, consultas criadas por outras pessoas): na próxima recarga.

**O que fazer:**
1. Recarregue a página (F5).
2. O administrador tem o botão **Atualizar dados** na Visão geral.
3. Se uma ação mostrou erro, a tela já foi sincronizada com o banco: o que aparece é o que está gravado.

## "Esse horário não está mais disponível"

Outra pessoa marcou o mesmo horário enquanto a tela estava aberta (ou ele foi reservado para alguém da lista de espera). Escolha outro horário; a lista de horários livres já foi atualizada. Para esperar por aquele horário, use a [lista de espera](Fluxos-Principais#5-lista-de-espera).

## "Agendamento bloqueado" / "Elegibilidade não confirmada"

O motivo aparece na tela. Os mais comuns:

| Motivo | Solução |
|---|---|
| O convênio não cobre a especialidade | Escolher outra especialidade, trocar o convênio ou agendar como particular. |
| Carteirinha não cadastrada | Preencher número, plano e validade em **Meu perfil** (paciente) ou no cadastro do paciente (recepção). |
| Carteirinha vencida | Atualizar a validade. A carteirinha precisa estar válida **no dia da consulta**. |
| Convênio não é mais aceito | O convênio foi desativado pela administração; atualizar o cadastro. |
| Cadastro inativo | A recepção reativa o paciente em **Pacientes**. |

## O botão "Confirmar" não aparece para o paciente

É o comportamento esperado: o paciente só confirma **depois que a recepção envia o pedido de confirmação**. A recepção envia pelo Dashboard ("Pedir confirmações") ou em Gerenciar consulta. Cada consulta recebe um único pedido, antes do horário.

## O médico não consegue registrar o resultado

O médico só registra "Realizada" ou "Não compareceu" do horário marcado até 1 hora depois. Antes disso aparece "A partir das HH:MM". Depois desse período, a API encerra a consulta sozinha e só a recepção pode corrigir.

## O pagamento fica "aguardando confirmação"

Pix e boleto podem levar um tempo para compensar. O paciente recebe uma notificação quando o pagamento for confirmado. Se o modal diz "Não foi possível abrir o pagamento", a mensagem mostra o motivo vindo da API (por exemplo, Stripe não configurado ou consulta sem pagamento liberado).

## A impressão do atestado não abre

O navegador bloqueou a janela. Aparece o aviso "Libere as janelas pop-up para imprimir". Permita pop-ups para o site e clique em **Imprimir** de novo.

## O site ainda mostra a versão antiga (cache)

Depois de um deploy:
1. Recarregue sem cache: **Ctrl + F5** (Windows/Linux) ou **Cmd + Shift + R** (macOS).
2. Ainda antigo? Limpe os dados do site no navegador (isso também desconecta a sessão).
3. Confira no painel da Vercel se o deploy de produção terminou.

## Problemas no ambiente de desenvolvimento

| Problema | Causa provável |
|---|---|
| "Não foi possível falar com a API em http://localhost:3000/api" | A API local não está rodando, ou o `.env` aponta para outro endereço. |
| Mudei o `.env` e nada mudou | Reinicie o `npm run dev`; as variáveis `VITE_*` são lidas ao iniciar. |
| Chamadas bloqueadas por CORS | O endereço do front (ex.: `http://localhost:8080`) não está no `CORS_ORIGIN` da API. |
| Erro de versão do Node | O Vite 8 exige Node 20.19+ ou 22.12+. |
| Plugins duplicados no Vite | Não adicione plugins de TanStack, React ou Tailwind no `vite.config.ts`; a configuração usada já inclui. |
