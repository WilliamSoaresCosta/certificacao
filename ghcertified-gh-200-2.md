# GH-200 · GitHub Actions · Questões 46 a 90

[Voltar ao índice](README.md)

Questões e gabaritos do [GHCertified e seus colaboradores](https://github.com/v-fidelusaleksander/ghcertified), disponibilizados sob a [GPL-3.0](LICENSE-GHCERTIFIED.txt). Adaptado em 2 de dezembro de 2026 para exibir o gabarito ao clicar. O gabarito segue a fonte comunitária.

### 46. Você pode carregar apenas um único arquivo por vez ao usar a ação `actions/upload-artifact`



**A)** Falso  

**B)** Verdadeiro  

**C)** Apenas diretórios podem ser carregados, não arquivos individuais  

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/actions/using-workflows/storing-workflow-data-as-artifacts#uploading-build-and-test-artifacts) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-046.md)

</details>

### 47. No trabalho `deploy`, se você quiser acessar os binários (contendo sua aplicação) que foram criados no trabalho `build`, você deve



**A)** carregar os binários como artefatos em `build` e baixá-los em `deploy`

**B)** carregar os binários como artefatos em `deploy` e baixá-los em `build`

**C)** armazenar em cache os binários em `build` e ler os arquivos do cache em `deploy`

**D)** armazenar em cache os binários em `deploy` e ler os arquivos do cache em `build`

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/actions/using-workflows/storing-workflow-data-as-artifacts#comparing-artifacts-and-dependency-caching) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-047.md)

</details>

### 48. Um trabalho chamado `job2` está usando artefatos criados no `job1`. Portanto, é importante garantir que o `job1` seja concluído antes que o `job2` comece a procurar os artefatos. Como você deve criar essa dependência?



**A)** criar essa dependência usando a palavra-chave `needs` em `job2`

**B)** essa dependência é criada implicitamente ao usar `actions/download-artifact` para baixar o artefato do `job1`

**C)** criar essa dependência definindo `job2` após `job1` na definição do `.yaml` do fluxo de trabalho

**D)** criar essa dependência usando a palavra-chave `concurrency` em `job2`

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions#jobsjob_idneeds) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-048.md)

</details>

### 49. Qual é a verdade sobre `Starter Workflows`?

Selecione **3** alternativas.



**A)** Eles permitem que os usuários utilizem templates de workflows prontos para uso (ou que exigem alterações mínimas)

**B)** O GitHub fornece e mantém `Starter Workflows` para diferentes categorias, linguagens e ferramentas

**C)** Sua organização pode criar `Starter Workflows` personalizados para usuários dentro da sua organização

**D)** `Starter Workflows` não podem chamar workflows reutilizáveis

**E)** `Starter Workflows` são um recurso pago do GitHub

**F)** `Starter Workflows` são fornecidos prontos para uso e não podem ser modificados ou aprimorados



<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativas corretas · A, B, C**

- **F** · https://docs.github.com/en/actions/using-workflows/using-starter-workflows#using-starter-workflows

[Documentação oficial](https://docs.github.com/en/actions/how-tos/reuse-automations/create-workflow-templates) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-049.md)

</details>

### 50. As variáveis de configuração e secrets podem ser aplicadas a:

Selecione **3** alternativas.



**A)** Toda a organização ou repositórios selecionados em uma organização

**B)** Um único repositório

**C)** Um ambiente em um repositório

**D)** Um ambiente compartilhado entre vários repositórios



**E)** Vários repositórios que não compartilham uma organização/enterprise

**F)** Um workflow específico em um repositório



**G)** Um job específico em um workflow



<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativas corretas · A, B, C**

- **D** · Ambientes não podem ser compartilhados entre repositórios
- **F** · Variáveis de ambiente podem ser aplicadas a um workflow, variáveis de configuração não podem
- **G** · Variáveis de ambiente podem ser aplicadas a um workflow, variáveis de configuração não podem

[Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-050.md)

</details>

### 51. Quais são os três tipos de Actions?



**A)** `Docker container actions`, `JavaScript Actions`, `Composite Actions`

**B)** `Python Actions`, `JavaScript Actions`, `Custom Actions`

**C)** `Docker container Actions`, `JavaScript Actions`, `Custom Actions`

