# GH-200 · GitHub Actions · Questões 1 a 45

[Voltar ao índice](README.md)

Questões e gabaritos do [GHCertified e seus colaboradores](https://github.com/v-fidelusaleksander/ghcertified), disponibilizados sob a [GPL-3.0](LICENSE-GHCERTIFIED.txt). Adaptado em 2 de dezembro de 2026 para exibir o gabarito ao clicar. O gabarito segue a fonte comunitária.

### 1. Qual declaração está correta em relação ao repasse de permissões para workflows reutilizáveis?



**A)** As permissões do `GITHUB_TOKEN` repassadas do workflow chamador só podem ser reduzidas pelo workflow chamado.

**B)** As permissões do `GITHUB_TOKEN` repassadas do workflow chamador só podem ser elevadas pelo workflow chamado.

**C)** As permissões do `GITHUB_TOKEN` repassadas do workflow chamador podem ser tanto reduzidas quanto elevadas pelo workflow chamado.

**D)** As permissões do `GITHUB_TOKEN` repassadas do workflow chamador não podem ser nem reduzidas nem elevadas pelo workflow chamado.

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/actions/using-workflows/reusing-workflows#access-and-permissions) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-001.md)

</details>

### 2. Quais são os diferentes níveis de permissão que você pode atribuir ao `GITHUB_TOKEN` no bloco de `permissions`?



**A)** none, write, read

**B)** read, write, delete

**C)** read, write

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/actions/tutorials/authenticate-with-github_token) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-002.md)

</details>

### 3. Você pode usar `permissions` para modificar as permissões do `GITHUB_TOKEN` em:

Selecione **2** alternativas.



**A)** Nível de workflow

**B)** Nível de job

**C)** Nível de etapa

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativas corretas · A, B**



[Documentação oficial](https://docs.github.com/en/actions/tutorials/authenticate-with-github_token) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-003.md)

</details>

### 4. Os GitHub Actions são gratuitos para repositórios públicos?



**A)** Sim, ao usar os runners padrão hospedados pelo GitHub

**B)** Não, todo uso dos GitHub Actions é cobrado

**C)** Sim, mas apenas para os primeiros 2.000 minutos por mês

**D)** Não, somente os runners auto-hospedados são gratuitos para repositórios públicos

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/billing/concepts/product-billing/github-actions#how-use-of-github-actions-is-measured) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-004.md)

</details>

### 5. Qual desses não é um evento válido que pode disparar um workflow?



**A)** Clonando o repositório

**B)** Fazendo um commit em um arquivo na branch master

**C)** Uma branch é criada

**D)** Adicionando um rótulo a um pull request

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/actions/using-workflows/events-that-trigger-workflows#about-events-that-trigger-workflows) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-005.md)

</details>

### 6. Qual é verdadeiro sobre os workflows?

Selecione **3** alternativas.



**A)** Workflows podem executar um ou múltiplos jobs ao mesmo tempo

**B)** Workflows podem ser acionados manualmente, por um evento ou executados em uma programação

**C)** Workflows precisam ser definidos no diretório `.github/workflows`

**D)** Workflows só podem ser executados em uma programação

**E)** Workflow pode executar apenas um job por vez

**F)** Workflows são escritos em qualquer um dos formatos `.yaml`, `.json` ou `.toml`



**G)** Workflows podem ser compartilhados no GitHub Marketplace



<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativas corretas · A, B, C**

- **F** · Workflows só podem ser definidos no formato `.yaml`
- **G** · Actions (não workflows) podem ser compartilhados no GitHub Marketplace

[Documentação oficial](https://docs.github.com/en/actions/concepts/workflows-and-actions/workflows) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-006.md)

</details>

### 7. Quais componentes são necessários para um workflow?

Selecione **2** alternativas.



**A)** Um ou mais eventos que irão acionar o workflow

**B)** Um ou mais jobs

**C)** Nome do workflow

**D)** Branches definidas nas quais o workflow será executado

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativas corretas · A, B**



[Documentação oficial](https://docs.github.com/en/actions/using-workflows/about-workflows#workflow-basics) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-007.md)

</details>

### 8. Qual evento é acionado por uma ação de webhook fora do repositório?



**A)** repository_dispatch

**B)** webhook_dispatch

**C)** workflow_dispatch

**D)** remote_dispatch

**E)** api_dispatch

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-008.md)

</details>

### 9. Os Workflows são definidos em qual formato?



**A)** yaml

**B)** toml

**C)** json

