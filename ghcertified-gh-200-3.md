# GH-200 · GitHub Actions · Questões 91 a 135

[Voltar ao índice](README.md)

Questões e gabaritos do [GHCertified e seus colaboradores](https://github.com/v-fidelusaleksander/ghcertified), disponibilizados sob a [GPL-3.0](LICENSE-GHCERTIFIED.txt). Adaptado em 2 de dezembro de 2026 para exibir o gabarito ao clicar. O gabarito segue a fonte comunitária.

### 91. Como você pode especificar o sistema operacional para um trabalho no GitHub Actions?



**A)** Usando a palavra-chave os

**B)** Usando a palavra-chave runs-on

**C)** Usando a palavra-chave platform

**D)** Usando a palavra-chave env

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · B**



[Documentação oficial](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions#jobsjob_idruns-on) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-091.md)

</details>

### 92. Em um workflow do GitHub Actions, como você especifica uma versão específica do Node.js para usar em um job?



**A)** ```yaml

uses: actions/setup-node@v4
with:
  node-version: 20
```

**B)** ```yaml

uses: actions/node-setup@v4
with:
  node-version: 20
```

**C)** ```yaml

uses: setup-node@v4
with:
  version: 20
```

**D)** ```yaml

uses: setup-node@v4
with:
  node: 20
```

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/actions/automating-builds-and-tests/building-and-testing-nodejs#specifying-the-nodejs-version) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-092.md)

</details>

### 93. Como você referencia um segredo armazenado em GitHub Secrets em um workflow?



**A)** ${{ secrets.SECRET_NAME }}

**B)** ${{ secret.SECRET_NAME }}

**C)** ${{ env.SECRET_NAME }}

**D)** ${{ config.SECRET_NAME }}

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/actions/security-guides/using-secrets-in-github-actions#using-secrets-in-a-workflow) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-093.md)

</details>

### 94. Qual é o shell padrão usado pelo GitHub Actions em runners do Windows?



**A)** bash

**B)** sh

**C)** powershell

**D)** cmd

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · C**



[Documentação oficial](https://github.blog/changelog/2019-10-17-github-actions-default-shell-on-windows-runners-is-changing-to-powershell/) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-094.md)

</details>

### 95. Quais das seguintes afirmações são verdadeiras sobre adicionar um runner auto-hospedado no GitHub Actions?

Selecione **3** alternativas.



**A)** Você pode adicionar um runner auto-hospedado a um repositório

**B)** Você pode adicionar um runner auto-hospedado a uma organização

**C)** Você pode adicionar um runner auto-hospedado a uma enterprise

**D)** Você pode adicionar um runner auto-hospedado a um workflow



**E)** Você pode adicionar um runner auto-hospedado a um step



<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativas corretas · A, B, C**

- **D** · Não é possível adicionar no nível de workflow
- **E** · Não é possível adicionar no nível de step

[Documentação oficial](https://docs.github.com/en/actions/hosting-your-own-runners/managing-self-hosted-runners/adding-self-hosted-runners#adding-a-self-hosted-runner-to-a-repository) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-095.md)

</details>

### 96. Selecione a variável de ambiente padrão que contém o sistema operacional do runner que está executando o trabalho



**A)** `RUNNER_OS`

**B)** `GITHUB_RUNNER_OS`

**C)** `RUNNER_ARCH`

**D)** `RUNNER_NAME`

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/actions/learn-github-actions/variables#default-environment-variables) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-096.md)

</details>

### 97. Como a ação `actions/cache` no GitHub Actions lida com um cache miss?



**A)** exigindo intervenção manual para criar um novo cache

**B)** buscando por um cache em outros repositórios

**C)** criando automaticamente um novo cache se o trabalho for concluído com sucesso

**D)** encerrando o workflow se ocorrer um cache miss

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · C**



[Documentação oficial](https://docs.github.com/en/actions/using-workflows/caching-dependencies-to-speed-up-workflows#managing-caches) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-097.md)

</details>

### 98. Como você pode especificar o agendamento de um workflow do GitHub Actions para ser executado apenas em dias úteis?



**A)** adicionar uma condição no arquivo YAML do workflow para dias úteis

**B)** não é possível no GitHub Actions

**C)** usar o gatilho de evento on: schedule: weekdays

**D)** usar o gatilho de evento on: schedule: cron

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · D**



[Documentação oficial](https://docs.github.com/en/actions/using-workflows/events-that-trigger-workflows#schedule) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-098.md)

</details>

### 99. Qual é a abordagem recomendada para armazenar segredos maiores que 48 KB?



**A)** evitar armazenar segredos grandes completamente para garantir a segurança

**B)** segredos maiores que 48 KB não podem ser armazenados

**C)** criptografar e armazenar segredos no repositório, mas manter a frase de descriptografia como um segredo

**D)** armazenar segredos grandes diretamente como segredos do repositório para evitar limitações

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · C**