**D)** `Docker container actions`, `Java Actions`, `Composite Actions`

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/actions/creating-actions/about-custom-actions#types-of-actions) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-051.md)

</details>

### 52. Esta afirmação é verdadeira? `As ações de contêiner Docker geralmente são mais lentas que as ações JavaScript`

> As ações de contêiner Docker são mais lentas que as ações JavaScript

**A)** Verdadeiro

**B)** Falso



<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**

- **B** · Devido à latência para construir e recuperar o contêiner, as ações de contêiner Docker são mais lentas que as ações JavaScript.

[Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-052.md)

</details>

### 53. Ao criar uma GitHub Action personalizada, você precisa armazenar o código-fonte no diretório `.github/workflows`



**A)** Falso

**B)** Verdadeiro



**C)** Apenas se a action for reutilizável

**D)** Apenas para actions de contêiner Docker

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**

- **B** · Isso é válido para `workflows`, não para `actions`

[Documentação oficial](https://docs.github.com/en/actions/creating-actions/about-custom-actions#choosing-a-location-for-your-action) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-053.md)

</details>

### 54. Ao criar GitHub Actions personalizadas, em qual arquivo todas as `metadados` da ação devem ser definidos?

Exemplos de metadados: nome, descrição, saídas ou entradas obrigatórias

**A)** No arquivo `action.yml` ou `action.yaml` no repositório da ação

**B)** No arquivo `README` do repositório



**C)** É editado na interface do GitHub Marketplace quando publicado para compartilhamento

**D)** No arquivo `action.yml` ou `action.yaml` no repositório da ação, mas não é necessário se a ação não for destinada a ser compartilhada e usada pelo público



<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**

- **B** · Embora seja uma boa prática fazer isso, não é um requisito para que a ação funcione
- **D** · Todas as ações requerem o arquivo de metadados.

[Documentação oficial](https://docs.github.com/en/actions/reference/workflows-and-actions/metadata-syntax) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-054.md)

</details>

### 55. Um workflow foi inicialmente executado no `commit A` e falhou. Você corrigiu o workflow com o seguinte `commit B`. Quando você reexecutar esse workflow, ele será executado com o código de qual commit?



**A)** Ele será executado com o código do `commit A`

**B)** Ele será executado com o código do `commit B`



**C)** Você não pode reexecutar workflows no GitHub Actions. Você precisa acionar um novo workflow que será executado com as alterações mais recentes

**D)** Ele acionará dois workflows, um com o código do `commit A` e outro com o código do `commit B`

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**

- **B** · Reexecutar um workflow usa o mesmo SHA do commit e o Git ref do evento original que acionou a execução do workflow.

[Documentação oficial](https://docs.github.com/en/actions/managing-workflow-runs/re-running-workflows-and-jobs#about-re-running-workflows-and-jobs) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-055.md)

</details>

### 56. Como você pode exigir aprovações manuais por um mantenedor se a execução do workflow estiver direcionada para o ambiente `production`?



**A)** Usando regras de proteção de implantação

**B)** Definindo os revisores necessários no workflow `production`

**C)** Usando regras de proteção de branch

**D)** Aprovações manuais não são suportadas pelo GitHub Actions

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments#deployment-protection-rules) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-056.md)

</details>

### 57. O que é verdadeiro sobre ambientes?



**A)** Cada job em um workflow pode referenciar um único ambiente.

**B)** Cada workflow pode referenciar um único ambiente.

**C)** Cada job em um workflow pode referenciar no máximo dois ambientes.

**D)** Cada workflow pode referenciar no máximo dois ambientes.

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/actions/concepts/workflows-and-actions/deployment-environments) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-057.md)

</details>

### 58. Ao usar o GitHub Actions para acessar recursos em um dos provedores de nuvem (como AWS, Azure ou GCP), a maneira mais segura e recomendada de autenticar é



**A)** Usando OIDC

**B)** Usando Vault

**C)** Armazenando chaves de acesso em `secrets`



**D)** Armazenando chaves de acesso em `variables`



<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**