**D)** xml

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-009.md)

</details>

### 10. Onde você deve armazenar dados sensíveis, como senhas ou certificados, que serão usados em workflows



**A)** secrets

**B)** config variables

**C)** vault

**D)** environment variables

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-010.md)

</details>

### 11. Em um workflow com múltiplos jobs, o comportamento padrão é:



**A)** Todos os jobs são executados em paralelo

**B)** Os jobs são executados em sequência

**C)** Os jobs são executados com base na ordem em que estão definidos no arquivo do workflow

**D)** Apenas o primeiro job é executado, os outros requerem aprovação manual

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/actions/using-workflows/about-workflows#creating-dependent-jobs) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-011.md)

</details>

### 12. Se o job B precisar que o job A seja concluído, você deve:



**A)** usar a palavra-chave `needs` no job B para criar essa dependência

**B)** usar a palavra-chave `needs` no job A para criar essa dependência

**C)** usar a palavra-chave `requires` no job B para criar essa dependência

**D)** usar a palavra-chave `requires` no job A para criar essa dependência

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/actions/using-workflows/about-workflows#creating-dependent-jobs) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-012.md)

</details>

### 13. Em um workflow com vários jobs, se o job A falhar, então:



**A)** os jobs que dependem do job A são ignorados

**B)** os jobs que dependem do job A falham

**C)** o workflow cancela imediatamente todos os outros jobs

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-jobs#defining-prerequisite-jobs) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-013.md)

</details>

### 14. Este código executará 6 jobs diferentes em paralelo usando a estratégia de matriz. Você pode usar a estratégia de matriz para paralelizar fluxos de trabalho inteiros?

```yaml
jobs:
  example_matrix:
    strategy:
      matrix:
        version: [10, 12, 14]
        os: [ubuntu-latest, windows-latest]
```

**A)** Sim

**B)** Não

**C)** Somente se os fluxos de trabalho estiverem no mesmo repositório

**D)** Somente com runners hospedados por conta própria

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/actions/using-workflows/reusing-workflows#using-a-matrix-strategy-with-a-reusable-workflow) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-014.md)

</details>

### 15. Qual definição de trabalho de matriz é sintaticamente correta?



**A)** ```yaml

jobs:
  example_matrix:
    strategy:
      matrix:
        version: [10, 12, 14]
        os: [ubuntu-latest, windows-latest]
```

**B)** ```yaml

jobs:
  example_matrix:
    matrix:
      strategy:
        version: [10, 12, 14]
        os: [ubuntu-latest, windows-latest]
```

**C)** ```yaml

jobs:
  example_matrix:
    matrix:
      version: [10, 12, 14]
      os: [ubuntu-latest, windows-latest]
```

**D)** ```yaml

jobs:
  matrix:
    version: [10, 12, 14]
    os: [ubuntu-latest, windows-latest]
```

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/actions/using-jobs/using-a-matrix-for-your-jobs#using-a-matrix-strategy) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-015.md)

</details>

### 16. Como você acessa variáveis de matriz em um trabalho de estratégia de matriz?



**A)** Usando o contexto `vars`

**B)** Usando o contexto `matrix`

**C)** Usando o contexto `job`

**D)** Usando o contexto `jobs`

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · B**



[Documentação oficial](https://docs.github.com/en/actions/using-jobs/using-a-matrix-for-your-jobs#using-a-matrix-strategy) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-016.md)

</details>

### 17. Ao usar os eventos `pull_request` e `pull_request_target`, como você configura o workflow para ser executado apenas ao direcionar para a branch `prod`?



**A)** Usando o filtro `branches`

**B)** Usando o filtro `branch`

**C)** Você cria o workflow apenas na branch `prod`

**D)** Usando padrões globais

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/actions/using-workflows/triggering-a-workflow#using-filters-to-target-specific-branches-for-pull-request-events) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-017.md)

</details>

### 18. Este workflow será executado em todos os pull requests onde:

```yaml
on:
  pull_request:
    branches:
      - 'release/**'
      - '!release/**-alpha'
```

**A)** o nome da branch de destino começa com `release`, mas não termina com `-alpha`

**B)** o nome da branch de destino começa com `release`

**C)** o nome da branch de origem começa com `release`, mas não termina com `-alpha`

**D)** o nome da branch de origem começa com `release`

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/actions/using-workflows/triggering-a-workflow#example-including-and-excluding-branches) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-018.md)

</details>

