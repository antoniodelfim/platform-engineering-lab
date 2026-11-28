# Platform Engineering Lab

Portal interno de desenvolvedores com Backstage. O primeiro cenário é descobrir quem mantém um serviço, a qual sistema ele pertence e onde consultar o contrato da sua API.

## O que o lab demonstra

| Entidade | Exemplo | O que o desenvolvedor encontra |
| --- | --- | --- |
| Group | Banking Platform | Equipe responsável |
| System | Digital Banking | Sistema que agrupa o serviço e a API |
| Component | Account Statement Service | Serviço que fornece a API |
| API | Account Statement API | Contrato OpenAPI de consulta de extratos |

O Backstage lê as quatro entidades de [`catalog-info.yaml`](catalog-info.yaml). O catálogo usa as referências entre elas para exibir as relações de propriedade, sistema e API. A equipe e o domínio bancário são fictícios. O serviço está representado pelo catálogo e pelo contrato OpenAPI. A implementação em Spring Boot é o próximo marco.

## Rodar localmente

Use Linux, macOS ou WSL2 no Windows com Node.js 24 (a partir de 24.15), Corepack, Python 3 e ferramentas de compilação nativa. O projeto inclui a versão do Yarn usada pelo lockfile. Veja os [pré-requisitos do Backstage](https://backstage.io/docs/getting-started/#prerequisites).

```bash
git clone https://github.com/antoniodelfim/platform-engineering-lab.git
cd platform-engineering-lab
corepack enable
yarn install --immutable
yarn start
```

1. Abra [`http://localhost:3000`](http://localhost:3000) e clique em **Enter** para acessar como convidado.
2. No catálogo, abra **Account Statement Service**. Confira o time responsável e o sistema associado.
3. Abra **Account Statement API** na seção **APIs** para consultar o contrato, incluindo a rota `GET /accounts/{accountId}/statement`.

O catálogo inicial roda com SQLite em memória e arquivos locais. As entidades são carregadas novamente ao reiniciar. O login de convidado e essa configuração destinam-se ao desenvolvimento local.

## Validação

O workflow de [CI](.github/workflows/ci.yml) instala as dependências pelo lockfile, verifica TypeScript e roda os testes do Backstage. O teste de navegador passa pelo login de convidado e abre o serviço e a API do catálogo.

```bash
yarn tsc
yarn test --watch=false
yarn playwright install chromium
yarn test:e2e
```

## Próximos marcos

- Implementar a API de extratos em Spring Boot e testar os cenários de sucesso e conta inexistente.
- Criar um Software Template para gerar serviços com testes, CI e cadastro no catálogo.
- Documentar um procedimento operacional em TechDocs.
