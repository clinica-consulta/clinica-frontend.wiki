# Instalação e configuração

Como baixar, configurar e rodar a interface no seu computador.

## Pré-requisitos

| Ferramenta | Observação |
|---|---|
| **Node.js 20.19+ ou 22.12+** | Exigência do Vite 8 (`engines` do pacote `vite`). Use uma versão LTS atual. |
| **npm** (vem com o Node) ou **Bun** (opcional) | O repositório traz o `bun.lock` (e o `bunfig.toml`), mas não traz `package-lock.json`. Os dois gerenciadores funcionam com o `package.json`. |
| **Git** | Para clonar o repositório. |
| **API rodando** | A interface não tem dados próprios: precisa da [API](https://github.com/clinica-consulta/clinica-backend), local ou publicada. |

> O `bunfig.toml` liga uma proteção do Bun que ignora versões de pacotes publicadas há menos de 24 horas (`minimumReleaseAge`). Se o Bun recusar alguma versão muito recente, esse é o motivo.

## 1. Clonar e instalar

```sh
git clone https://github.com/clinica-consulta/clinica-frontend.git
cd clinica-frontend

# com npm
npm install

# ou com Bun
bun install
```

O `package.json` tem um `overrides` que fixa o `rolldown` (empacotador usado pelo Vite 8) na versão `1.2.1`.

## 2. Configurar o endereço da API

A interface lê uma única variável de ambiente:

| Variável | Padrão | Para que serve |
|---|---|---|
| `VITE_API_URL` | `http://localhost:3000/api` | Endereço base da API. Todas as chamadas são feitas para `${VITE_API_URL}/rota`. |

Copie o modelo e ajuste se precisar:

```sh
cp .env.example .env
```

Conteúdo do `.env.example`:

```
VITE_API_URL=http://localhost:3000/api
```

Regras importantes:

- O endereço **precisa terminar em `/api`** (a API publica as rotas debaixo desse prefixo). Uma barra no final é removida automaticamente.
- Sem o arquivo `.env`, o site usa `http://localhost:3000/api`.
- Como o nome começa com `VITE_`, o valor é embutido no código **no momento do build**. Mudou a variável? Reinicie o `dev` ou gere o build de novo.
- Para usar a API publicada sem rodar a API localmente:

```
VITE_API_URL=https://clinica-senai-api.onrender.com/api
```

> A API publicada precisa aceitar o seu endereço local no CORS (variável `CORS_ORIGIN` da API). Se o navegador bloquear as chamadas, rode a API localmente.

## 3. Rodar em desenvolvimento

```sh
npm run dev      # ou: bun run dev
```

O servidor de desenvolvimento abre em **http://localhost:8080** (porta definida pela configuração do Vite usada no projeto). Alterações no código recarregam a página sozinhas.

Para entrar, use um usuário existente na API (por exemplo, os criados pelo seed da API) ou crie uma conta de paciente pela aba **Cadastre-se**.

## Comandos disponíveis

| Comando | O que faz |
|---|---|
| `npm run dev` | Servidor de desenvolvimento (`vite dev`). |
| `npm run build` | Build de produção (`vite build`), gerado em `.output/`. |
| `npm run build:dev` | Build em modo desenvolvimento (`vite build --mode development`). |
| `npm run preview` | Serve localmente o build gerado (`vite preview`). |
| `npm run lint` | ESLint em todo o projeto (`eslint .`), com as regras do React Hooks e do Prettier. |
| `npm run format` | Formata o código com o Prettier (`prettier --write .`). |
| `npx tsc --noEmit` | Verificação de tipos. **Não há script** `typecheck` no `package.json`; rode o TypeScript direto. |

Com o Bun, troque `npm run` por `bun run` (e `npx` por `bunx`).

## Configuração do TypeScript

O `tsconfig.json` é rigoroso, o que ajuda a pegar erros cedo:

- `strict`, `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`, `noPropertyAccessFromIndexSignature`, `noImplicitReturns`.
- Por causa de `noPropertyAccessFromIndexSignature`, campos lidos de objetos genéricos aparecem no código como `raw["campo"]`, e variáveis de ambiente como `import.meta.env["VITE_API_URL"]`.
- Alias `@/` aponta para `src/` (ex.: `import { useClinic } from "@/lib/clinic-store"`).

## Configuração do Vite

O `vite.config.ts` usa um pacote de configuração pronto para TanStack Start, que **já inclui** os plugins do TanStack Start, React, Tailwind CSS, caminhos do `tsconfig`, Nitro (só no build), injeção das variáveis `VITE_*` e o alias `@`. Não adicione esses plugins de novo no arquivo, ou eles ficam duplicados.

A única opção própria do projeto é apontar a entrada do servidor para `src/server.ts`, que trata erros graves da renderização no servidor e devolve uma página de erro amigável:

```ts
export default defineConfig({
  tanstackStart: {
    server: { entry: "server" },
  },
});
```

## Próximos passos

- Entenda a organização do código em [Arquitetura](Arquitetura).
- Publique o site seguindo [Implantação](Implantacao).
- Algo deu errado? Veja [Solução de problemas](Solucao-de-Problemas).