### 19. Preencha o espaço em branco: Ao usar filtros de evento `push`, você pode usar padrões de <____> para direcionar vários branches



**A)** glob

**B)** regex

**C)** scheme

**D)** action

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/actions/using-workflows/triggering-a-workflow#using-filters-to-target-specific-branches-or-tags-for-push-events) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-019.md)

</details>

### 20. Qual evento permite que você inicie manualmente um workflow na interface do GitHub?



**A)** workflow_dispatch

**B)** manual_dispatch

**C)** workflow_trigger

**D)** manual_trigger

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/manually-run-a-workflow) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-020.md)

</details>

### 21. Quais são os tipos possíveis de uma variável de entrada para um workflow acionado manualmente?

Selecione **5** alternativas.



**A)** choice

**B)** boolean

**C)** string

**D)** number

**E)** environment

**F)** dropdown

**G)** select

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativas corretas · A, B, C, D, E**



[Documentação oficial](https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions#onworkflow_dispatchinputsinput_idtype) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-021.md)

</details>

### 22. Um workflow que tem apenas o gatilho de evento `workflow_dispatch` pode ser acionado usando a REST API do GitHub



**A)** Verdadeiro

**B)** Falso

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions#onworkflow_dispatchinputs) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-022.md)

</details>

### 23. Para parar a execução de um workflow temporariamente sem modificar o código fonte, você deve



**A)** Usar a opção `Disable workflow` no GitHub Actions

**B)** Remover secrets necessários para este workflow

**C)** Excluir o ambiente necessário para este workflow

**D)** Impedir novos commits na branch main

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/disable-and-enable-workflows) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-023.md)

</details>

### 24. Para que são utilizados os `activity types` de um evento?



**A)** Limitar a execução de workflows a tipos específicos de atividades usando o filtro `types`

**B)** Verificar se a atividade vem de um usuário ou de um bot

**C)** Reagir a nova atividade em um repositório (por exemplo, novo contribuinte)

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/actions/using-workflows/events-that-trigger-workflows#about-events-that-trigger-workflows) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-024.md)

</details>

### 25. Você deseja criar um workflow reutilizável `CI` que execute algumas verificações de qualidade, linting e testes em alterações de código. Qual evento disparador o workflow `CI` deve definir para permitir seu reuso em outros workflows?



**A)** workflow_call

**B)** workflow_trigger



**C)** workflow_dispatch



**D)** workflow_run



<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**

- **B** · Não existe tal evento disparador
- **C** · Este é usado para disparos manuais
- **D** · https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#workflow_run

[Documentação oficial](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-025.md)

</details>

### 26. Um workflow reutilizável chamado `build` cria artefatos de arquivo zip. Como você passa a localização do arquivo zip para o workflow chamador que está chamando o workflow `build`?

Selecione **3** alternativas.



**A)** Você define uma saída no nível do workflow no workflow `build`

**B)** Você define uma saída no nível do job no workflow `build`

**C)** No workflow `build` você escreve a saída em `$GITHUB_OUTPUT` em um dos passos

**D)** Todas as saídas são automaticamente passadas para os workflows chamadores

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativas corretas · A, B, C**



[Documentação oficial](https://docs.github.com/en/actions/using-workflows/reusing-workflows#using-outputs-from-a-reusable-workflow) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-026.md)

</details>

### 27. Quais são os casos de uso válidos para utilizar **defaults**?

Selecione **2** alternativas.



**A)** Usar defaults.run no nível do workflow para definir o shell padrão (ex. bash) para todo o workflow

**B)** Usar defaults.run no nível do job para definir o diretório de trabalho padrão para todos os steps em um único job

**C)** Usar defaults.run no nível do step para definir o shell padrão (ex. bash) para aquele único step  



**D)** Usar defaults.env no nível do workflow para definir variáveis de ambiente padrão para todo o workflow  



**E)** Usar defaults.env no nível do job para definir variáveis de ambiente padrão para todos os steps em um único job  



<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativas corretas · A, B**

- **C** · defaults.run só pode ser definido no nível do workflow ou job
- **D** · Não existe defaults.env
- **E** · Não existe defaults.env

[Documentação oficial](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions#defaults) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-027.md)

</details>

### 28. Como você pode garantir que um fluxo de trabalho chamado `Deploy Prod` esteja sempre sendo executado no máximo uma vez por vez?



**A)** Use `concurrency` no nível do fluxo de trabalho

```yaml
concurrency: ${{ github.workflow }}
```

**B)** Use `queue` no nível do fluxo de trabalho