[Documentação oficial](https://docs.github.com/en/actions/security-guides/using-secrets-in-github-actions#limits-for-secrets) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-099.md)

</details>

### 100. Selecione as funções de verificação de status no GitHub Actions



**A)** `success()`, `always()`, `cancelled()` e `failure()`

**B)** `completed()`, `always()`, `cancelled()` e `failure()`

**C)** `status()`, `always()`, `cancelled()` e `failure()`

**D)** `state()`, `always()`, `cancelled()` e `failure()`

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/actions/learn-github-actions/expressions#status-check-functions) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-100.md)

</details>

### 101. Como você garante que a etapa `Upload Failure test report` seja executada apenas se a etapa `Run Tests` falhar?



**A)** ```yaml

- name: Run Tests
  id: run-tests
  run: npm run test

- name: Upload Failure test report
  if: failure() && steps.run-tests.outcome == 'failure'
  uses: actions/upload-artifact@v3
  with:
    name: test-report
    path: test-reports.html
```

**B)** ```yaml

- name: Run Tests
  id: run-tests
  run: npm run test

- name: Upload Failure test report
  if: always()
  uses: actions/upload-artifact@v3
  with:
    name: test-report
    path: test-reports.html
```

**C)** ```yaml

- name: Run Tests
  id: run-tests
  run: npm run test

- name: Upload Failure test report
  if: steps.run-tests.outcome == 'failure'
  uses: actions/upload-artifact@v3
  with:
    name: test-report
    path: test-reports.html
```

**D)** ```yaml

- name: Run Tests
  id: run-tests
  run: npm run test

- name: Upload Failure test report
  uses: actions/upload-artifact@v3
  with:
    name: test-report
    path: test-reports.html
```

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**

- **A** · `failure()` substitui a verificação de status padrão `success()`, permitindo que a etapa seja executada após uma falha, e a verificação de resultado tem como alvo a etapa específica.
- **B** · `always()` funciona, mas executa a etapa mesmo em caso de cancelamento, o que é mais amplo do que o necessário.
- **C** · Sem uma função de verificação de status como `failure()`, a função implícita `success()` é aplicada, então esta etapa é ignorada após uma falha, mesmo que a verificação de resultado esteja correta.
- **D** · Nenhuma condição `if` — esta etapa só é executada quando todas as etapas anteriores têm sucesso (comportamento padrão).

[Documentação oficial](https://docs.github.com/en/actions/learn-github-actions/expressions#status-check-functions) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-101.md)

</details>

### 102. Qual contexto contém informações sobre o evento que acionou a execução de um workflow?



**A)** `github.event`

**B)** `github.repository`

**C)** `github.job`

**D)** `jobs.<job_id>.result`

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/actions/using-workflows/triggering-a-workflow#using-event-information) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-102.md)

</details>

### 103. No GitHub Actions, se você definir filtros de `branches` e `paths`, qual será o efeito na execução do workflow?



**A)** o workflow será executado apenas quando ambos os filtros `branches` e `paths` forem satisfeitos

**B)** o workflow será executado quando qualquer um dos filtros `branches` ou `paths` forem satisfeitos, mas só aplicará o filtro correspondente

**C)** o workflow será executado quando qualquer um dos filtros `branches` ou `paths` forem satisfeitos

**D)** o workflow não será executado quando ambos os filtros `branches` e `paths` forem satisfeitos

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions#onpull_requestpull_request_targetbranchesbranches-ignore) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-103.md)

</details>

### 104. Qual é a prática recomendada para tratar variáveis de ambiente no GitHub Actions, independentemente do sistema operacional e shell utilizado?



**A)** tratar variáveis de ambiente como sensíveis a maiúsculas e minúsculas

**B)** usar apenas letras maiúsculas para nomes de variáveis de ambiente

**C)** ignorar a sensibilidade a maiúsculas e minúsculas, já que o GitHub Actions lida com isso automaticamente

**D)** depender do comportamento do sistema operacional em uso

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/actions/writing-workflows/choosing-what-your-workflow-does/workflow-commands-for-github-actions#setting-an-environment-variable) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-104.md)

</details>

### 105. Qual das seguintes afirmações descreve com precisão o comportamento dos jobs de workflow que referenciam as regras de proteção de um ambiente?



**A)** os jobs de workflow não começarão até que todas as regras de proteção do ambiente sejam aprovadas

**B)** os jobs de workflow começarão imediatamente e as regras de proteção serão avaliadas durante a execução

**C)** os jobs de workflow começarão se pelo menos uma regra de proteção for aprovada

**D)** os jobs de workflow falharão se as regras de proteção forem configuradas

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-105.md)

</details>

### 106. Qual é o propósito do parâmetro `restore-keys` em `actions/cache` no GitHub Actions?



**A)** fornecer chaves alternativas para usar em caso de falta de cache

**B)** indicar se ocorreu um cache hit