- **C** · Não é recomendado usar chaves de acesso de longa duração em caso de vazamentos de segurança ou ataques, como [injeção de script](https://docs.github.com/en/actions/security-guides/security-hardening-for-github-actions#understanding-the-risk-of-script-injections)
- **D** · Nenhum valor sensível deve ser armazenado em `variables`

[Documentação oficial](https://docs.github.com/en/actions/concepts/security/openid-connect) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-058.md)

</details>

### 59. Seu repositório de código aberto publicamente disponível contém um workflow com um gatilho de evento `pull_request`. Como você pode exigir aprovações para execuções de workflow acionadas a partir de forks do seu repositório?



**A)** Configurar aprovações obrigatórias para execuções de fork no repositório

**B)** Configurar regras de proteção de implantação para o repositório  



**C)** Configurar regras de proteção de branch para o repositório

**D)** O workflow não será acionado para forks se estiver usando o evento `pull_request`. Se você quiser fazer isso, deve usar o gatilho de evento `fork_pull_request` com a flag `require-approval`.

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**

- **B** · As regras de proteção de implantação são usadas para proteger ambientes.

[Documentação oficial](https://docs.github.com/en/actions/managing-workflow-runs/approving-workflow-runs-from-public-forks#about-workflow-runs-from-public-forks) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-059.md)

</details>

### 60. Qual das seguintes variáveis de ambiente padrão contém o nome da pessoa ou aplicativo que iniciou a execução do fluxo de trabalho?



**A)** `GITHUB_USER`

**B)** `GITHUB_REPOSITORY`

**C)** `GITHUB_WORKFLOW`

**D)** `GITHUB_ACTOR`

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · D**



[Documentação oficial](https://docs.github.com/en/actions/reference/environment-variables#default-environment-variables) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-060.md)

</details>

### 61. Quais das seguintes são variáveis de ambiente padrão no GitHub Actions?

Selecione **3** alternativas.



**A)** `GITHUB_REPOSITORY`

**B)** `GITHUB_WORKFLOW`

**C)** `GITHUB_ACTOR`

**D)** `GITHUB_USER`

**E)** `GITHUB_ORGANIZATION`

**F)** `GITHUB_TOKEN`

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativas corretas · A, B, C**



[Documentação oficial](https://docs.github.com/en/actions/reference/workflows-and-actions/variables#default-environment-variables) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-061.md)

</details>

### 62. Sua organização define um segredo `SomeSecret`, porém, ao referenciar esse segredo em um workflow usando `${{ secrets.SomeSecret }}`, ele fornece um valor diferente do esperado. Qual pode ser a razão para isso?



**A)** O segredo `SomeSecret` também está declarado no escopo do repositório

**B)** O segredo `SomeSecret` também está declarado no escopo da enterprise



**C)** A expressão `${{ secrets.SomeSecret }}` é usada apenas para segredos no escopo do repositório

**D)** Você precisa usar a API do GitHub para acessar segredos no escopo da organização

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**

- **B** · Se um segredo com o mesmo nome existir em múltiplos níveis, o segredo no nível mais baixo terá precedência.

[Documentação oficial](https://docs.github.com/en/actions/security-guides/using-secrets-in-github-actions#naming-your-secrets) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-062.md)

</details>

### 63. Qual é uma maneira correta de imprimir uma mensagem de depuração?



**A)** `echo "::debug::Watch out here!"`

**B)** `echo ":debug:Watch out here!"`

**C)** `echo "::debug::message=Watch out here!"`

**D)** `echo "Watch out here!" >> $GITHUB_DEBUG`

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/actions/using-workflows/workflow-commands-for-github-actions#example-setting-a-debug-message) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-063.md)

</details>

### 64. Como as organizações que utilizam o GitHub Enterprise Server podem habilitar a sincronização automática de ações do GitHub hospedadas por terceiros no GitHub.com para sua instância do GitHub Enterprise Server?



**A)** Usando o GitHub Connect



**B)** O GitHub Enterprise Server tem acesso a todas as ações do GitHub.com por padrão



**C)** Usando a ferramenta actions-sync



**D)** O GitHub Enterprise Server (GHES) não pode usar ações do GitHub.com devido à sua natureza local e à falta de acesso à internet.



<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**