```yaml
queue: ${{ github.workflow }}
```

**C)** Use `order` no nível do fluxo de trabalho

```yaml
order: ${{ github.workflow }}
```

**D)** Use `parallel` no nível do fluxo de trabalho

```yaml
parallel: ${{ github.workflow }}
```

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions#concurrency) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-028.md)

</details>

### 29. Seu fluxo de trabalho de análise de Pull Request utiliza várias ferramentas de análise de código e leva cerca de 20 minutos para ser concluído completamente. Ele é acionado no evento `pull_request` com o filtro `branches` configurado para `master`. Portanto, se um desenvolvedor fizer vários commits em poucos minutos, vários fluxos de trabalho serão executados em paralelo. Como você pode interromper todas as execuções anteriores do fluxo de trabalho e executar apenas aquela com as alterações mais recentes?



**A)** Use concurrency com cancel-in-progress

```yaml
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true
```

**B)** Use concurrency

```yaml
concurrency:
  group: ${{ github.ref }}
```

**C)** Use activity types filter

```yaml
on:
  pull_request:
    branches:
      - master
    types: [latest]
```

**D)** Use cancel-in-progress flag para o evento `pull_request`

```yaml
on:
  pull_request:
    branches:
      - master
    cancel-in-progress: true
```

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**

- **B** · Isso colocaria as execuções na fila para aquele github ref. Não interromperia as execuções anteriores.
- **C** · Não existe tal tipo de atividade como `latest` para o evento pull_request.
- **D** · `cancel-in-progress` só pode ser usado dentro de um bloco `concurrency`. Não é uma chave válida para `pull_request`.

[Documentação oficial](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions#example-using-concurrency-to-cancel-any-in-progress-job-or-run) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-029.md)

</details>

### 30. Quando o job3 será executado?

```yaml
jobs:
  job1:
  job2:
    needs: job1
  job3:
    if: ${{ always() }}
    needs: [job1, job2]
```

**A)** job3 será executado após job1 e job2 terem sido concluídos, independentemente de terem sido bem-sucedidos

**B)** Você não pode usar `if: ${{ always() }}` e `needs` juntos. O workflow falhará na inicialização.

**C)** job3 será executado após job1 e job2 terem sido concluídos com sucesso

**D)** job3 será executado após job1 e job2 terem falhado

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions#example-not-requiring-successful-dependent-jobs) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-030.md)

</details>

### 31. Qual condicional `jobs.job_id.if` garantirá que o job `production-deploy` seja acionado apenas no repositório `my-org/my-repo`?

Selecione **2** alternativas.

```yaml
jobs:
  production-deploy:  
    if: <CONDITION>
    runs-on: ubuntu-latest
    steps:
      ...
```

**A)** `if: github.repository == 'my-org/my-repo'`

**B)** `if: ${{ github.repository == 'my-org/my-repo' }}`

**C)** `if: ${{ github.organization == 'my-org' && github.repository == 'my-repo' }}`



**D)** `if: ${{ github.org == 'my-org' && github.repository == 'my-repo' }}`



<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativas corretas · A, B**

- **C** · https://docs.github.com/en/actions/learn-github-actions/contexts#github-context
- **D** · https://docs.github.com/en/actions/learn-github-actions/contexts#github-context

[Documentação oficial](https://docs.github.com/en/actions/learn-github-actions/contexts#github-context) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-031.md)

</details>

### 32. Quais tipos de runners hospedados pelo GitHub estão disponíveis para uso?

Selecione **3** alternativas.



**A)** Windows

**B)** Ubuntu Linux

**C)** macOS

**D)** Android

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativas corretas · A, B, C**



[Documentação oficial](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions#choosing-github-hosted-runners) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-032.md)

</details>

### 33. Esta afirmação é verdadeira? `Not all steps run actions, but all actions run as a step`



**A)** Verdadeiro

**B)** Falso



<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**

- **B** · Etapas podem, mas não precisam executar ações (por exemplo, executar um comando run)

[Documentação oficial](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions#jobsjob_idsteps) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-033.md)

</details>

### 34. Para qualquer ação publicada no GitHub Marketplace, você pode frequentemente usá-la em várias versões. Qual abordagem é a mais estável e segura?



**A)** Referenciar o commit SHA

**B)** Referenciar uma tag de versão

**C)** Referenciar a branch main

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions#example-using-versioned-actions) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-034.md)

</details>

### 35. Para evitar que um job falhe quando um dos steps falhar, você pode incluir:



**A)** Flag `continue-on-error` no step que falhou

```yaml
steps:
    - uses: my-org/failing-action@v1
      continue-on-error: true
```

**B)** Flag `ignore-error` no step que falhou

```yaml
steps:
    - uses: my-org/failing-action@v1
      ignore-error: true
```

**C)** Condicional `failure()` no step que falhou

```yaml
steps:
    - uses: my-org/failing-action@v1
      if: failure()
```

**D)** Condicional `always()` no step que falhou

```yaml
steps:
    - uses: my-org/failing-action@v1
      if: always()
```

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions#jobsjob_idstepscontinue-on-error) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-035.md)

</details>

### 36. Você definiu um job de matriz `example_matrix`. Como limitar a matriz para executar no máximo 2 jobs ao mesmo tempo?

```yaml
jobs:
  example_matrix:
    strategy:
      matrix:
        version: [10, 12, 14]
        os: [ubuntu-latest, windows-latest]
```

**A)** Defina `jobs.example_matrix.strategy.max-parallel` como 2

**B)** Defina `jobs.example_matrix.strategy.concurrency` como 2

**C)** Use a REST API do GitHub para verificar se a contagem de jobs é menor que 2

**D)** Não é possível, uma matriz sempre executará todos os jobs em paralelo, se houver runners disponíveis

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions#jobsjob_idstrategymax-parallel) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-036.md)

</details>

### 37. Qual dessas é uma forma correta de definir um parâmetro de saída `PET` com o valor `DOG` em um `step`.



**A)** `echo "PET=DOG" >> "$GITHUB_OUTPUT"`

**B)** `echo "DOG=PET" >> "$GITHUB_OUTPUT"`

**C)** `gh set-output "DOG=PET"`

**D)** `gh set-output "PET=DOG"`

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/actions/using-workflows/workflow-commands-for-github-actions#setting-an-output-parameter) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-037.md)

</details>

### 38. Qual dessas é uma forma de usar `action_state` em `step_two`?

```yaml
steps:
  - name: Set the value
    id: step_one
    run: |
      echo "action_state=yellow" >> "$GITHUB_ENV"
  - name: Use the value
    id: step_two
    run: ?
```

**A)** `run: echo "$action_state"`

**B)** `run: echo "${{ steps.step_one.outputs.action_state }}"`



**C)** `run: echo "$steps.step_one.outputs.action_state"`

**D)** `run: echo "${{ action_state }}"`

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**

- **B** · Isso seria o caso se `action_state` fosse escrito em `$GITHUB_OUTPUT`

[Documentação oficial](https://docs.github.com/en/actions/using-workflows/workflow-commands-for-github-actions#example-of-writing-an-environment-variable-to-github_env) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-038.md)

</details>

### 39. Esta afirmação é verdadeira? `Workflows can be reused, but a reusable workflow cannot call another reusable workflow.`



**A)** Falso  

**B)** Verdadeiro  



<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**

- **B** · Reusable workflows podem ser aninhados, mas há limitações https://docs.github.com/en/actions/using-workflows/reusing-workflows#limitations

[Documentação oficial](https://docs.github.com/en/actions/using-workflows/reusing-workflows#nesting-reusable-workflows) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-039.md)

</details>

### 40. No exemplo a seguir, o `workflow A` passa todos os seus secrets para o `workflow B`, utilizando a palavra-chave inherit. Em seguida, o `workflow B` chama o `workflow C`. Qual afirmação sobre os `secrets` é verdadeira para esse exemplo?

```yaml
jobs:
  workflowA-calls-workflowB:
    uses: octo-org/example-repo/.github/workflows/B.yml@main
    secrets: inherit
```

```yaml
jobs:
  workflowB-calls-workflowC:
    uses: different-org/example-repo/.github/workflows/C.yml@main
```

**A)** Todos os secrets disponíveis para o `workflow A` também estarão disponíveis para o `workflow B`, mas não para o `workflow C`

**B)** Todos os secrets da organização `octo-org` e do repositório `octo-org/example-repo` estarão disponíveis para o `workflow B`, mas não para o `workflow C`



**C)** Todos os secrets disponíveis para o `workflow A` também estarão disponíveis para o `workflow B` e o `workflow C`



**D)** Somente os repository e environment secrets disponíveis para o `workflow A` estarão disponíveis para o `workflow B`, mas não para o `workflow C`. Secrets no escopo da organização não podem ser herdados

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**