**C)** especificar a localização dos arquivos em cache

**D)** ativar a funcionalidade de cache entre sistemas operacionais diferentes

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/actions/using-workflows/caching-dependencies-to-speed-up-workflows#managing-caches) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-106.md)

</details>

### 107. Qual variável você configuraria como `true` para habilitar o registro detalhado de passo?



**A)** `ACTIONS_STEP_DEBUG`

**B)** `ACTIONS_JOB_DEBUG`

**C)** `ACTIONS_RUNNER_DEBUG`

**D)** `ACTIONS_WORKFLOW_DEBUG`

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/actions/how-tos/monitor-workflows/enable-debug-logging) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-107.md)

</details>

### 108. Qual configuração é apropriada para acionar um workflow em eventos de webhook relacionados a ações check_run?



**A)** ```yaml

on:
    check_run:
        types: [rerequested, completed]
```

**B)** ```yaml

on:
    check_run:
        types: [started]
```

**C)** ```yaml

on:
    check_run:
        type: [closed]
```

**D)** ```yaml

on:
    check_run:
        filter: [requested]
```

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/actions/using-workflows/events-that-trigger-workflows#check_run) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-108.md)

</details>

### 109. Qual é o propósito da palavra-chave `timeout-minutes` em um step?



**A)** limita o tempo de execução de um step individual

**B)** define o intervalo de tempo para comandos individuais dentro de um step

**C)** define o tempo limite para aguardar eventos externos antes de prosseguir para o próximo step

**D)** especifica a duração máxima que um job pode ser executado

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions#jobsjob_idstepstimeout-minutes) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-109.md)

</details>

### 110. Dave está criando um fluxo de trabalho modelado para sua organização. Onde Dave deve armazenar os arquivos de fluxo de trabalho e os arquivos de metadados associados ao fluxo de trabalho modelado?



**A)** dentro de um diretório chamado `workflow-templates` dentro de um repositório chamado `.github`

**B)** dentro de um diretório chamado `workflow-templates` dentro do repositório atual

**C)** dentro de um diretório chamado `.github/org-templates`

**D)** dentro de um diretório chamado `.github/workflow-templates`

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/actions/how-tos/reuse-automations/create-workflow-templates) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-110.md)

</details>

### 111. Dave quer ser notificado quando um comentário for criado em uma issue dentro de um repositório do GitHub. Qual gatilho de evento deve ser usado na configuração do workflow?



**A)** `issue_comment`

**B)** `issues.comment`

**C)** `issues`

**D)** `comment`

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/actions/using-workflows/events-that-trigger-workflows#issue_comment) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-111.md)

</details>

### 112. Qual nível de acesso é necessário em um repositório GitHub para excluir arquivos de log de execuções de workflow?



**A)** write 

**B)** read

**C)** admin

**D)** owner

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/actions/how-tos/monitor-workflows/use-workflow-run-logs) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-112.md)

</details>

### 113. O que é verdadeiro sobre a seguinte configuração de workflow se acionada contra o repositório `octo/my-dev-repo`?

```yaml
name: deploy-workflow
on: [push]
jobs:
    production-deploy:
        if: github.repository == 'octo/my-prod-repo'
        runs-on: ubuntu-latest
        steps:
            - uses: actions/checkout@v4
            - uses: actions/setup-node@v4
              with:
                  node-version: '14'
            - run: npm install -g bats
```

**A)** o job `production-deploy` será marcado como ignorado

**B)** o job `production-deploy` apresentará erro

**C)** o job `production-deploy` executará três etapas

**D)** o job `production-deploy` será executado se o `node-version` for `14`

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/control-jobs-with-conditions) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-113.md)

</details>

### 114. Como você pode acessar os valores atuais das variáveis em uma matriz dentro de um trabalho no exemplo abaixo:

```yaml
jobs:
    example_matrix:
        strategy:
            matrix:
                version: [10, 12, 14]
                os: [ubuntu-latest, windows-latest]
```

**A)** referencie as variáveis através do contexto `matrix` com a sintaxe como `matrix.version` e `matrix.os`

**B)** usando a sintaxe `matrix.property`

**C)** usando a palavra-chave `context` na configuração do trabalho

**D)** acessando as variáveis diretamente com a sintaxe `version` e `os`

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/actions/using-jobs/using-a-matrix-for-your-jobs#using-a-matrix-strategy) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-114.md)

</details>

### 115. Qual nível de permissão é necessário para reexecutar os workflows



**A)** write 

**B)** read

**C)** admin

**D)** owner

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/re-run-workflows-and-jobs) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-115.md)

</details>

### 116. Quando você pode excluir execuções de workflows?



**A)** Após a execução do workflow ser concluída, independentemente de sua idade.



**B)** Após a execução do workflow ser concluída e pelo menos 30 dias terem se passado.

**C)** Execuções de workflows podem ser excluídas a qualquer momento, independentemente de seu status ou idade.