- **A** · Quando ativado, o GitHub Connect será utilizado para estabelecer automaticamente uma conexão segura entre uma instância do GitHub Enterprise Server (GHES) e uma conta do GitHub Enterprise Cloud (GHEC) (GHEC é hospedado no GitHub.com). A conta GHEC serve como uma identidade confiável (autenticada) que o GitHub.com usa para autorizar a instância GHES a acessar ações hospedadas no GitHub.com.
- **B** · O GitHub Actions no GitHub Enterprise Server foi projetado para funcionar em ambientes sem acesso total à internet. Por padrão, os workflows não podem usar actions do GitHub.com ou do GitHub Marketplace.
- **C** · Embora a actions-sync possa ser usada para sincronizar repositórios de ações individuais do GitHub.com para uma empresa, essa é uma abordagem manual. Veja a [documentação](https://docs.github.com/en/enterprise-server@3.17/admin/github-actions/managing-access-to-actions-from-githubcom/manually-syncing-actions-from-githubcom#about-the-actions-sync-tool) para mais detalhes.
- **D** · Embora os workflows localizados em uma instância GHES não possam usar ações do GitHub.com nem ações do GitHub Marketplace por padrão, isso pode ser resolvido com o uso do GitHub Connect ou do actions-sync.

[Documentação oficial](https://docs.github.com/en/enterprise-server@3.17/admin/managing-github-actions-for-your-enterprise/managing-access-to-actions-from-githubcom/enabling-automatic-access-to-githubcom-actions-using-github-connect) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-064.md)

</details>

### 65. Onde você pode encontrar os registros de conectividade de rede para um self-hosted-runner do GitHub?



**A)** Na pasta `_diag` diretamente na máquina do runner

**B)** No GitHub.com na página específica desse Runner

**C)** Nos logs de execução do trabalho que foi executado nesse Runner

**D)** Nos logs de execução do trabalho que foi executado nesse Runner com o registro de depuração habilitado

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/actions/hosting-your-own-runners/managing-self-hosted-runners/monitoring-and-troubleshooting-self-hosted-runners#checking-self-hosted-runner-network-connectivity) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-065.md)

</details>

### 66. Como você pode validar que seu GitHub self-hosted-runner pode acessar todos os serviços necessários do GitHub?



**A)** Usando um script fornecido pelo GitHub na máquina runner

**B)** Tentando acessar a máquina runner por `ssh` para validar a conectividade de rede

**C)** Usando o workflow predefinido do GitHub Actions `network-connectivity.yml`

**D)** O GitHub validará automaticamente a conectividade de rede quando o aplicativo do runner for instalado na máquina runner

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/actions/hosting-your-own-runners/managing-self-hosted-runners/monitoring-and-troubleshooting-self-hosted-runners#checking-self-hosted-runner-network-connectivity) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-066.md)

</details>

### 67. Qual é a maneira correta de acionar um trabalho apenas se a variável de configuração `MY_VAR` tiver o valor `MY_VALUE`?



**A)** Criando a seguinte condicional no nível do trabalho

```yaml
my-job:
  if: ${{ vars.MY_VAR == 'MY_VALUE' }}
```

**B)** Criando a seguinte condicional no nível do trabalho

```yaml
my-job:
  if: ${{ vars.MY_VAR }} == 'MY_VALUE'
```

**C)** Não é possível porque variáveis de configuração não podem ser usadas em condicionais `if`



**D)** Não é possível porque variáveis de configuração não podem ser usadas em condicionais `if` no nível do trabalho



<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**

- **B** · Incorreto, apenas `vars.MY_VAR` é avaliado dentro de `${{ }}`; isso gera um texto como `some_value == 'MY_VALUE'`, e o GitHub trata essa string não vazia como verdadeira (truthy), em vez de realizar a comparação
- **B** · Veja https://docs.github.com/en/actions/reference/workflows-and-actions/expressions#literals
- **C** · Isso é verdadeiro para `secrets`, mas não para variáveis de configuração
- **D** · Isso é verdadeiro para `secrets`, mas não para variáveis de configuração

[Documentação oficial](https://docs.github.com/en/actions/learn-github-actions/contexts#example-usage-of-the-vars-context) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-067.md)

</details>

### 68. Para executar um `step` apenas se o segredo `MY_SECRET` tiver sido configurado, você pode:



**A)** Definir o segredo `MY_SECRET` como uma variável de ambiente no nível do job e, em seguida, referenciar essa variável de ambiente para executar condicionalmente aquele step

```yaml
my-job:
  runs-on: ubuntu-latest
  env:
    my_secret: ${{ secrets.MY_SECRET }}
  steps:
    - if: ${{ env.my_secret != '' }}
```

