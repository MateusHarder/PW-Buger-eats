# PW-Buger-eats

Testes automatizados end-to-end (E2E) para a página inicial e o fluxo de cadastro do [Buger Eats](https://buger-eats.vercel.app), usando Playwright e TypeScript.

Os cenários verificam conteúdo e navegação da página inicial, validações obrigatórias do formulário, consulta de CEP, dados de cadastro, métodos de entrega, validações de e-mail e CPF e arquivos enviados como CNH. As páginas seguem o padrão Page Object Model (POM).

## Tecnologias e dependências

- **Node.js 20.19+** e **Yarn 1.x** para instalar dependências e executar os comandos. O workflow de CI usa Node.js 20.
- **@playwright/test**: execução, automação do navegador e assertions.
- **TypeScript** e **@types/node**: código tipado e tipos do Node.js.
- **@faker-js/faker** e **faker-br**: geração de dados de teste.
- **dotenv**: carrega variáveis do arquivo `.env`.
- **allure-playwright**, **allure-js-commons** e **allure-commandline**: resultados e relatórios Allure.

As versões e scripts estão em `package.json`. `yarn.lock` e `package-lock.json` registram dependências para Yarn e npm; os comandos abaixo usam Yarn, como o workflow de CI.

## Instalação local

1. Instale [Node.js 20.19 ou superior](https://nodejs.org/) e Git.
2. Clone o repositório e entre na pasta:

   ```bash
   git clone https://github.com/Walterharder/PW-Buger-eats.git
   cd PW-Buger-eats
   ```

3. Habilite Corepack e ative o Yarn Classic (1.x), caso necessário:

   ```bash
   corepack enable
   corepack prepare yarn@1.22.22 --activate
   ```

4. Instale as dependências:

   ```bash
   yarn install
   ```

5. Instale o Chromium do Playwright:

   ```bash
   yarn playwright install chromium
   ```

   Em Linux/CI, instale também as dependências do sistema com `yarn playwright install --with-deps chromium`.

6. Crie `.env` na raiz do projeto (o arquivo é ignorado pelo Git) e defina a URL base:

   ```env
   BASE_URL=https://buger-eats.vercel.app
   ```

   Também é possível definir `BASE_URL` diretamente no ambiente. Os testes acessam o site remoto; não é necessário iniciar um servidor local da aplicação.

## Executar os testes

```bash
yarn test
```

O Playwright está configurado para Chromium. Scripts disponíveis em `package.json`:

| Comando | Descrição |
| --- | --- |
| `yarn test` | Executa todos os testes. |
| `yarn test:headed` | Executa com a janela do navegador visível. |
| `yarn test:debug` | Abre o modo de depuração do Playwright. |
| `yarn test:ui` | Abre a interface interativa de testes. |
| `yarn test:codegen` | Abre o Playwright Codegen; acrescente uma URL se desejar. |
| `yarn test:allure` | Executa os testes com os reporters de linha e Allure. |
| `yarn test:allure:report` | Serve os resultados Allure em um relatório local. |

Para executar um arquivo específico:

```bash
yarn test -- tests/e2e/home.spec.ts
yarn test -- tests/e2e/cadastro.spec.ts
```

A configuração (`playwright.config.ts`) carrega `.env`, define `BASE_URL`, locale `pt-BR`, fuso `America/Sao_Paulo`, uma worker, reporters de linha e Allure, screenshots em caso de falha e trace na primeira nova tentativa. Em CI há até duas tentativas; a variável `CI` também ativa a proteção contra `test.only`.

## Relatórios

O reporter Allure grava resultados em `allure-results/`. Para gerar e abrir o relatório localmente, é necessário ter Java instalado:

```bash
yarn test:allure
yarn test:allure:report
```

O workflow do GitHub Actions gera `allure-report/`, salva relatórios como artefatos e publica o relatório Allure no GitHub Pages. O script `yarn test:report` abre o relatório HTML padrão do Playwright, caso ele tenha sido gerado; o reporter HTML não está habilitado na configuração atual.

## Estrutura do projeto

```text
.
|-- .github/
|   `-- workflows/
|       `-- playwright.yml       # CI: testes, artefatos Allure e GitHub Pages
|-- tests/
|   |-- e2e/
|   |   |-- cadastro.spec.ts     # Testes do formulário de cadastro
|   |   `-- home.spec.ts         # Testes da página inicial e navegação
|   |-- fixture/
|   |   |-- cadastroData.json    # Dados e mensagens esperadas do cadastro
|   |   `-- homeData.json        # Textos esperados na página inicial
|   `-- support/
|       |-- arquivos/            # Arquivos de teste PDF e CSV
|       |-- helpers/
|       |   `-- cadastro.ts      # Helpers de cadastro e geração de CPF
|       |-- images/              # Imagem de CNH usada nos testes
|       `-- pages/
|           |-- cadastro/
|           |   |-- actions.ts   # Ações e verificações do cadastro
|           |   `-- elements.ts  # Seletores do formulário
|           `-- home/
|               |-- actions.ts   # Ações e verificações da página inicial
|               `-- elements.ts  # Seletores da página inicial
|-- .gitignore
|-- package.json                # Dependências e scripts
|-- package-lock.json           # Lockfile npm
|-- playwright.config.ts        # Configuração Playwright
|-- README.md
`-- yarn.lock                   # Lockfile Yarn
```

## CI (GitHub Actions)

O workflow `.github/workflows/playwright.yml` executa em `push` para `main`, pull requests direcionados a `main` e execução manual. Ele instala dependências e browsers, roda os testes e gera relatórios Allure. O deploy no GitHub Pages é feito para pushes em `main` e pull requests com destino a `main`. A URL de testes usa a variável `BASE_URL` do repositório, ou `https://buger-eats.vercel.app` como padrão.

## Observações

- O formulário consulta um serviço externo de CEP; os testes dependem do acesso à rede e da disponibilidade do site e do serviço.
- Os cenários usam dados gerados pelo Faker e um CPF gerado durante a execução. Os arquivos de upload de exemplo estão em `tests/support/`.
- Alguns cenários registram comportamentos identificados como bugs no site, envolvendo validação de CPF, e-mail e obrigatoriedade do WhatsApp. Consulte os comentários em `tests/e2e/cadastro.spec.ts`.

## Autor e licença

**Walter Mateus Harder** - licença MIT.