**D)** Execuções de workflows não podem ser excluídas, mas podem ser arquivadas.

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**

- **A** · No momento da redação, a documentação afirma que o workflow precisa ter pelo menos 14 dias antes de poder ser excluído.  
- **A** · No entanto, isso não é verdade, e as execuções de workflows podem ser excluídas imediatamente após a conclusão, independentemente de sua idade.

[Documentação oficial](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/delete-a-workflow-run) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-116.md)

</details>

### 117. Quem pode ignorar as regras de proteção de implantação configuradas para forçar a implantação (por padrão)



**A)** Administradores do repositório

**B)** Qualquer pessoa com permissão de escrita no repositório

**C)** Qualquer pessoa com permissão de leitura no repositório

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/actions/deployment/targeting-different-environments/using-environments-for-deployment#allow-administrators-to-bypass-configured-protection-rules) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-117.md)

</details>

### 118. Como você pode ignorar a execução do workflow ao realizar um commit ou criar um Pull Request?

```yaml
name: Build
on: [push, pull_request]

jobs:
  build:
    runs-on: ubuntu-latest
    name: Extract artifact version
...
```

**A)** Incluindo qualquer uma das palavras-chave a seguir na mensagem do commit ou no título do Pull Request

```yaml
[skip ci]
[ci skip]
[no ci]
[skip actions]
[actions skip]
```

**B)** Utilizar `SKIP_WORKFLOW` na mensagem do commit

**C)** O workflow acima será executado em todos os eventos de push ou pull request em todos os casos

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/skip-workflow-runs) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-118.md)

</details>

### 119. Como você pode determinar se uma ação é uma container action ao olhar para seu arquivo action.yml?



**A)** `runs.using` tem `docker` como valor

**B)** `runs.using` tem `container` como valor

**C)** `runs.using` tem `Dockerfile` como valor

**D)** `runs.main` tem `container` como valor

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/actions/creating-actions/metadata-syntax-for-github-actions#runs-for-docker-container-actions) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-119.md)

</details>

### 120. Qual é a sintaxe correta para especificar um script de limpeza em uma ação de container?



**A)** ```yaml

runs:
  using: 'docker'
  image: 'Dockerfile'
  entrypoint: 'entrypoint.sh'
  post-entrypoint: 'cleanup.sh'
```

**B)** ```yaml

runs:
  using: 'docker'
  image: 'Dockerfile'
  entrypoint: 'entrypoint.sh'
  post: 'cleanup.sh'
```

**C)** ```yaml

runs:
  using: 'docker'
  image: 'Dockerfile'
  entrypoint: 'entrypoint.sh'
  after: 'cleanup.sh'
```

**D)** ```yaml

runs:
  using: 'docker'
  image: 'Dockerfile'
  entrypoint: 'entrypoint.sh'
  after-entrypoint: 'cleanup.sh'
```

**E)** ```yaml

runs:
  using: 'docker'
  image: 'Dockerfile'
  entrypoint: 'entrypoint.sh'
  cleanup: 'cleanup.sh'
```

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/actions/creating-actions/metadata-syntax-for-github-actions#runspost-entrypoint) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-120.md)

</details>

### 121. O que é verdade sobre variáveis padrão?

Selecione **3** alternativas.



**A)** As variáveis de ambiente padrão são definidas pelo GitHub e não no workflow

**B)** A maioria das variáveis de ambiente padrão tem uma propriedade de contexto correspondente

**C)** Atualmente, o valor da variável de ambiente padrão CI pode ser sobrescrito, mas não é garantido que isso seja sempre possível

**D)** Você pode adicionar uma nova variável de ambiente padrão adicionando o prefixo “GITHUB_” a ela

**E)** Variáveis de ambiente padrão sempre têm o prefixo “GITHUB_”

**F)** Variáveis de ambiente padrão podem ser acessadas usando o contexto env

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativas corretas · A, B, C**



[Documentação oficial](https://docs.github.com/en/actions/reference/workflows-and-actions/variables) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-121.md)

</details>

### 122. Quais são os escopos definidos para variáveis personalizadas em um workflow?

Selecione **3** alternativas.



**A)** Todo o workflow, usando `env` no nível superior do arquivo de workflow

**B)** O conteúdo de um job dentro de um workflow, usando `jobs.<job_id>.env`

**C)** Uma etapa específica dentro de um job, usando `jobs.<job_id>.steps[*].env`

**D)** Todos os jobs dentro de um workflow, usando `jobs.env`

**E)** Todo o workflow, usando `custom.env` no nível superior do arquivo de workflow

**F)** Um ambiente específico no repositório, usando `environment.<environment_id>.env` no nível superior do arquivo de workflow

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativas corretas · A, B, C**



