# demo-jenkins

Projeto de demonstração de **Integração Contínua (CI)** com **Jenkins** e **Node.js**. Contém uma aplicação mínima (função `soma`), testes automatizados e um `Jenkinsfile` com um pipeline declarativo que faz build, executa verificações em paralelo e simula um deploy.

## Sumário

- [Estrutura do projeto](#estrutura-do-projeto)
- [Pré-requisitos](#pré-requisitos)
- [Como executar localmente](#como-executar-localmente)
- [Scripts disponíveis](#scripts-disponíveis)
- [Pipeline Jenkins](#pipeline-jenkins)
- [Configuração no Jenkins](#configuração-no-jenkins)
- [Observações de segurança](#observações-de-segurança)
- [Próximos passos](#próximos-passos)

## Estrutura do projeto

```
demo-jenkins-/
├── Jenkinsfile        # Definição do pipeline (declarative pipeline)
├── index.js           # Aplicação de exemplo: função soma(a, b)
├── index.test.js      # Teste unitário usando o test runner nativo do Node
├── package.json       # Metadados e scripts npm
└── package-lock.json
```

## Pré-requisitos

- [Node.js](https://nodejs.org/) 20 ou superior (usa o módulo nativo `node:test`)
- npm
- Para o pipeline: uma instância do [Jenkins](https://www.jenkins.io/) com o plugin **NodeJS**

O projeto **não possui dependências externas**.

## Como executar localmente

```bash
# Clonar o repositório
git clone https://github.com/Nathan7700/demo-jenkins-.git
cd demo-jenkins-

# Instalar dependências (nenhuma externa)
npm install

# Rodar os testes
npm test
```

### Exemplo de uso

```js
const { soma } = require('./index');

console.log(soma(2, 3)); // 5
```

## Scripts disponíveis

| Comando             | Descrição                                                      |
| ------------------- | -------------------------------------------------------------- |
| `npm test`          | Executa os testes com `node --test index.test.js`              |
| `npm run test:unit` | Alias para os testes unitários                                 |
| `npm run lint`      | Verifica a sintaxe de `index.js` com `node --check`            |

## Pipeline Jenkins

O `Jenkinsfile` define um pipeline declarativo com as seguintes etapas:

| Etapa         | O que faz                                                         |
| ------------- | ----------------------------------------------------------------- |
| **Build**     | Instala as dependências com `npm install`                         |
| **Lint**      | *(em paralelo)* Etapa de análise estática (atualmente simulada)   |
| **Unit Test** | *(em paralelo)* Executa `npm test`                                |
| **Deploy**    | Simula um deploy utilizando uma credencial do Jenkins             |

```
Build ──► ┌─ Lint ──────┐ ──► Deploy
          └─ Unit Test ─┘
```

Detalhes:

- **Agent:** `any`
- **Ferramenta:** Node.js via instalação `node-20` configurada no Jenkins
- **Credencial:** `meu-token`, injetada na variável de ambiente `MEU_TOKEN`

## Configuração no Jenkins

1. **Instale o plugin NodeJS** em *Manage Jenkins → Plugins*.
2. **Configure a instalação do Node** em *Manage Jenkins → Tools → NodeJS installations*, com o nome exato `node-20` (versão 20.x).
3. **Crie a credencial** em *Manage Jenkins → Credentials*, do tipo *Secret text*, com o ID `meu-token`.
4. **Crie um job** do tipo *Pipeline* (ou *Multibranch Pipeline*):
   - *Definition:* `Pipeline script from SCM`
   - *SCM:* Git
   - *Repository URL:* `https://github.com/Nathan7700/demo-jenkins-.git`
   - *Script Path:* `Jenkinsfile`
5. Execute o job com **Build Now**.

## Observações de segurança

- O estágio de **Deploy** imprime o valor de `$MEU_TOKEN` no `echo`. O Jenkins mascara credenciais nos logs, mas é uma boa prática **nunca imprimir segredos**, mesmo em demonstrações.
- Prefira usar a credencial apenas dentro de comandos que realmente precisem dela (por exemplo, autenticação em um registry ou servidor de deploy).

## Próximos passos

- Substituir o estágio **Lint** simulado por `npm run lint` ou por uma ferramenta como o ESLint.
- Adicionar mais testes e relatório de cobertura (por exemplo, com `c8`).
- Implementar um deploy real (Docker, SSH, serviço de nuvem, etc.).
- Configurar *webhooks* do GitHub para disparar o pipeline automaticamente a cada push.
- Adicionar notificações (e-mail, Slack) para falhas no pipeline.

## Histórico

O repositório evoluiu em etapas: commit inicial, app de exemplo, adição do `Jenkinsfile`, simulação de falha em teste, testes em paralelo com credencial e correção dos comandos para ambiente Linux (`sh`).

## Licença

Nenhuma licença definida. Adicione um arquivo `LICENSE` caso queira definir os termos de uso.