**B)** Criando a seguinte condicional no nível do job

```yaml
my-job:
  runs-on: ubuntu-latest
  if: ${{ secrets.MY_SECRET == '' }}
```

**C)** Criando a seguinte condicional no nível do step

```yaml
my-job:
  runs-on: ubuntu-latest
  steps:
    - if: ${{ secrets.MY_SECRET == '' }}
```

**D)** Criando a seguinte condicional no nível do step

```yaml
my-job:
  runs-on: ubuntu-latest
  steps:
    - if: ${{ secrets.MY_SECRET }}
```

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**

- **B** · segredos não podem ser referenciados diretamente em condicionais if:
- **C** · segredos não podem ser referenciados diretamente em condicionais if:
- **D** · segredos não podem ser referenciados diretamente em condicionais if:

[Documentação oficial](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions#example-using-secrets) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-068.md)

</details>

### 69. Como você pode usar a API do GitHub para baixar os logs de execução do workflow?



**A)** `GET /repos/{owner}/{repo}/actions/runs/{run_id}/logs`

**B)** `POST /repos/{owner}/{repo}/actions/runs/{run_id}/logs`

**C)** `HEAD /repos/{owner}/{repo}/actions/runs/{run_id}/logs`

**D)** `PUT /repos/{owner}/{repo}/actions/runs/{run_id}/logs`

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/rest/actions/workflow-runs?apiVersion=2022-11-28#download-workflow-run-logs) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-069.md)

</details>

### 70. Como você pode usar a GitHub API para criar ou atualizar um segredo de repositório?



**A)** `PUT /repos/{owner}/{repo}/actions/secrets/{secret_name}`

**B)** `POST /repos/{owner}/{repo}/actions/secrets/{secret_name}`



**C)** `HEAD /repos/{owner}/{repo}/actions/secrets/{secret_name}`

**D)** `GET /repos/{owner}/{repo}/actions/secrets/{secret_name}`

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**

- **B** · `POST` não é válido para este endpoint. Somente `PUT` pode criar ou atualizar segredos de repositório.

[Documentação oficial](https://docs.github.com/en/rest/actions/secrets?create-or-update-a-repository-secret=&apiVersion=2022-11-28#create-or-update-a-repository-secret) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-070.md)

</details>

### 71. Como você pode substituir um GitHub Secret de nível organizacional `API_KEY` com um valor diferente ao trabalhar dentro de um repositório?

Selecione **2** alternativas.



**A)** Criando um secret do repositório com o mesmo nome `API_KEY`

**B)** Criando um secret de ambiente com o mesmo nome `API_KEY`

**C)** Criando um secret da empresa com o mesmo nome `API_KEY`

**D)** Criando um secret da empresa com o nome `OVERRIDE_API_KEY`

**E)** Criando um secret do repositório com o nome `OVERRIDE_API_KEY`

**F)** Criando um secret de ambiente com o nome `OVERRIDE_API_KEY`

**G)** Criando um secret do repositório com o nome `REPOSITORY_API_KEY`

**H)** Criando um secret de ambiente com o nome `ENVIRONMENT_API_KEY`

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativas corretas · A, B**



[Documentação oficial](https://docs.github.com/en/actions/reference/security/secrets) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-071.md)

</details>

### 72. Quais componentes podem ser reutilizados dentro de uma Organização no GitHub?

Selecione **4** alternativas.



**A)** Secrets

**B)** Variáveis de Configuração

**C)** Self Hosted Runners

**D)** Modelos de Workflow

**E)** Artifacts  



**F)** Cache  



**G)** Variáveis de Ambiente  



<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativas corretas · A, B, C, D**

- **E** · Artifacts são utilizados para preservar dados após a conclusão de um job e/ou compartilhar esses dados com outro job dentro do mesmo workflow.
- **F** · O Cache pode ser reutilizado entre workflows dentro de um único repositório.
- **G** · Variáveis de ambiente podem ser escopadas para um passo, job ou workflow. Elas não podem ser compartilhadas entre workflows/repositórios ou organizações.

[Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-072.md)

</details>

### 73. Quantos jobs serão executados no seguinte workflow?