[Documentação oficial](https://docs.github.com/en/actions/learn-github-actions/variables#defining-environment-variables-for-a-single-workflow) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-122.md)

</details>

### 123. O que deve ser adicionado ao `actions/checkout` se `my-org/my-private-repo` for um repositório privado diferente do que contém o workflow atual?

```yaml
name: deploy-workflow
on: [push]
jobs:
    my-job:
        runs-on: ubuntu-latest
        steps:
          - name: "Checkout GitHub Action"
            uses: actions/checkout@v4
            with:
               repository: my-org/my-private-repo
               path: ./.github/actions/my-org/my-private-repo
```

**A)** Criar um segredo do GitHub `MY_ACCESS_TOKEN`

```yaml
with:
    repository: my-org/my-private-repo
    path: ./.github/actions/my-org/my-private-repo
    token: ${{ secrets.MY_ACCESS_TOKEN }}
```

**B)** Criar uma entrada `MY_ACCESS_TOKEN`

```yaml
with:
    repository: my-org/my-private-repo
    path: ./.github/actions/my-org/my-private-repo
    token: ${{ MY_ACCESS_TOKEN }}
```

**C)** A variável de ambiente `GITHUB_TOKEN`

```yaml
with:
    repository: my-org/my-private-repo
    path: ./.github/actions/my-org/my-private-repo
    token: $GITHUB_TOKEN
```

**D)** Deixar como está, pois os tokens de acesso serão passados automaticamente

```yaml
with:
    repository: my-org/my-private-repo
    path: ./.github/actions/my-org/my-private-repo
```

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions#example-using-an-action-inside-a-different-private-repository-than-the-workflow) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-123.md)

</details>

### 124. Dada a seguinte configuração, quantos jobs o GitHub Actions executará quando essa matriz for avaliada?

```yaml
strategy:
  matrix:
    os: [ubuntu-latest, windows-latest]
    node: [14, 16]
    include:
      - os: macos-latest
        node: 18
      - os: ubuntu-latest
        node: 14
```

**A)** 4 jobs

**B)** 5 jobs

**C)** 6 jobs

**D)** 7 jobs

**E)** Nenhum job será executado porque a sintaxe é inválida.

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · B**



[Documentação oficial](https://docs.github.com/en/actions/writing-workflows/choosing-what-your-workflow-does/running-variations-of-jobs-in-a-workflow#expanding-or-adding-matrix-configurations) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-124.md)

</details>

### 125. Em quais níveis as variáveis de ambiente podem ser definidas?

Selecione **3** alternativas.



**A)** Nível de workflow

**B)** Nível de job

**C)** Nível de etapa

**D)** Nível de ação

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativas corretas · A, B, C**



[Documentação oficial](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-variables) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-125.md)

</details>

### 126. Como um trabalho dependente deve referenciar o valor `output1` produzido por um trabalho chamado `job1` anteriormente no mesmo workflow?



**A)** `${{needs.job1.outputs.output1}}`

**B)** `${{job1.outputs.output1}}`

**C)** `${{needs.job1.output1}}`

**D)** `${{depends.job1.output1}}`

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/pass-job-outputs) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-126.md)

</details>

### 127. Qual sintaxe de comando de fluxo de trabalho define corretamente uma variável de ambiente chamada 'API_VERSION' com o valor '2.1' para etapas subsequentes em um trabalho do GitHub Actions?



**A)** `echo "API_VERSION=2.1" >> "$GITHUB_ENV"`

**B)** `echo "API_VERSION=2.1" >> "$GITHUB_OUTPUT"`

**C)** `export API_VERSION=2.1 >> "$GITHUB_ENV"`

**D)** `set-env name=API_VERSION value=2.1`

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/actions/using-workflows/workflow-commands-for-github-actions#setting-an-environment-variable) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-127.md)

</details>

### 128. Um workflow é acionado quando pull requests são reabertos. Por que isso pode ser a causa?

Selecione **2** alternativas.



**A)** `types: [reopened]` está definido no evento `pull_request`. 

**B)** Regras de proteção de branch foram configuradas incorretamente.



**C)** Nenhum tipo de atividade está definido no evento `pull_request`.



**D)** `on: schedule` foi configurado com `pull_requests: [reopened]`



<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativas corretas · A, C**

- **B** · As regras de proteção de branch não determinam quando um workflow é acionado.
- **C** · Se nenhum tipo de atividade for explicitamente definido, o evento `pull_request` será acionado em PRs abertos (`opened`), PRs cujo branch de origem foi atualizado desde que o PR foi aberto (`synchronize`) ou PRs reabertos (`reopened`).
- **D** · `schedule` é usado para acionar workflows em determinados horários, não em atividades baseadas no repositório.

[Documentação oficial](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#pull_request) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-128.md)

</details>

### 129. `GITHUB_TOKEN` pode ser usado para fazer checkout de qualquer repositório.



**A)** Verdadeiro

**B)** Apenas com permissões elevadas

**C)** Falso



<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · C**