- **B** · Nem todos os secrets da organização `octo-org` precisam ser disponibilizados para `octo-org/example-repo`.
- **C** · O `workflow B` precisaria adicionar `secrets: inherit` ao chamar o `workflow C`

[Documentação oficial](https://docs.github.com/en/actions/using-workflows/reusing-workflows#passing-secrets-to-nested-workflows) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-040.md)

</details>

### 41. Quando você deve usar `caching`?



**A)** Quando você deseja reutilizar arquivos que não mudam com frequência entre jobs ou execuções de workflows, como dependências de compilação de um sistema de gerenciamento de pacotes.

**B)** Quando você deseja reutilizar arquivos que mudam com frequência entre jobs ou execuções de workflows, como dependências de compilação de um sistema de gerenciamento de pacotes.

**C)** Quando você deseja salvar arquivos produzidos por um job para visualizar depois que uma execução de workflow tiver terminado, como binários compilados ou logs de compilação.



**D)** Quando você deseja salvar binários produzidos por um job de compilação para usar em um job de implantação subsequente para implantar uma nova versão de um aplicativo.



<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**

- **C** · Para isso, você deve usar artifacts https://docs.github.com/en/actions/tutorials/store-and-share-data
- **D** · Para isso, você deve usar artifacts https://docs.github.com/en/actions/tutorials/store-and-share-data

[Documentação oficial](https://docs.github.com/en/actions/using-workflows/caching-dependencies-to-speed-up-workflows#comparing-artifacts-and-dependency-caching) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-041.md)

</details>

### 42. Quando você deve usar `artifacts`?

Selecione **2** alternativas.



**A)** Use artifacts para salvar arquivos produzidos por um job para visualização após a execução de um workflow ter terminado, como resultados de testes ou logs de build.

**B)** Use artifacts para salvar binários produzidos por um job de build para usar em um job de deploy subsequente para implantar uma nova versão de uma aplicação.

**C)** Use artifacts para reutilizar arquivos que não mudam frequentemente entre jobs ou execuções de workflow, como dependências de build de um sistema de gerenciamento de pacotes.



**D)** Use artifacts para criar novas versões do seu aplicativo junto com notas de release, menções e/ou contribuidores.



<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativas corretas · A, B**

- **C** · O caching deve ser usado para isso https://docs.github.com/en/actions/using-workflows/caching-dependencies-to-speed-up-workflows#comparing-artifacts-and-dependency-caching
- **D** · Esse é um caso de uso para releases, não artifacts.

[Documentação oficial](https://docs.github.com/en/actions/using-workflows/storing-workflow-data-as-artifacts#about-workflow-artifacts) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-042.md)

</details>

### 43. Se um workflow for executado em um branch `feature-a`, ele pode restaurar `caches` criados no branch padrão `main`?



**A)** Sim, todos os branches podem restaurar caches criados no branch padrão

**B)** Sim, todos os caches podem ser acessados por workflows em qualquer branch dentro do mesmo repositório

**C)** Não, os caches só podem ser restaurados do mesmo branch

**D)** Sim, mas somente se nenhum arquivo foi alterado no branch `feature-a`

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/actions/using-workflows/caching-dependencies-to-speed-up-workflows#restrictions-for-accessing-a-cache) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-043.md)

</details>

### 44. Para acessar um `artifact` que foi criado em outra execução de workflow previamente acionada, você pode:



**A)** Você não pode acessar `artifacts` que foram criados em uma execução de workflow diferente

**B)** Usar a ação `actions/download-artifact` com permissões elevadas.

**C)** Usar a ação `actions/upload-artifact`.

**D)** Usar a ação `actions/download-artifact` e garantir que o artifact não esteja expirado

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · B**



[Documentação oficial](https://github.com/actions/download-artifact?tab=readme-ov-file#download-artifacts-from-other-workflow-runs-or-repositories) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-044.md)

</details>

### 45. O que você deve usar para armazenar relatórios de cobertura ou capturas de tela geradas durante um workflow que executa testes automatizados para um repositório?



**A)** Artifacts

**B)** Caches

**C)** Packages



**D)** Releases



<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**

- **C** · https://docs.github.com/en/packages/learn-github-packages/introduction-to-github-packages
- **D** · https://docs.github.com/en/repositories/releasing-projects-on-github/about-releases

[Documentação oficial](https://docs.github.com/en/actions/using-workflows/storing-workflow-data-as-artifacts#comparing-artifacts-and-dependency-caching) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-045.md)

</details>