```yaml
jobs:
  matrix-job:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        pet: [cat, dog]
        color: [pink, brown]
        include:
          - color: white
            pet: dog
    steps:
      - run: echo "Hello ${{ matrix.color }} ${{ matrix.pet }}"
```

**A)** 5

**B)** 4

**C)** 6

**D)** 7

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/actions/using-jobs/using-a-matrix-for-your-jobs#using-a-matrix-strategy) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-073.md)

</details>

### 74. Qual das seguintes variáveis de ambiente padrão contém o nome completo (por exemplo, `octocat/hello-world`) do repositório onde o workflow está sendo executado?



**A)** `GITHUB_REPOSITORY`

**B)** `GITHUB_REPOSITORY_ID`

**C)** `GITHUB_REPOSITORY_OWNER`

**D)** `GITHUB_REPOSITORY_OWNER_ID`

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/actions/reference/environment-variables#default-environment-variables) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-074.md)

</details>

### 75. Em um workflow que possui vários jobs, todos executados em runners hospedados pelo GitHub, é verdade que todos os jobs estão garantidos a serem executados na mesma máquina runner?



**A)** Não

**B)** Sim



**C)** Apenas se forem executados em paralelo



**D)** Apenas se usarem o mesmo rótulo `runs-on`



<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**

- **B** · Cada job é executado em uma nova instância de uma imagem de runner especificada por runs-on
- **C** · Cada job é executado em uma nova instância de uma imagem de runner especificada por runs-on
- **D** · Cada job é executado em uma nova instância de uma imagem de runner especificada por runs-on

[Documentação oficial](https://docs.github.com/en/actions/using-jobs/choosing-the-runner-for-a-job#choosing-github-hosted-runners) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-075.md)

</details>

### 76. Qual é a quantidade máxima de workflows reutilizáveis que podem ser chamados a partir de um único arquivo de workflow?



**A)** 20

**B)** 5

**C)** 1

**D)** 10

**E)** 50

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · E**



[Documentação oficial](https://docs.github.com/en/actions/reference/workflows-and-actions/reusing-workflow-configurations#limitations-of-reusable-workflows) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-076.md)

</details>

### 77. O que é um self-hosted runner?



**A)** Um self-hosted runner é um sistema que você implementa e gerencia para executar jobs do GitHub Actions no GitHub.com

**B)** Um self-hosted runner é um sistema para enviar código para um servidor privado

**C)** Um self-hosted runner é um sistema para ser capaz de criar cargas de trabalho automaticamente

**D)** Um self-hosted runner é um sistema para gerenciar pull requests de usuários da organização

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/actions/concepts/runners/self-hosted-runners) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-077.md)

</details>

### 78. Qual das seguintes afirmações sobre GitHub Workflows e Actions está correta?



**A)** Cada action é composta por um ou mais workflows, que são compostos por um ou mais jobs, e cada job é composto por um ou mais steps

**B)** Cada workflow é composto por uma ou mais actions, que são compostas por um ou mais jobs, e cada job é composto por um ou mais steps

**C)** Cada workflow é composto por um ou mais jobs, que são compostos por um ou mais steps, e cada step é uma action ou um script

**D)** Cada action é composta por um ou mais jobs, que são compostos por um ou mais steps, e cada step é um workflow

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · C**



[Documentação oficial](https://docs.github.com/en/actions/get-started/understand-github-actions) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-078.md)

</details>

### 79. Em qual commit e branch os workflows agendados são executados no GitHub Actions?



**A)** Os workflows agendados são executados no commit específico na branch mais recentemente modificada.



**B)** Os workflows agendados são executados no commit específico na branch main.



**C)** Os workflows agendados são executados no commit mais recente na branch padrão do repositório.

**D)** Os workflows agendados são executados no commit mais recente na branch main.



<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · C**

- **A** · incorreto, tanto commit específico quanto na branch mais recentemente modificada
- **B** · incorreto, tanto commit específico quanto na branch main
- **D** · commit mais recente está correto, mas a branch main não está correta

[Documentação oficial](https://docs.github.com/en/actions/using-workflows/events-that-trigger-workflows#schedule) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-079.md)

</details>

### 80. Qual é a sintaxe correta para definir o diretório para todos os comandos `run` em um workflow?



**A)** definir `working-directory` em `defaults.run`

```yaml
defaults:
  run:
    shell: bash
    working-directory: ./scripts
```

**B)** definir `directory` em `defaults.run`