- **C** · As permissões do `GITHUB_TOKEN` são limitadas ao repositório que contém o workflow que foi acionado. 
- **C** · Para fazer checkout de outro repositório, outros métodos de token devem ser usados, como um token de acesso pessoal (PAT) ou um token de acesso de instalação.

[Documentação oficial](https://docs.github.com/en/actions/concepts/security/github_token#about-the-github_token) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-129.md)

</details>

### 130. Quais das opções a seguir são verdadeiras sobre os blocos `outputs` em nível de fluxo de trabalho versus nível de trabalho?

Selecione **3** alternativas.



**A)** Os blocos `outputs` em nível de trabalho devem ser usados apenas em fluxos de trabalho chamadores, não em fluxos de trabalho reutilizáveis.



**B)** Um bloco `outputs` em nível de fluxo de trabalho deve ser usado apenas em fluxos de trabalho reutilizáveis, não em fluxos de trabalho chamadores.



**C)** Um fluxo de trabalho reutilizável pode ter blocos `outputs` em nível de fluxo de trabalho e em nível de trabalho.



**D)** Um bloco `outputs` em nível de trabalho deve ter a seguinte estrutura:

```
outputs:
    <output-name>
        value: ${{ steps.<step-name>.outputs.<output-name> }}
```

**E)** Um bloco `outputs` em nível de fluxo de trabalho deve ter a seguinte estrutura:

```
outputs:
    <output-name>
        value: ${{ jobs.<job-name>.outputs.<output-name> }}
```

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativas corretas · B, C, E**

- **A** · Fluxos de trabalho reutilizáveis podem ter blocos `outputs` tanto em nível de trabalho quanto em nível de fluxo de trabalho.
- **B** · Um bloco `outputs` em nível de "fluxo de trabalho" refere-se a um bloco `outputs` que é um filho direto de `workflow_call` em fluxos de trabalho reutilizáveis. Em fluxos de trabalho não reutilizáveis, os blocos `outputs` devem estar presentes apenas em nível de trabalho.
- **C** · Se for desejado definir uma saída em um fluxo de trabalho reutilizável e passar essa mesma saída para um fluxo de trabalho chamador, devem ser usados tanto um bloco `outputs` em nível de fluxo de trabalho quanto um bloco `outputs` em nível de trabalho.
- **C** · Consulte a documentação para mais detalhes https://docs.github.com/en/actions/how-tos/reuse-automations/reuse-workflows#using-outputs-from-a-reusable-workflow
- **D** · Um bloco `outputs` em nível de trabalho usa uma estrutura não aninhada de pares `key=value`. Consulte a documentação oficial (https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax#example-defining-outputs-for-a-job) para mais detalhes.
- **E** · Um bloco `outputs` em nível de fluxo de trabalho deve seguir a estrutura acima. A chave `value` é sempre obrigatória. Uma chave opcional `description` também pode ser usada (não apresentada no exemplo acima).
- **E** · Consulte a documentação para mais detalhes - https://docs.github.com/en/actions/how-tos/reuse-automations/reuse-workflows#using-outputs-from-a-reusable-workflow

[Documentação oficial](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax#example-defining-outputs-for-a-job) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-130.md)

</details>

### 131. Quais das seguintes opções são verdadeiras sobre chamar workflows reutilizáveis em comparação com chamar ações compostas?

Selecione **4** alternativas.



**A)** Ações compostas são chamadas referenciando a pasta que contém seu arquivo `action.yml`.



**B)** Workflows reutilizáveis são chamados referenciando a pasta que contém seu arquivo `action.yml`.



**C)** Ações compostas devem ser chamadas como um passo dentro de um job.



**D)** Workflows reutilizáveis devem ser chamados no nível de job do workflow (não no nível de passo).



**E)** Secrets podem ser passados tanto para workflows reutilizáveis quanto para chamadas de ações compostas através do bloco `uses.secrets`.



**F)** Apenas workflows reutilizáveis podem aceitar entradas.



**G)** Workflows reutilizáveis podem usar um tipo de runner diferente do workflow de chamada, enquanto ações compostas não podem.



<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativas corretas · A, C, D, G**

