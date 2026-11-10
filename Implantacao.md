# Implantação

A interface é publicada na **Vercel** em https://gestao-consultas.vercel.app. A API fica no **Render** em https://clinica-senai-api.onrender.com.

```mermaid
flowchart LR
    D[Desenvolvedor] -- "push / merge" --> G[GitHub<br/>clinica-frontend]
    G -- "main" --> P[Vercel: produção<br/>gestao-consultas.vercel.app]
    G -- "outras branches e PRs" --> V[Vercel: previews]
    P -- "VITE_API_URL" --> A[API no Render]
    V -- "VITE_API_URL" --> A
```

## Configurar o projeto na Vercel

1. Importe o repositório `clinica-consulta/clinica-frontend` na Vercel **sem mudar as configurações de build** (a Vercel detecta o projeto; o build é o `vite build` do `package.json`, que gera a saída do Nitro).
2. Em **Settings → Environment Variables**, crie:

| Variável | Valor de produção |
|---|---|
| `VITE_API_URL` | `https://clinica-senai-api.onrender.com/api` |

3. Faça um novo deploy depois de criar ou alterar a variável: como ela começa com `VITE_`, o valor é **embutido no build**. Mudar a variável sem gerar um build novo não muda o site.

A interface não tem outras variáveis de ambiente. A chave pública do Stripe vem da API (`POST /consultas/:id/pagamento/checkout`), e não do front.

### Do lado da API

Para o site funcionar, a API precisa conhecer o endereço do site (variáveis da API, configuradas no Render):

| Variável da API | Para que serve |
|---|---|
| `CORS_ORIGIN` | Libera as chamadas vindas do site, por exemplo `https://gestao-consultas.vercel.app`. |
| `FRONTEND_URL` | Endereço do site usado no retorno dos pagamentos com redirecionamento e nos links e na logo dos e-mails. Vazio, usa o primeiro endereço de `CORS_ORIGIN`. |

Se você publicar a interface em outro endereço (um preview, por exemplo) e quiser usá-lo com a API de produção, esse endereço também precisa estar no `CORS_ORIGIN`.

## Deploy de produção e previews

Com o repositório ligado à Vercel pela integração do GitHub:

- Cada push na branch **`main`** gera o deploy de **produção**. No fluxo do projeto (Git Flow), a `main` recebe os merges das branches `release/X.Y.Z` e `hotfix/X.Y.Z`, e cada entrega ganha a tag `vX.Y.Z`.
- Pushes em outras branches e pull requests geram **previews** com endereço próprio, mostrados no PR. Use-os para conferir a mudança antes do merge.

## Arquivos públicos (`public/`)

Tudo em `public/` é servido na raiz do site, sem processamento:

| Arquivo | Endereço | Uso |
|---|---|---|
| `favicon.png` | `/favicon.png` | Ícone da aba (definido em `__root.tsx`). |
| `robots.txt` | `/robots.txt` | Instruções para buscadores. |
| `email/logo.png` | `/email/logo.png` | **Logo dos e-mails enviados pela API.** A API monta o endereço como `FRONTEND_URL + "/email/logo.png"`. |

> Não renomeie nem apague `public/email/logo.png`: os e-mails da API ficariam sem a logo. Se trocar a imagem, mantenha o mesmo caminho.

As logos usadas dentro das telas ficam em `src/assets/` e são empacotadas pelo Vite (com nome de arquivo com hash).

## Como conferir o deploy

1. No painel da Vercel (ou no PR), confira se o deploy terminou com sucesso. Se falhar, abra o log do build.
2. Abra https://gestao-consultas.vercel.app e faça login.
3. Confira se os dados carregam. Para saber qual API o site está usando, abra o DevTools (F12) → aba **Network** e veja o endereço das chamadas (`/auth/me`, `/consultas`...).
4. Se aparecer "Não foi possível falar com a API em ...", a mensagem mostra o endereço configurado. Confira o `VITE_API_URL` e o `CORS_ORIGIN` da API.
5. Teste a tela de cadastro: os convênios devem aparecer (se a API estiver dormindo, podem demorar cerca de 1 minuto).
6. Para uma entrega nova, confira se a tag `vX.Y.Z` e a release foram criadas no GitHub (veja [Histórico de versões](Historico-de-Versoes)).

Antes de publicar, rode localmente:

```sh
npm run lint
npx tsc --noEmit
npm run build
```

## Cache do navegador

- Os arquivos JavaScript e CSS gerados pelo Vite têm hash no nome; cada build novo gera nomes novos, e a página passa a carregar os arquivos novos.
- Se depois de um deploy o site ainda parecer antigo, recarregue sem cache: **Ctrl + F5** (Windows/Linux) ou **Cmd + Shift + R** (macOS). Em último caso, limpe os dados do site no navegador.
- Limpar os dados do site também apaga o token (`gestao-consultas-token`) e as anotações da recepção guardadas no `localStorage`: será preciso entrar de novo.

Mais casos em [Solução de problemas](Solucao-de-Problemas).