```yaml
defaults:
  run:
    shell: bash
    directory: ./scripts
```

**C)** definir `working-directory` em `job`

```yaml
defaults:
  run:
    shell: bash
job:
  working-directory: ./scripts
```

**D)** definir `directory` em `job`

```yaml
defaults:
  run:
    shell: bash
job:
  directory: ./scripts
```

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions#defaultsrunworking-directory) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-080.md)

</details>

### 81. Como você pode reutilizar um fluxo de trabalho definido em vários repositórios?

Selecione **2** alternativas.



**A)** Copiando o arquivo de fluxo de trabalho para cada repositório

**B)** Usando modelos de fluxo de trabalho

**C)** Criando uma ação reutilizável

**D)** Definindo o fluxo de trabalho em um repositório central

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativas corretas · B, D**



[Documentação oficial](https://docs.github.com/en/actions/how-tos/reuse-automations/create-workflow-templates) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-081.md)

</details>

### 82. Como você pode garantir que um job seja executado apenas em um branch específico?



**A)** Usando o filtro branches

**B)** Usando o filtro runs-on

**C)** Usando o filtro jobs

**D)** Usando a palavra-chave branch

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions#using-filters) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-082.md)

</details>

### 83. O que a palavra-chave `needs` faz em um workflow do GitHub Actions?



**A)** Especifica as dependências de um job

**B)** Define variáveis de ambiente

**C)** Configura o ambiente

**D)** Dispara um job com base em um evento

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions#jobsjob_idneeds) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-083.md)

</details>

### 84. Qual palavra-chave permite que você defina variáveis de ambiente em um workflow do GitHub Actions?



**A)** env

**B)** vars

**C)** secrets

**D)** config

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions#jobsjob_idenv) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-084.md)

</details>

### 85. Qual é o propósito da palavra-chave `with` em um workflow do GitHub Actions?



**A)** Definir variáveis de ambiente

**B)** Especificar parâmetros de entrada para uma action

**C)** Configurar dependências

**D)** Acionar outro workflow

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · B**



[Documentação oficial](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions#jobsjob_idstepswith) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-085.md)

</details>

### 86. Qual das seguintes sintaxes do GitHub Actions é usada para executar múltiplos comandos em uma única etapa?



**A)** Usar && para encadear comandos

**B)** Definir comandos em um array

**C)** Usar uma string multilinha com |

**D)** Separar comandos com um ponto e vírgula ;

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · C**



[Documentação oficial](https://docs.github.com/en/enterprise-cloud@latest/actions/using-workflows/workflow-commands-for-github-actions#example-of-a-multiline-string) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-086.md)

</details>

### 87. Como você pode armazenar em cache dependências para acelerar a execução do workflow?



**A)** Usando a palavra-chave cache

**B)** Usando a action actions/cache

**C)** Armazenando-as no repositório

**D)** Usando a palavra-chave store

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · B**



[Documentação oficial](https://docs.github.com/en/enterprise-cloud@latest/actions/using-workflows/caching-dependencies-to-speed-up-workflows#about-caching-workflow-dependencies) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-087.md)

</details>

### 88. O que a palavra-chave `matrix` faz em um workflow do GitHub Actions?



**A)** Permite definir várias configurações de trabalho para serem executadas em paralelo

**B)** Define variáveis de ambiente para o trabalho

**C)** Aciona workflows com base em um cronograma

**D)** Define segredos para o workflow

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/enterprise-cloud@latest/actions/how-tos/write-workflows/choose-what-workflows-do/run-job-variations) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-088.md)

</details>

### 89. Qual das opções a seguir pode ser usada para limitar o número de jobs simultâneos executando em um workflow do GitHub Actions?



**A)** concurrency

**B)** limit

**C)** max-jobs

**D)** parallelism

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/enterprise-cloud@latest/actions/how-tos/write-workflows/choose-when-workflows-run/control-workflow-concurrency) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-089.md)

</details>

### 90. Qual é o tempo limite padrão para um trabalho do GitHub Actions?



**A)** 30 minutos  

**B)** 60 minutos  

**C)** 120 minutos  

**D)** 360 minutos  

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · D**



[Documentação oficial](https://docs.github.com/en/actions/reference/limits#existing-system-limits) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-090.md)

</details>