- **A** · Como uma ação, as ações compostas devem conter a maior parte de sua lógica dentro de um arquivo `action.yml`. Para chamar a ação composta, aponte para onde seu `action.yml` está localizado (isso inclui a raiz. Ex.: para chamar uma ação composta localizada na raiz do mesmo repositório que o workflow de chamada, a sintaxe `uses: ./` seria usada).
- **B** · Workflows reutilizáveis são arquivos regulares `.yml` ou `.yaml` que são armazenados em `.github/workflows`. Eles não possuem um arquivo `action.yml`.
- **C** · Ações compostas (como qualquer outra ação) são chamadas dentro de um passo de um job de workflow - ou seja, você não precisa de um job de workflow específico apenas para chamar uma ação composta.
- **D** · Passos dentro de um job de workflow não podem chamar um workflow reutilizável. Um workflow reutilizável deve ser chamado por um job individual dentro do workflow de chamada. Isso pode resultar em um ou mais jobs sendo executados no workflow de chamada (esses jobs podem ser vistos nas execuções de workflow na interface do usuário do GitHub Actions).
- **E** · Apenas workflows reutilizáveis podem ser chamados usando o bloco `secrets`. Para passar secrets para uma ação composta, devem ser utilizadas soluções alternativas (como passar o secret como uma entrada).
- **F** · Tanto workflows reutilizáveis quanto ações compostas podem aceitar entradas.
- **G** · Workflows reutilizáveis possuem jobs como qualquer outro workflow, e esses jobs podem especificar diferentes tipos de runner através da chave `jobs.runs-on`. Ações compostas herdam o ambiente do runner do job do workflow de chamada.

[Documentação oficial](https://docs.github.com/en/actions/concepts/workflows-and-actions/reusing-workflow-configurations#key-differences-between-reusable-workflows-and-composite-actions) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-131.md)

</details>

### 132. Quais das afirmações a seguir são verdadeiras sobre o GitHub Enterprise Server (GHES)?

Selecione **3** alternativas.



**A)** Os workflows do GHES não podem acessar ações do GitHub.com nem do GitHub Marketplace por padrão. 

**B)** `actions/actions-sync` é dedicado principalmente à transferência de ações do GitHub.com para uma instância GHES.



**C)** GHES pode usar versões aprimoradas dos runners hospedados pelo GitHub.



**D)** Usando o GitHub Connect, os usuários podem seguir um processo manual para acessar ações do GitHub.com. Esse processo deve ser feito uma vez por ação desejada.



**E)** As instâncias do GitHub Enterprise Server são hospedadas localmente, enquanto o GitHub Enterprise Cloud (GHEC) é hospedado e gerenciado pelo GitHub.



<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativas corretas · A, B, E**

- **B** · Sincronizar ações do GitHub.com é realizado principalmente via GitHub Connect ou `actions-sync`. A ferramenta `actions/actions-sync` é uma [maneira manual](https://docs.github.com/en/enterprise-server@3.21/admin/managing-github-actions-for-your-enterprise/managing-access-to-actions-from-githubcom/manually-syncing-actions-from-githubcom) de executar esse processo.
- **C** · GHES não tem acesso aos runners hospedados pelo GitHub. Isso é indicado na [documentação do `actions/actions-sync`](https://docs.github.com/en/enterprise-server@3.21/admin/managing-github-actions-for-your-enterprise/managing-access-to-actions-from-githubcom/manually-syncing-actions-from-githubcom).
- **D** · O GitHub Connect permite acesso automático às ações do GitHub.com. Os usuários devem seguir um processo de configuração, mas geralmente isso só precisa ser feito uma vez. Consulte a [documentação do GitHub Connect](https://docs.github.com/en/enterprise-server/admin/managing-github-actions-for-your-enterprise/managing-access-to-actions-from-githubcom/enabling-automatic-access-to-public-githubcom-actions-using-github-connect#enabling-automatic-access-to-public-githubcom-actions) para mais detalhes.
- **E** · [GitHub Enterprise Server](https://docs.github.com/en/enterprise-server@3.21/admin/overview/about-github-enterprise-server) é uma versão auto-hospedada da plataforma do GitHub. As instâncias de [GitHub Enterprise Cloud](https://docs.github.com/en/enterprise-cloud@latest/admin/overview/about-github-enterprise-cloud) são hospedadas em um subdomínio dedicado do GHE.com. Todos os subdomínios do GHE.com são hospedados pelo GitHub.

[Documentação oficial](https://docs.github.com/en/enterprise-server@3.21/admin/overview/about-github-enterprise-server) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-132.md)

</details>

### 133. Por que usar um SHA de commit ao invés de uma tag para fixar uma action?

Selecione **3** alternativas.



**A)** SHAs de commit são mais seguros



**B)** SHAs de commit são imutáveis, enquanto tags têm o potencial de serem alteradas



**C)** SHAs de commit são mais convenientes de usar em comparação com tags



**D)** SHAs de commit garantem apontar para exatamente o mesmo código todas as vezes, enquanto as tags não

**E)** SHAs de commit são mais difíceis de rastrear em uma auditoria, dificultando para agentes mal-intencionados determinar como o código de uma action se encaixa nos processos gerais.



<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativas corretas · A, B, D**

- **A** · SHAs de commit são mais seguros porque atualmente são a única forma de usar uma action como um lançamento imutável.
- **B** · [Tags](https://git-scm.com/book/en/v2/Git-Basics-Tagging) apontam para commits específicos. Sua referência pode ser alterada, o que nem sempre é evidente. Vulnerabilidades relacionadas a tags podem ser mitigadas ativando [lançamentos imutáveis](https://docs.github.com/en/code-security/concepts/supply-chain-security/immutable-releases), mas um SHA de commit sempre apontará para o mesmo commit e é imutável.  
- **B** · Reexecutar um workflow usa o mesmo SHA de commit e referência Git do evento original que acionou a execução do workflow.
- **C** · Apesar de serem mais seguros, as tags são geralmente mais fáceis de usar.
- **E** · SHAs de commit sempre apontam para o mesmo commit. Ao fixar uma ação em um SHA, o SHA é explicitamente referenciado, o que significa que você pode encontrar o commit correspondente no repositório da action. Esses fatores tornam a auditoria mais fácil.  
- **E** · Tags podem ter suas referências alteradas, e isso nem sempre é evidente. Isso pode resultar em cenários confusos quando a tag aponta para um novo commit, porque o código que referencia a ação aparenta não ter sido modificado. Assim, em cenários de auditoria, será necessário descobrir para qual commit a tag estava apontando e para qual ela está apontando atualmente.

[Documentação oficial](https://docs.github.com/en/actions/reference/security/secure-use#using-third-party-actions) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-133.md)

</details>

### 134. Como executar scripts JavaScript personalizados diretamente em um workflow do GitHub Actions?



**A)** Por meio da ação `actions/github-script`



**B)** Habilitando a configuração 'Allow custom JavaScript scripts' nas configurações de Actions de um repositório



**C)** Habilitando a configuração 'Allow custom JavaScript scripts' nas configurações de Actions de uma organização



**D)** Escrevendo o conteúdo de um bloco de script na variável ambiental `GITHUB_SCRIPT`



**E)** Em uma ação JavaScript, configure a chave `using` para `'github-script'`



<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**

- **A** · `actions/github-script` permite que você escreva e utilize JavaScript inline para fazer chamadas de API e acessar o contexto do workflow. Para usar o `actions/github-script`, você o chama como qualquer outra ação, conforme descrito na [documentação](https://github.com/actions/github-script).
- **B** · Não existe uma configuração 'Allow custom JavaScript scripts' nas configurações de Actions de um repositório.
- **C** · Não existe uma configuração 'Allow custom JavaScript scripts' nas configurações de Actions de um repositório. Embora você possa precisar habilitar configurações como 'Allow actions created by Github' nas configurações de Actions de uma organização para usar ações oficiais do GitHub, isso não está relacionado apenas ao `actions/github-script`.
- **D** · `GITHUB_SCRIPT` não é uma variável ambiental padrão do GitHub Actions. Uma lista de variáveis ambientais padrão pode ser encontrada na [documentação](https://docs.github.com/en/actions/reference/workflows-and-actions/variables).
- **E** · Ações JavaScript devem ter a chave `using` configurada como `node*`, onde `*` é uma versão do Node.js suportada. Geralmente, ações JavaScript não têm necessidade de utilizar `actions/github-script`.

[Documentação oficial](https://github.com/marketplace/actions/github-script) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-134.md)

</details>

### 135. Você bifurcou um repositório para melhorar um fluxo de trabalho que utiliza um secret para acessar um aplicativo de terceiros. Você acionou o fluxo de trabalho antes de editar seu código para obter um resultado inicial, mas descobriu que o fluxo de trabalho falhou. Por que isso ocorreu?



**A)** Repositórios bifurcados não herdam secrets do repositório original  



**B)** Ao herdar o secret do repositório original, ocorreu um erro durante a bifurcação que resultou em um secret malformado ou inválido



**C)** O secret herdado tinha um tamanho maior que 48 KB



**D)** Repositórios bifurcados herdam apenas secrets de repositórios, então o secret usado no fluxo de trabalho deve ser um secret organizacional ou de ambiente.



<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**

- **A** · Como medida de segurança, (com exceção de `GITHUB_TOKEN`) os secrets não são transmitidos ao runner quando um fluxo de trabalho é acionado a partir de um repositório bifurcado. Isso resultará na falha do fluxo de trabalho se ele referenciar um secret do repositório original.
- **B** · Com exceção de `GITHUB_TOKEN`, os secrets não são transmitidos ao runner quando um fluxo de trabalho é acionado a partir de um repositório bifurcado. Portanto, tal malformação não poderia ocorrer.
- **C** · Com exceção de `GITHUB_TOKEN`, os secrets não são transmitidos ao runner quando um fluxo de trabalho é acionado a partir de um repositório bifurcado. Portanto, o tamanho não é um fator a ser considerado.
- **D** · Com exceção de `GITHUB_TOKEN`, os secrets não são transmitidos ao runner quando um fluxo de trabalho é acionado a partir de um repositório bifurcado. Isso se aplica a todos os tipos de secrets (repositório, ambiente e organizacional).

[Documentação oficial](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets?tool=webui#using-secrets-in-a-workflow) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-135.md)

</details>

