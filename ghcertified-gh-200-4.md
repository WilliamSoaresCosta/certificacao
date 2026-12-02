# GH-200 · GitHub Actions · Questões 136 a 178

[Voltar ao índice](README.md)

Questões e gabaritos do [GHCertified e seus colaboradores](https://github.com/v-fidelusaleksander/ghcertified), disponibilizados sob a [GPL-3.0](LICENSE-GHCERTIFIED.txt). Adaptado em 2 de dezembro de 2026 para exibir o gabarito ao clicar. O gabarito segue a fonte comunitária.

### 136. Você possui um workflow que utiliza a matriz abaixo. Se um trabalho na matriz falhar, como você pode garantir que outros trabalhos em andamento e na fila na matriz não sejam cancelados?

```yaml
jobs:
  deploy:
    strategy:
      matrix:
        version: ["1", "1.2", "1.3"]
        os: [ubuntu-latest, windows-latest]
```

**A)** Defina `jobs.<job_id>.strategy.fail-fast` como `false`



**B)** Nada precisa ser feito, já que `jobs.<job_id>.strategy.fail-fast` tem uma configuração padrão como `false`



**C)** Defina `jobs.<job_id>.strategy.matrix.fail-fast` como `false`



**D)** Nada precisa ser feito, já que `jobs.<job_id>.strategy.matrix.fail-fast` tem uma configuração padrão como `false`



**E)** Não há como aplicar esse comportamento, não pode ser contornado.

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**

- **A** · `jobs.<job_id>.strategy.fail-fast` está definido como `true` por padrão, o que significa que, se um trabalho de matriz falhar, outros trabalhos de matriz em andamento e na fila serão cancelados. Você deve definir explicitamente `fail-fast` como `false` para evitar esse comportamento.
- **B** · `jobs.<job_id>.strategy.fail-fast` está definido como `true` por padrão.
- **C** · Isso está incorreto, `fail-fast` é no nível de `strategy`, não no nível de `matrix`. Se você definir `fail-fast` no nível de `matrix`, funcionará como parte da [configuração do trabalho](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/run-job-variations#adding-a-matrix-strategy-to-your-workflow-job) e não afetará o cancelamento/continuação de outros trabalhos de matriz.
- **D** · Isso está incorreto, `fail-fast` é no nível de `strategy`, não no nível de `matrix`.

[Documentação oficial](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax#jobsjob_idstrategyfail-fast) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-136.md)

</details>

### 137. Quantos trabalhos serão executados na seguinte matriz?

```yaml
jobs:
  test_deploy:
    strategy:
      matrix:
        os: [ubuntu-latest, windows-latest]
        version: [1, 2]
        include:
            - comment-color: "green"
            - error-color: "red"
            - os: "ubuntu-latest"
              comment-color: "blue"
            - os: "macos-latest"
              comment-color: "yellow"
```

**A)** 5








**B)** 6

**C)** 7

**D)** 10

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**

- **A** · Esta matriz produz 5 trabalhos com as seguintes combinações na matriz:
- **A** · `os:ubuntu-latest,version:1,comment-color:blue,error-color:red` 
- **A** · `os:ubuntu-latest,version:2,comment-color:blue,error-color:red` 
- **A** · `os:windows-latest,version:1,comment-color:green,error-color:red` 
- **A** · `os:windows-latest,version:2,comment-color:green,error-color:red` 
- **A** · `os:macos-latest,comment-color:yellow` 
- **A** · Uma chave `include` NÃO definida em `strategy.matrix` pode ser adicionada a uma configuração de trabalho desde que não sobrescreva a configuração. Chaves `include` já presentes em `strategy.matrix` criarão um novo trabalho se tiverem um novo valor.

[Documentação oficial](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/run-job-variations#expanding-or-adding-matrix-configurations) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-137.md)

</details>

### 138. Você quer criar um workflow `Post-Deploy` que realiza atividades relacionadas a pós-implantação. Qual evento disparador o workflow `Post-Deploy` deve usar para que ele seja executado automaticamente após um workflow especificado ser concluído?



**A)** `workflow_run`



**B)** `workflow_trigger`



**C)** `workflow_dispatch`



**D)** `workflow_call`



<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**

- **A** · `workflow_run` permite disparar um workflow assim que outros workflows especificados forem concluídos (independentemente do sucesso). Observe que, embora esta pergunta especificamente trate de workflows concluídos, o `workflow_run` também pode ser configurado para disparar um workflow quando outros workflows especificados forem acionados ou iniciados em um runner.
- **B** · Não existe tal evento disparador.
- **C** · `workflow_dispatch` é usado para disparar um workflow manualmente. Veja [a documentação](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#workflow_dispatch) para mais informações.
- **D** · `workflow_call` é usado para que um workflow possa ser chamado a partir de outros workflows ou ações. Veja [a documentação](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#workflow_call) para mais informações.

[Documentação oficial](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#workflow_run) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-138.md)

</details>

### 139. De quais maneiras você pode habilitar o registro de diagnóstico do runner?

Selecione **2** alternativas.



**A)** Definindo um segredo ou variável chamada `ACTIONS_RUNNER_DEBUG` como `true`



**B)** Reexecutando um workflow com `Enable debug logging enabled`

**C)** Adicionando uma pasta de nível superior chamada `ACTIONS_RUNNER_DEBUG` ao repositório do workflow

**D)** Adicionando uma subpasta `runner-diagnostic-logs` ao diretório `_diag` do runner hospedado localmente que está sendo usado



**E)** Renomeando o diretório `_diag` de um runner hospedado localmente para `runner-diagnostic-logs`



<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativas corretas · A, B**

- **A** · Nota: `ACTIONS_RUNNER_DEBUG` pode ser definida como um segredo ou variável no nível da organização ou do repositório.
- **D** · `runner-diagnostic-logs` é o nome da pasta que o GitHub gera quando `ACTIONS_RUNNER_DEBUG` está habilitado. Para evitar confusão, uma pasta com esse nome não deve ser criada em nenhum outro lugar.
- **E** · Renomear o diretório `_diag` nunca deve ser feito, pois isso pode afetar potencialmente as atividades de registro.

[Documentação oficial](https://docs.github.com/en/actions/how-tos/monitor-workflows/enable-debug-logging#enabling-runner-diagnostic-logging) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-139.md)

</details>

### 140. Você está criando um workflow reutilizável que tem `branch-name` como entrada. Como você pode executar condicionalmente uma etapa nesse workflow se o nome da branch começar com 'smoke-test'?



**A)** Use o método embutido `startsWith` em combinação com `jobs.<job_id>.steps[*].if`

```yaml
    if: startsWith(inputs.branch-name, 'smoke-test')
```

**B)** Use o método embutido `startsWith` em combinação com `jobs.<job_id>.steps[*].if`

```yaml
    if: inputs.branch-name.startsWith('smoke-test')
``` 

**C)** Use o filtro `branches` em `workflow_call`

```yaml
on:
  workflow_call:
    branches:
        - 'smoke-test/**'
```

**D)** Use condicionais shell em combinação com `jobs.<job_id>.steps[*].if`

```yaml
    if: [[ "${{inputs.branch-name}}" == "smoke-test"* ]]
```

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**

- **B** · Você não pode usar encadeamento de métodos com métodos embutidos do GitHub Actions. Quase todos os métodos embutidos são escritos no estilo `methodName(arg1,arg2,...)`
- **C** · O filtro `branches` não está disponível para o acionador de evento `workflow_call`. Além disso, os acionadores de eventos de workflow não podem ser usados para controlar se uma etapa será executada ou não
- **D** · Apenas contextos e expressões suportados pelo GitHub Actions podem ser usados em condicionais de `jobs.<job_id>.steps[*].if`.

[Documentação oficial](https://docs.github.com/en/actions/reference/workflows-and-actions/expressions#startswith) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-140.md)

</details>

### 141. Por que você deve usar `hashFiles` ao utilizar `actions/cache`?

```yaml
  - uses: actions/cache@v5
    with:
      path: ~/.npm
      key: ${{ runner.os }}-build-${{ env.cache-name }}-${{ hashFiles('**/package-lock.json') }}
```

**A)** Se uma chave de cache contém o arquivo de dependências envolvido em `hashFiles`, a chave muda quando o arquivo de dependências é atualizado, o que ajuda a mantê-lo atualizado.



**B)** `hashFiles` é necessário para compatibilidade com runners do Windows.

**C)** Quando se usa `hashFiles` como parte de uma chave de cache, se houver uma falha de cache, `hashFiles` fornece informações adicionais de depuração.  

**D)** Quando se usa `hashFiles` como parte de uma chave de cache, uma etapa adicional será gerada no fluxo de trabalho chamador. Esta etapa do fluxo de trabalho imprime o valor do hash SHA-256 da chave de cache para fins de referência.  



<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**

- **A** · `hashFiles` é uma função integrada do GitHub que cria um hash do caminho especificado. Utilizá-lo para compor uma chave de cache faz com que o hash seja regenerado, o que, por sua vez, atualiza a chave de cache. A documentação oficial de [Referência de Cache de Dependências](https://docs.github.com/en/actions/reference/workflows-and-actions/dependency-caching#example-using-the-cache-action) mostra como usar `hashFiles` como parte de uma chave de cache.
- **D** · Criar um hash da chave de cache não seria útil na maioria das situações.

[Documentação oficial](https://docs.github.com/en/actions/reference/workflows-and-actions/expressions#hashfiles) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-141.md)

</details>

### 142. Qual das seguintes respostas está correta em relação aos tokens de acesso de instalação?

Selecione **3** alternativas.



**A)** Os tokens de acesso de instalação são tokens de curta duração ideais para atividades de automação, mas exigem a configuração de um Github App.

**B)** `GITHUB_TOKEN` é um tipo de token de acesso de instalação.



**C)** O `actions/create-github-app-token` pode ser chamado dentro de workflows para criar um token de acesso de instalação disponível para uso imediato.

**D)** O `actions/create-github-app-token` pode ser chamado dentro de workflows para criar um token de acesso de instalação, mas o token de acesso de instalação só pode ser usado em execuções futuras do workflow.



**E)** Os tokens de acesso de instalação não podem ser configurados para atuar em nome do GitHub App associado a eles.



<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativas corretas · A, B, C**

- **B** · `GITHUB_TOKEN` é um token de acesso de instalação do GitHub App que é gerado automaticamente para cada execução de workflow. Veja a [documentação](https://docs.github.com/en/actions/concepts/security/github_token) para detalhes adicionais.
- **D** · Uma vez criado, um token de acesso de instalação pode ser usado imediatamente. Veja a [página oficial desta ação](https://github.com/actions/create-github-app-token) para mais detalhes.
- **E** · Os tokens de acesso de instalação são frequentemente configurados para atuar em nome do GitHub App associado a eles. Isso pode ajudar na auditoria de atividades automáticas.

[Documentação oficial](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/authenticating-as-a-github-app-installation#using-an-installation-access-token-to-authenticate-as-an-app-installation) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-142.md)

</details>

### 143. Sua organização deseja reduzir o período de retenção para artefatos armazenados, citando preocupações com armazenamento. Como isso pode ser feito em nível organizacional?



**A)** Navegando para as configurações de Actions da organização e editando o valor da configuração "Retenção de artefatos e logs"

**B)** Usando runners hospedados por conta própria, criando um arquivo `.github/retention-policy.yml` e especificando o valor da chave `artifact-retention-period`  



**C)** Isso não pode ser feito em nível organizacional. Todos os workflows que utilizam `actions/upload-artifact` devem usar a entrada obrigatória `retention-days`.  



**D)** Isso não pode ser feito: os artefatos são estritamente armazenados por 90 dias em todos os sistemas que implementam Github Actions.  



<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**

- **B** · Personalizar períodos de retenção de artefatos não se limita aos runners hospedados por conta própria.
- **C** · Embora a entrada `retention-days` possa ser usada para personalizar o período de retenção de artefatos individuais criados por um workflow, isso é inadequado se for tentar aplicar uma política abrangente em nível organizacional. Além disso, a entrada `retention-days` é [opcional, não obrigatória](https://github.com/actions/upload-artifact#inputs).
- **D** · O período padrão de retenção para artefatos é de 90 dias. É possível alterar esse valor em todos os sistemas que implementam Github Actions.

[Documentação oficial](https://docs.github.com/en/organizations/managing-organization-settings/configuring-the-retention-period-for-github-actions-artifacts-and-logs-in-your-organization) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-143.md)

</details>

### 144. Como você pode alterar o período de retenção para artefatos gerados por um determinado workflow?



**A)** Utilizando o input `retention-days` em `actions/upload-artifact` 

**B)** Utilizando o input `retention-days` em `actions/download-artifact`



**C)** No repositório do workflow, navegando até as configurações do Actions e editando o valor da configuração "Artifact and log retention" para o workflow listado.



**D)** Navegando até as configurações de Actions da organização e editando o valor da configuração "Artifact and log retention"



<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**

- **B** · `actions/download-artifact` é usado para baixar artefatos. Portanto, ele não determina por quanto tempo um artefato enviado deve ser retido. Além disso, `retention-days` não é um input para esta ação. Veja [a documentação](https://github.com/actions/download-artifact#inputs) para mais detalhes.
- **C** · Embora você possa editar a configuração ["Artifact and log retention"](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/enabling-features-for-your-repository/managing-github-actions-settings-for-a-repository#configuring-the-retention-period-for-github-actions-artifacts-and-logs-in-your-repository) em um repositório, isso se aplica a todos os workflows desse repositório, e não a um workflow individual. Essa configuração não lista workflows individuais.
- **D** · Embora você possa editar a configuração ["Artifact and log retention"](https://docs.github.com/en/organizations/managing-organization-settings/configuring-the-retention-period-for-github-actions-artifacts-and-logs-in-your-organization) em uma organização, isso se aplica a todos os workflows dentro da organização, e não a um workflow individual.

[Documentação oficial](https://github.com/actions/upload-artifact#inputs) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-144.md)

</details>

### 145. De quais maneiras é possível baixar um artefato?

Selecione **3** alternativas.



**A)** Usando a ação `actions/download-artifact` em um workflow 

**B)** Baixando artefatos da interface do usuário do GitHub Actions no fluxo de execução do workflow



**C)** Usando um endpoint específico da API do GitHub



**D)** Usando a ação `actions/upload-artifact` em um workflow



**E)** Acessando remotamente runners auto-hospedados via SSH e acessando o diretório `.github/artifacts`



<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativas corretas · A, B, C**

- **B** · Usar a interface oferece uma abordagem prática para baixar artefatos. Consulte a [documentação](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/download-workflow-artifacts) para mais detalhes.
- **C** · A API do GitHub possui um endpoint "Baixar um artefato". Consulte a [documentação](https://docs.github.com/en/rest/actions/artifacts?apiVersion=2026-03-10#download-an-artifact) para mais detalhes.
- **D** · `actions/upload-artifact` é usado para enviar artefatos, não para baixá-los
- **E** · Geralmente, artefatos são armazenados usando a infraestrutura do GitHub, não nos runners. Há uma exceção: ao usar o GitHub Enterprise Server (GHES), os artefatos e outros dados gerados por execuções de workflow são armazenados em um armazenamento externo de blobs. Consulte a [documentação](https://docs.github.com/en/enterprise-server/admin/managing-github-actions-for-your-enterprise/getting-started-with-github-actions-for-your-enterprise/getting-started-with-github-actions-for-github-enterprise-server#external-storage-requirements) para mais detalhes sobre o armazenamento no GHES.

[Documentação oficial](https://github.com/actions/upload-artifact#inputs) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-145.md)

</details>

### 146. Quais afirmações são verdadeiras sobre `github.ref` quando o fluxo de trabalho é acionado por um evento `pull_request`?

Selecione **2** alternativas.



**A)** Em pull requests que não foram mesclados, `github.ref` refere-se à ref totalmente formada da branch/tag de merge do pull request.



**B)** Em pull requests que foram mesclados, `github.ref` refere-se à ref totalmente formada da branch na qual foi mesclado.



**C)** Em pull requests (independentemente do status de mesclagem), `github.ref` refere-se ao número do pull request.



**D)** Em pull requests (independentemente do status de mesclagem), `github.ref` é o SHA do último commit de mesclagem na branch `GITHUB_REF`.



**E)** Em pull requests que não foram mesclados, `github.ref` é a ref totalmente formada do título do pull request.



**F)** Em pull requests que foram mesclados, `github.ref` é o tipo de ref totalmente formada que acionou a execução do fluxo de trabalho. O valor será `branch`, `tag` ou `null` (se a ref não foi totalmente formada).



<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativas corretas · A, B**

- **A** · Por exemplo, se o número do pull request (aberto) fosse #123, `github.ref` seria `refs/pull/123/merge`. Para mais informações sobre refs, veja a [documentação oficial do Git](https://git-scm.com/book/en/Git-Internals-Git-References).
- **B** · Por exemplo, se você estivesse mesclando algo na branch `main`, `github.ref` seria `ref/heads/main` após o pull request ter sido mesclado.
- **C** · Para o evento `pull_request`, o valor de `github.ref` varia dependendo de o pull request ter sido mesclado ou não. Este valor será sempre uma ref, e não o número do pull request.
- **D** · `github.sha` é o que aponta para o SHA mais recente na branch de mesclagem (ex. `refs/pull/PULL_REQUEST_NUMBER/merge`). Consulte a [documentação de eventos](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#pull_request) para mais detalhes (procure por `GITHUB_SHA`).
- **E** · As refs não são formadas a partir de títulos de pull requests. `github.event.pull_request.title` contém o título do pull request. Consulte a [documentação](https://docs.github.com/en/webhooks/webhook-events-and-payloads#pull_request) para mais detalhes.
- **F** · `github.ref_type` é o valor do tipo de ref que acionou a execução do fluxo de trabalho. Ele só pode conter `branch` ou `tag`; `null` não é um valor válido. Consulte o link da documentação nesta pergunta para mais detalhes.

[Documentação oficial](https://docs.github.com/en/actions/reference/workflows-and-actions/contexts#github-context) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-146.md)

</details>

### 147. Você tem um segredo codificado em base-64 que você decodifica em um workflow do GitHub Actions. Como você pode garantir que o segredo decodificado não apareça acidentalmente no registro do workflow?



**A)** Usando o comando `add-mask` no workflow em jobs onde o segredo decodificado pode ser utilizado.



**B)** Nada precisa ser feito, pois a infraestrutura do GitHub Actions automaticamente oculta segredos decodificados.



**C)** Evitar o uso de instruções de impressão que contenham o segredo decodificado, já que essa é a única maneira do segredo decodificado aparecer no registro do workflow.



**D)** Usando a função integrada `maskSecret` para ocultar o segredo decodificado em casos onde ele pode ser utilizado.



<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**

- **A** · O uso do `add-mask` irá ocultar os valores que o GitHub Actions não detecta como segredo. Isso precisa ser feito uma vez por valor, por job que utiliza o segredo decodificado.
- **B** · Não é garantido que o GitHub Actions consiga automaticamente detectar e ocultar segredos transformados conforme a [documentação](https://docs.github.com/en/actions/reference/security/secure-use#use-secrets-for-sensitive-information).
- **C** · Embora evitar instruções de impressão que contenham segredos decodificados seja recomendado, segredos decodificados podem aparecer em outros lugares no registro do workflow, como em mensagens relacionadas a chamadas de API.
- **D** · `maskSecret` não é uma função integrada fornecida pelo GitHub Actions.

[Documentação oficial](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-commands#masking-a-value-in-a-log) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-147.md)

</details>

### 148. Qual afirmação é verdadeira em relação ao `github.ref` quando o workflow é acionado por um evento de push?



**A)** Em eventos de push, `github.ref` é a referência completamente formada do branch ou tag que foi enviado. 



**B)** Em eventos de push, `github.ref` é a mensagem do commit que acionou o workflow.



**C)** Em eventos de push, `github.ref` é o SHA do commit que acionou o workflow.



**D)** Em eventos de push, `github.ref` é a descrição do commit que acionou o workflow.

**E)** Em eventos de push, `github.ref` é o tipo de referência completamente formada que acionou a execução do workflow. O valor será `branch`, `tag` ou `null` (se a referência não estiver completamente formada).



<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**

- **A** · Para mais informações sobre referências, consulte a documentação oficial do [Git](https://git-scm.com/book/en/Git-Internals-Git-References).
- **B** · `github.event.head_commit.message` contém a última mensagem de commit. Consulte a [documentação](https://docs.github.com/en/webhooks/webhook-events-and-payloads#push) para mais detalhes.
- **C** · `github.sha` é o que aponta para o SHA do commit. Consulte a [documentação de eventos](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows) e o link do documento nesta pergunta para mais detalhes.
- **E** · `github.ref_type` é o valor do tipo de referência que acionou a execução do workflow. Ele só pode conter `branch` ou `tag`; `null` não é um valor válido. Consulte o link do documento nesta pergunta para mais detalhes.

[Documentação oficial](https://docs.github.com/en/actions/reference/workflows-and-actions/contexts#github-context) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-148.md)

</details>

### 149. O que escrever em `GITHUB_STEP_SUMMARY` faz?

```yaml
- name: "Escrever resultados do conjunto de testes"
  run: |
    echo "Os resultados do conjunto de testes são:" >> $GITHUB_STEP_SUMMARY
```

**A)** Adiciona esta linha ao resumo da tarefa



**B)** Adiciona esta linha como um subtítulo ao nome da etapa na interface do usuário do GitHub Actions

**C)** Adiciona esta linha ao artefato embutido `github-steps-summary.md`

**D)** Exibe esta linha como uma mensagem de depuração no nível da etapa



<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**

- **A** · Escrever em `GITHUB_STEP_SUMMARY` adiciona ao resumo da tarefa, que pode ser usado como uma versão simplificada do log do fluxo de trabalho.
- **D** · Para exibir uma mensagem de depuração em uma etapa, você deve usar a sintaxe `::debug::`. Consulte a seção "Configurando uma mensagem de depuração" na documentação vinculada.

[Documentação oficial](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-commands#adding-a-job-summary) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-149.md)

</details>

### 150. Dorothea está solucionando problemas de um fluxo de trabalho acionado por um evento de push e está interessada em ver detalhes sobre o webhook. Como ela pode visualizar todo o payload do webhook que acionou o fluxo de trabalho?



**A)** Imprimindo o conteúdo do objeto `github.event` em uma etapa



**B)** Marcando a caixa de seleção "Show event webhook payload" nas opções de execução do fluxo de trabalho.

**C)** Definindo um segredo ou variável chamada `SHOW_EVENT_PAYLOAD` com valor `true`

**D)** Navegando até a seção "Webhooks" nas configurações do repositório



<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**

- **A** · `github.event` mostrará o payload completo do webhook do evento. Este payload varia conforme o tipo de evento. Consulte [Eventos e payloads de Webhook](https://docs.github.com/en/webhooks/webhook-events-and-payloads) para mais detalhes.
- **D** · A seção "Webhooks" nas configurações do repositório mostrará apenas detalhes para webhooks personalizados, não webhooks de eventos padrão como `push`.

[Documentação oficial](https://docs.github.com/en/actions/reference/workflows-and-actions/contexts#github-context) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-150.md)

</details>

### 151. O que você deve usar ao passar informações entre jobs: saídas de job ou `GITHUB_ENV`?



**A)** Saídas de job, porque o valor das variáveis de ambiente definidas escrevendo para `GITHUB_ENV` se aplica apenas ao job atual.



**B)** `GITHUB_ENV`, porque as saídas de job só podem ser definidas e referenciadas dentro do mesmo job.

**C)** Saídas de job, porque são mais simples de configurar



**D)** `GITHUB_ENV`, porque usá-lo para definir variáveis de ambiente coloca significativamente menos pressão no runner, reduzindo o tempo de execução do workflow.

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**

- **A** · Embora `env` possa ser definido no nível do workflow (significando que suas variáveis podem ser referenciadas por múltiplos jobs), isso não significa que alterar o valor da variável de ambiente permaneça além do job que a alterou.
- **C** · Configurar e referenciar saídas de job é mais complicado do que utilizar `GITHUB_ENV`. Por exemplo, saídas de job exigem configurar um bloco de `outputs`, adicionar um `id` a uma etapa e usar `needs` para indicar dependências.

[Documentação oficial](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-variables#passing-values-between-steps-and-jobs-in-a-workflow) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-151.md)

</details>

### 152. Preencha o espaço em branco: Ao usar runners auto-hospedados, o cache de ferramentas ___



**A)** começa vazio e deve ser populado para salvar ferramentas entre execuções



**B)** começa da mesma maneira que os runners hospedados pelo GitHub, ou seja, pré-populado com certas ferramentas



**C)** começa com as mesmas ferramentas que os runners hospedados pelo GitHub, além de uma seleção de ferramentas personalizadas para melhorar a gestão de runners auto-hospedados

**D)** não pode ser populado

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**

- **A** · Os caches de ferramentas permitem armazenar diferentes versões de ferramentas, o que possibilita uma atividade mais rápida dos runners auto-hospedados. Sem caches de ferramentas, os runners auto-hospedados que usam `actions/setup-*` demoram mais para executar.
- **B** · Embora os runners hospedados pelo GitHub venham com algumas ferramentas pré-instaladas, esse não é o caso para os runners auto-hospedados.

[Documentação oficial](https://docs.github.com/en/enterprise-server@3.21/admin/managing-github-actions-for-your-enterprise/managing-access-to-actions-from-githubcom/setting-up-the-tool-cache-on-self-hosted-runners-without-internet-access) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-152.md)

</details>

### 153. Quais dos seguintes eventos podem acionar um workflow que não foi mesclado no branch padrão?

Selecione **2** alternativas.



**A)** `push`

**B)** `pull_request`



**C)** `repository_dispatch`

**D)** `star`

**E)** `issues`

**F)** `issue_comment`

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativas corretas · A, B**

- **B** · Para acionar um workflow via `pull_request`, o branch que contém o workflow deve ser o branch alvo da pull request.

[Documentação oficial](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#pull_request) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-153.md)

</details>

### 154. Quando você construiria uma ação de contêiner Docker para compartilhar no GitHub Actions marketplace?



**A)** As ações de contêiner Docker garantem um ambiente de execução consistente e dependências específicas sem que os usuários precisem lidar com esses aspectos por conta própria

**B)** As ações de contêiner Docker são uma ação pronta para uso e de baixo custo



**C)** As ações de contêiner Docker têm velocidade de inicialização rápida nos runners do Windows e macOS



**D)** As ações de contêiner Docker são um conjunto de etapas dentro de outros workflows que são executados no contexto do workflow/ação que os chamou



**E)** As ações de contêiner Docker permitem que você utilize o Docker sem exigir um arquivo `action.yml`



<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**

- **B** · As ações de contêiner Docker não são consideradas de baixo custo, pois exigem o uso de uma imagem (pré-construída ou especificada pelo `Dockerfile`), um script de ponto de entrada e, possivelmente, lógica de pré e pós-ponto de entrada.
- **C** · Contêineres Docker só podem ser executados em runners de sistema operacional Linux (`ubuntu-latest` para runners hospedados pelo GitHub). Eles também demoram mais em comparação com ações em JavaScript e compostas.
- **D** · Um "conjunto reutilizável de etapas" descreve uma ação composta, não uma ação de contêiner Docker
- **E** · Todas as ações, independentemente do tipo, devem usar um arquivo `action.yml`

[Documentação oficial](https://docs.github.com/en/actions/concepts/workflows-and-actions/custom-actions#docker-container-actions) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-154.md)

</details>

### 155. Marianne tem um branch de feature que contém seu novo arquivo de workflow, que está configurado para ser acionado às 2h da manhã todos os dias, usando a sintaxe abaixo. No entanto, no dia seguinte, o workflow não é acionado. Qual pode ser o motivo disso?

```yaml
on:
    schedule:
        cron:
            "0 2 * * *"
```

**A)** O arquivo de workflow deve existir no branch padrão para ser acionado pelo evento `schedule`

**B)** A sintaxe de `cron` não está agendada corretamente



**C)** `schedule` não pode ser o único evento no workflow. Ele deve ser emparelhado com um evento baseado no repositório, como `push`

**D)** A sintaxe `@daily` não foi utilizada



**E)** O repositório privado que contém o workflow não teve nenhuma atividade no repositório por mais de 60 dias, desativando automaticamente o workflow.



<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**

- **B** · `"0 2 * * *"` na sintaxe CRON significa "executar todos os dias às 2h da manhã". Mesmo que a programação estivesse configurada incorretamente, o workflow ainda não seria acionado, pois não está presente no branch padrão.
- **D** · A sintaxe não padrão do CRON, como `@daily`, não é suportada pelo GitHub Actions.
- **E** · Essa desativação automática ocorre apenas em repositórios públicos, e não em repositórios privados.

[Documentação oficial](https://docs.github.com/en/actions/using-workflows/events-that-trigger-workflows#schedule) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-155.md)

</details>

### 156. De que maneiras você pode excluir artefatos de fluxo de trabalho?

Selecione **3** alternativas.



**A)** Usando a interface do usuário do GitHub Actions para navegar até uma execução de fluxo de trabalho e excluir os artefatos individualmente

**B)** Usando a interface do usuário do GitHub Actions para excluir a execução do fluxo de trabalho que gerou os artefatos



**C)** Usando um endpoint específico da API do GitHub



**D)** Usando a ação `actions/delete-artifact` em um fluxo de trabalho

**E)** Acessando remotamente runners auto-hospedados via SSH, navegando até o diretório `.github/artifacts` e excluindo os artefatos selecionados



**F)** Configurando o período de retenção de artefatos para 0 dias



<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativas corretas · A, B, C**

- **B** · Excluir uma execução de fluxo de trabalho também exclui os artefatos associados à execução.
- **C** · A API do GitHub possui um endpoint "Delete an artifact". Veja a [documentação](https://docs.github.com/en/rest/actions/artifacts?apiVersion=2026-03-10#delete-an-artifact) para mais detalhes.
- **E** · Em geral, os artefatos são armazenados usando a infraestrutura do GitHub, não os runners.
- **F** · Períodos de retenção de artefatos não podem ser configurados para 0 dias. Veja a [documentação](https://docs.github.com/en/organizations/managing-organization-settings/configuring-the-retention-period-for-github-actions-artifacts-and-logs-in-your-organization) para mais informações.

[Documentação oficial](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/remove-workflow-artifacts) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-156.md)

</details>

### 157. Petra está criando um workflow cujo único job é chamado `post-merge`. Como ela pode configurar o job para ser acionado após um Pull Request ser mesclado?



**A)** Especificar o tipo de atividade `pull_request` como `closed`, e usar uma condicional no nível do job para verificar se `github.event.pull_request.merged` é verdadeiro

```yaml
on:
    pull_request:
        types: [closed]

jobs:
    post-merge:
        if: github.event.pull_request.merged == true
``` 

**B)** Especificar o tipo de atividade `pull_request` como `merged`, e usar uma condicional no nível do job para verificar se `github.event.pull_request.merged` é verdadeiro

```yaml
on:
    pull_request:
        types: [merged]
jobs:
    post-merge:
        if: github.event.pull_request.merged == true
``` 

**C)** Especificar o tipo de atividade `pull_request` como `merged` (sem necessidade de condicional no nível do job)

```yaml
on:
    pull_request:
        types: [merged]
jobs:
    post-merge:
``` 

**D)** Especificar o tipo de atividade `pull_request` como `closed` (sem necessidade de condicional no nível do job)

```yaml
on:
    pull_request:
        types: [closed]
jobs:
    post-merge:
``` 

**E)** Especificar o tipo de atividade `pull_request` como `closed` e usar uma condicional no nível do job para verificar se `github.ref` é igual ao branch de mesclagem do Pull Request.

```yaml
on:
    pull_request:
        types: [closed]
jobs:
    post-merge: 
        if: ${{ github.ref == github.event.pull_request.base.ref }}
``` 

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**

- **A** · Para acionar um job de workflow quando um Pull Request for mesclado, você deve especificar tanto o tipo de atividade do Pull Request em `on:` quanto configurar uma condicional no nível do job.
- **B** · O evento `pull_request` não possui um tipo de atividade `merged`. Veja a seção "pull_request" da documentação vinculada para conhecer os tipos de atividade válidos para `pull_request`.
- **C** · O evento `pull_request` não possui um tipo de atividade `merged`.
- **D** · Pull Requests podem ser fechados sem serem mesclados. Se você não usar uma condicional correspondente no nível do job que verifica se o PR foi mesclado, então o job será acionado toda vez que um PR for fechado, não apenas quando ocorrer a mesclagem.
- **E** · Após um Pull Request ser mesclado, `github.ref` será o *ref totalmente formado* do branch de mesclagem (ex. `refs/heads/main`), e não apenas o nome do branch de mesclagem (ex. `main`).

[Documentação oficial](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#running-your-pull_request-workflow-when-a-pull-request-merges) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-158.md)

</details>

### 158. Quais das seguintes afirmações são verdadeiras ao comparar os eventos pull_request e pull_request_target?

Selecione **3** alternativas.



**A)** O evento `pull_request` é executado no contexto do commit de merge, enquanto o `pull_request_target` é executado no contexto do branch padrão do repositório base.



**B)** Os workflows não serão executados na atividade `pull_request` se houver um conflito de merge.

**C)** Tanto os eventos `pull_request` quanto `pull_request_target` possuem tipos de atividade padrão: `opened`, `synchronize` e `reopened`.

**D)** O `pull_request` deve ser usado com cautela, já que PRs oriundos de forks permitirão que o workflow acesse todos os segredos dentro do repositório devido a estarem associados ao branch padrão.



**E)** Os workflows não serão executados na atividade `pull_request_target` se houver um conflito de merge.

**F)** O evento `pull_request_target` deve ser usado quando você deseja executar o código contido nos arquivos alterados de um PR, para realizar tarefas como verificações de CI ou executar suítes de testes.



<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativas corretas · A, B, C**

- **A** · Para mais informações sobre commits de merge, consulte a [documentação](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/incorporating-changes-from-a-pull-request/about-pull-request-merges) do GitHub.
- **D** · Isso é verdadeiro para `pull_request_target`; o `pull_request` não está associado ao branch padrão e, portanto, quando acionado por PRs de forks, o workflow terá acesso limitado a segredos. Veja a seção "pull_request_target" na [documentação](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#pull_request_target) mencionada acima para mais informações.
- **F** · O `pull_request_target` é executado no contexto do branch padrão do repositório, o que pode levar à execução de código não confiável ao realizar atividades como verificações de CI ou suítes de testes. Consulte a [documentação](https://docs.github.com/en/enterprise-cloud@latest/actions/reference/security/secure-use#mitigating-the-risks-of-untrusted-code-checkout) para mais informações.

[Documentação oficial](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#pull_request) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-159.md)

</details>

### 159. Por que você deveria usar OIDC ao conectar um workflow a provedores de nuvem?

Selecione **2** alternativas.



**A)** OIDC evita que você tenha que manter credenciais da nuvem como segredos de GitHub de longa duração 

**B)** OIDC envolve a geração e uso de tokens de curta duração, o que é mais seguro

**C)** Provedores de nuvem exigem o uso de OIDC.



**D)** Usar OIDC permite que você contorne a configuração de políticas de confiança com provedores de nuvem



**E)** OIDC gera JSON web tokens (JWTs) que podem ser usados em vários jobs do workflow



**F)** Usar OIDC em um workflow salvará automaticamente os logs desse workflow no armazenamento em nuvem



<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativas corretas · A, B**

- **C** · OIDC é opcional e recomendado, mas não estritamente exigido.
- **D** · Você deve configurar políticas de confiança com o provedor de nuvem para usar OIDC
- **E** · A infraestrutura OIDC envolve a criação de JWTs que são exclusivos para cada job do workflow
- **F** · OIDC está relacionado à segurança ao conectar-se a provedores de nuvem, não ao armazenamento. Assim, não está envolvido no salvamento de logs de workflow em nenhum lugar.

[Documentação oficial](https://docs.github.com/en/actions/concepts/security/openid-connect) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-160.md)

</details>

### 160. Como os workflows integram-se ao OIDC após o estabelecimento de uma relação de confiança?



**A)** Um job de workflow solicita um token OIDC do provedor OIDC do GitHub. O token OIDC é então validado pelo provedor de nuvem, que fornece um token de acesso à nuvem para que o workflow possa acessar recursos na nuvem.

**B)** Um job de workflow solicita um token de acesso à nuvem do provedor de acesso à nuvem do GitHub. O token é então validado pelo provedor de nuvem, que fornece um token OIDC para que o workflow possa acessar recursos na nuvem.



**C)** O gatilho de evento `on: OIDC_request` solicita um token de acesso à nuvem do provedor de acesso à nuvem do GitHub. O token é então validado pelo provedor de nuvem, permitindo que o workflow acesse recursos na nuvem.



**D)** O gatilho de evento `on: OIDC_request` solicita um token OIDC do provedor OIDC do GitHub. O token é então validado pelo provedor de nuvem, permitindo que o workflow acesse recursos na nuvem.



**E)** Após adicionar um workflow à lista de "workflows permitidos no OIDC" nas configurações do repositório, os workflows criarão automaticamente tokens OIDC e tokens de acesso à nuvem em seu próprio nome. Esses tokens podem ser usados imediatamente no workflow para interagir com provedores de nuvem.



<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**

- **B** · Os tokens OIDC são solicitados primeiro, e então um token de acesso à nuvem é gerado. Tokens OIDC não podem acessar recursos na nuvem.
- **C** · Não existe um gatilho de evento `on: OIDC_request`.
- **D** · Não existe um gatilho de evento `on: OIDC_request`.
- **E** · Não existe uma configuração de "workflows permitidos no OIDC".

[Documentação oficial](https://docs.github.com/en/actions/concepts/security/openid-connect#how-oidc-integrates-with-github-actions) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-161.md)

</details>

### 161. Mercedes quer publicar uma action de contêiner Docker criada por ela no GitHub Actions Marketplace. Quais arquivos ela precisa ter, no mínimo, para fazer isso?

Selecione **2** alternativas.



**A)** `action.yml`



**B)** Um `Dockerfile`, se a imagem for construída como parte da action durante a execução do workflow



**C)** Um `Dockerfile`, se a imagem for referenciada a partir de um registro de imagens



**D)** `README.md`



**E)** `.dockerignore`

**F)** `CONTRIBUTING.md`

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativas corretas · A, B**

- **A** · Um arquivo `action.yml` é necessário para que uma action seja publicada no Marketplace, independentemente do tipo.
- **B** · Actions de contêiner Docker requerem um `Dockerfile` apenas se a imagem precisar ser criada do zero e não puder ser puxada de um registro de imagens. O valor de `runs.image` no `action.yml` deve ser o caminho para o `Dockerfile`.
- **C** · Quando uma imagem é referenciada em um registro de imagens, não é necessário um `Dockerfile`. O valor da chave `runs.image` no `action.yml` deve ser prefixado com `docker://` seguido pelo nome da imagem. Consulte as seções "runs" e "runs.image" na [documentação](https://docs.github.com/en/actions/reference/workflows-and-actions/metadata-syntax#runsimage) para mais informações.
- **D** · Embora o arquivo `README.md` seja recomendado pelo GitHub para Actions publicadas no Marketplace, ele não é um requisito obrigatório.

[Documentação oficial](https://docs.github.com/en/actions/how-tos/create-and-publish-actions/publish-in-github-marketplace) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-162.md)

</details>

### 162. Annette precisa escrever um workflow para publicar um pacote `npm` personalizado que será usado apenas pelos membros de sua organização privada. O que o workflow dela deve incluir?

Selecione **3** alternativas.



**A)** Lógica para publicar no GitHub Packages



**B)** Um token com permissões de `write:packages`



**C)** Lógica de comunicação com o registro correspondente do GitHub Packages `https://npm.pkg.github.com`



**D)** Um evento `on:registry_package` sem tipos de atividade especificados



**E)** Um token com permissões de `admin:packages`



**F)** Um evento `on:registry_package` com `types:[published]`



<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativas corretas · A, B, C**

- **A** · GitHub Packages é um registro de pacotes integrado ao GitHub, facilitando o uso quando suas necessidades são específicas ao GitHub (como com actions/workflows). GitHub Packages inclui a capacidade de hospedar pacotes de forma privada.
- **B** · Tokens de acesso pessoal são compatíveis com todos os registros de pacotes do GitHub Packages. Certos registros também suportam o uso de `GITHUB_TOKEN`. Consulte a [documentação](https://docs.github.com/en/packages/learn-github-packages/about-permissions-for-github-packages#about-scopes-and-permissions-for-package-registries) para mais informações.
- **C** · Workflows envolvidos com o GitHub Packages frequentemente envolvem comunicação com o registro de pacotes hospedado no GitHub correspondente, cuja URL tem a sintaxe de `https://<package-type>.pkg.github.com`. Para um exemplo, veja a [documentação sobre o registro npm](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-npm-registry).
- **D** · O evento `on:registry_package` está relacionado a pacotes, mas um workflow não precisa desse evento para publicar um pacote.
- **E** · Permissões de `admin:packages` só são necessárias quando você precisa excluir um pacote hospedado pelo GitHub Packages. O princípio de permissões mínimas deve ser seguido; nesse caso, apenas permissões de `write` são necessárias.
- **F** · O evento `on:registry_package` pode ser configurado para acionar um workflow quando um pacote for publicado, mas um workflow não precisa desse evento para publicar um pacote.

[Documentação oficial](https://docs.github.com/en/packages/learn-github-packages/publishing-a-package) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-163.md)

</details>

### 163. Em quais níveis o `if:` pode ser usado em workflows?

Selecione **2** alternativas.



**A)** Nível de Job

**B)** Nível de Step

**C)** Nível de Workflow



**D)** Nível de Ambiente

**E)** Nível de Organização

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativas corretas · A, B**

- **C** · `if:` não está presente no nível de workflow. Para acionar condicionalmente um workflow inteiro, outros métodos devem ser usados, como especificar tipos de atividade.

[Documentação oficial](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-164.md)

</details>

### 164. Como o `repository_dispatch` permite que sistemas externos ao GitHub acionem um workflow?

Selecione **3** alternativas.



**A)** O sistema externo faz uma solicitação POST para a API do GitHub para criar um evento de repository dispatch.

**B)** O workflow é acionado pela criação de um evento de repository dispatch 



**C)** A chave `on.repository_dispatch.types` do workflow corresponde ao parâmetro `event_type` no payload da solicitação, restringindo o workflow para acionar apenas em eventos externos relevantes 



**D)** O sistema externo faz uma solicitação PUT para a API do GitHub para criar um evento de repository dispatch



**E)** O workflow é acionado por uma solicitação POST para o workflow usando o seguinte endpoint `/repos/OWNER/REPO/actions/workflows/<WORKFLOW_ID>/dispatches` 



**F)** A chave `on.repository_dispatch.event_types` do workflow corresponde ao parâmetro `event_type` no payload da solicitação, restringindo o workflow para acionar apenas em eventos externos relevantes



<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativas corretas · A, B, C**

- **B** · O resultado do "Create a repository dispatch event" é um novo evento `repository_dispatch` (webhook), que o `on.repository_dispatch` escuta.
- **C** · `on.repository_dispatch.types` permite que você defina tipos de atividades personalizadas. Consulte a [documentação](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#repository_dispatch) para exemplos de como `on.repository_dispatch.types` e `event_type` se relacionam.
- **D** · O método HTTP correto para o "Create a repository dispatch event" é POST.
- **E** · Este endpoint corresponde à criação de um evento de workflow dispatch, não de um evento de repository dispatch. Além disso, a API do GitHub é onde as solicitações relacionadas ao Actions devem ser feitas—chamadas de API não podem ser feitas diretamente ao próprio workflow.
- **F** · Não existe uma chave `on.repository_dispatch.event_types`. É usada `on.repository_dispatch.types`, de forma consistente com a maneira como outros eventos usam `on.<event_name>.types` para filtrar com base na atividade.

[Documentação oficial](https://docs.github.com/en/rest/repos/repos?apiVersion=2026-03-10#create-a-repository-dispatch-event) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-165.md)

</details>

### 165. Ações JavaScript e `actions/github-script` utilizam JavaScript. Por que você deveria usar `actions/github-script` em vez de criar sua própria ação JavaScript?

Selecione **3** alternativas.



**A)** `actions/github-script` deve ser usado para scripts curtos em linha

**B)** `actions/github-script` deve ser usado quando você quiser usar um cliente pré-autenticado para interagir com a API do GitHub.

**C)** Ações JavaScript devem ser usadas quando você quiser uma ação personalizada reutilizável para ser usada em vários repositórios

**D)** Ações JavaScript devem ser usadas para scripts curtos em linha

**E)** `actions/github-script` deve ser usado quando você precisar utilizar um ambiente Node.js ajustado com várias dependências específicas



**F)** Ações JavaScript devem ser usadas quando você quiser uma solução de baixo custo para fazer chamadas à API do GitHub.



<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativas corretas · A, B, C**

- **E** · Embora você possa instalar módulos para que o `actions/github-script` use antes de chamá-lo, se várias dependências forem necessárias, isso resulta em várias etapas no fluxo de trabalho. O `actions/github-script` também não permite alterar a versão do Node.js; você está vinculado à versão que ele define.
- **F** · Ações JavaScript não têm baixo custo; elas exigem a criação de um arquivo `action.yml`, que por sua vez deve ser armazenado em sua própria pasta ou até mesmo em seu próprio repositório, dependendo da abordagem. O `actions/github-script` vem com um cliente pré-autenticado que facilita fazer chamadas à API do GitHub usando uma abordagem baseada em JavaScript.

[Documentação oficial](https://github.com/actions/github-script) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-166.md)

</details>

### 166. Hilda precisa acessar um artefato gerado por uma execução recente de workflow, mas o arquivo do workflow foi excluído desde então. Ela ainda conseguirá recuperar o artefato?



**A)** Sim, porque excluir um workflow não exclui automaticamente suas execuções e artefatos gerados



**B)** Não, porque excluir um workflow automaticamente exclui suas execuções e artefatos gerados

**C)** Sim, mas somente se ela tiver privilégios de administrador

**D)** Não, porque embora as execuções de workflow permaneçam após a exclusão de um workflow, os artefatos gerados ficam corrompidos

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**

- **A** · As execuções de workflow e seus artefatos gerados não são excluídos automaticamente quando o workflow correspondente é excluído. É necessário excluir a própria execução para remover os artefatos.

[Documentação oficial](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/remove-workflow-artifacts#artifacts-from-deleted-workflow-runs) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-167.md)

</details>

### 167. Quais chaves são necessárias ao criar um arquivo `action.yml`?

Selecione **3** alternativas.



**A)** `name`

**B)** `description`

**C)** `runs`

**D)** `author`

**E)** `inputs`

**F)** `outputs`

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativas corretas · A, B, C**



[Documentação oficial](https://docs.github.com/en/actions/reference/workflows-and-actions/metadata-syntax) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-168.md)

</details>

### 168. Manuela está configurando runners auto-hospedados para sua organização, que possui restrições rigorosas de comunicação com endereços IP. Como ela pode garantir que os runners auto-hospedados possam se comunicar com o GitHub?



**A)** Adicionar os endereços IP dos runners auto-hospedados à lista de endereços IP permitidos da organização



**B)** Adicionar o sistema operacional dos runners auto-hospedados à lista de sistemas operacionais permitidos da organização

**C)** Adicionar o arquivo `.ip-exception` ao nível superior da estrutura de diretórios do runner auto-hospedado

**D)** Migrar para runners padrão hospedados no GitHub, já que os runners auto-hospedados serão bloqueados se as listas de endereços IP permitidos estiverem habilitadas

**E)** Selecionar a caixa de seleção 'Permitir acesso de runners auto-hospedados' nas configurações de lista de endereços IP permitidos da organização

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**

- **A** · Runners auto-hospedados comunicam-se com o GitHub para realizar várias atividades, como visto na [documentação](https://docs.github.com/en/enterprise-cloud@latest/actions/reference/runners/self-hosted-runners#communication). Para permitir essa comunicação, é necessário adicionar os endereços IP dos runners auto-hospedados à lista de endereços IP permitidos

[Documentação oficial](https://docs.github.com/en/enterprise-cloud@latest/organizations/keeping-your-organization-secure/managing-security-settings-for-your-organization/managing-allowed-ip-addresses-for-your-organization#using-github-actions-with-an-ip-allow-list) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-169.md)

</details>

### 169. Observe os valores na chave `runs-on`, como vistos no job de workflow abaixo. O que é verdadeiro em relação à maneira como o job será executado?

```yaml
jobs:
    fire_emblem_deploy:
        name: "Deploy da aplicação 'Fire Emblem'"
        runs-on: [self-hosted,nes,linux]
```

**A)** O job será executado em um runner self-hosted que tenha todos os rótulos aplicados.

**B)** O job será executado em um runner self-hosted que tenha qualquer um dos rótulos aplicados.



**C)** O job ainda poderá ser executado em runners hospedados pelo GitHub, já que eles podem ter rótulos personalizados aplicados a eles.



**D)** O job será executado em um runner (self-hosted ou hospedado pelo GitHub, o que estiver disponível primeiro) com o nome `self-hosted,nes,linux`.



<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**

- **B** · Os rótulos de runners são aplicados de forma cumulativa; um workflow não será executado em um runner que tenha apenas alguns dos rótulos. Todos são necessários.
- **C** · Runners hospedados pelo GitHub não podem ter rótulos personalizados aplicados a eles. Eles devem ser referenciados com os [rótulos predefinidos](https://docs.github.com/en/enterprise-cloud@latest/actions/how-tos/write-workflows/choose-where-workflows-run/choose-the-runner-for-a-job#standard-github-hosted-runners-for-public-repositories) que lhes foram atribuídos.
- **D** · `runs-on` aponta para rótulos de runners, não para nomes.

[Documentação oficial](https://docs.github.com/en/actions/how-tos/manage-runners/self-hosted-runners/use-in-a-workflow#using-custom-labels-to-route-jobs) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-170.md)

</details>

### 170. Por que você reexecutaria um workflow em vez de gerar uma nova execução de workflow?

Selecione **3** alternativas.



**A)** Reexecutar um workflow permite reexecutar jobs de workflow que falharam, diferentemente de gerar uma nova execução, que executará todos os jobs.

**B)** Reexecutar um workflow significa que os jobs de workflow serão executados no mesmo contexto do commit SHA e da referência do git do evento original que acionou o job.

**C)** Reexecutar um workflow permite habilitar logs de depuração adicionais para os job(s) selecionados.

**D)** Reexecutar um workflow garante que `GITHUB_TRIGGERING_ACTOR` permaneça inalterado, tornando claro quem originalmente acionou o workflow.



**E)** Reexecutar um workflow garante que `GITHUB_ACTOR` seja atualizado, tornando claro quem reexecutou o workflow.



**F)** Reexecutar um workflow sobrescreve as execuções de jobs com erro, tornando as execuções mais simples.



<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativas corretas · A, B, C**

- **D** · De acordo com a [documentação](https://docs.github.com/en/actions/reference/workflows-and-actions/contexts#github-context), o valor de `GITHUB_TRIGGERING_ACTOR` é atualizado com base em quem reexecutou o workflow.
- **E** · De acordo com a [documentação](https://docs.github.com/en/actions/reference/workflows-and-actions/contexts#github-context), o valor de `GITHUB_ACTOR` corresponde a quem originalmente acionou o workflow; ele não muda ao reexecutar um workflow.
- **F** · Jobs com erro permanecem quando um job é reexecutado. Usando a interface gráfica, é fácil alternar entre a execução original do job e as reexecuções subsequentes.

[Documentação oficial](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/re-run-workflows-and-jobs) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-171.md)

</details>

### 171. A organização de Ingrid possui um subconjunto de runners Linux auto-hospedados que devem ser usados apenas por determinados repositórios. Qual é a melhor abordagem para ela impor esse comportamento?



**A)** Criar um novo grupo de runners, adicionar os runners ao grupo e então selecionar quais repositórios terão acesso ao grupo nas configurações do grupo.

**B)** Criar um novo rótulo de runner, adicionar os rótulos aos runners e então selecionar quais repositórios terão acesso ao rótulo nas configurações do rótulo.

**C)** Criar um novo rótulo de runner, adicionar os rótulos aos runners e garantir que todos os workflows nos repositórios tenham esse rótulo incluído no campo `runs-on`.



**D)** Criar um novo grupo de runners, selecionar "Linux" como o sistema operacional e usar padrões glob para definir quais repositórios terão acesso nas configurações do grupo.

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**

- **C** · Rótulos não limitam o acesso a runners. Apenas adicionar um rótulo não funcionará; adicionar rótulos ao `runs-on` pode potencialmente afetar o workflow correspondente ao tentar encontrar um runner para executar.

[Documentação oficial](https://docs.github.com/en/actions/how-tos/manage-runners/self-hosted-runners/manage-access#changing-which-repositories-can-access-a-runner-group) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-172.md)

</details>

### 172. Uma organização possui vários repositórios que compartilham um ambiente especializado de Node.js hospedado em uma rede privada. O próximo objetivo da organização envolve a configuração de um software de bloqueio de nós dentro dessa rede. Qual das seguintes opções atenderia melhor às necessidades da organização em relação à execução de workflows?



**A)** Self-hosted runners configurados no nível da organização

**B)** Um self-hosted runner por repositório, configurado no nível do repositório



**C)** GitHub-hosted runners, com todos os workflows utilizando `actions/setup-node`



**D)** GitHub-hosted runners configurados no nível da organização



**E)** GitHub-hosted runners, usando `runs-on: [node<version>]` (`<version>` sendo a versão desejada do Node) em todos os workflows.



<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**

- **B** · Isso seria duplicado e complexo de gerenciar. Os repositórios podem referenciar o mesmo runner no nível da organização, que é a abordagem correta nesta situação.
- **C** · GitHub-hosted runners são [efêmeros](https://docs.github.com/en/actions/concepts/runners/github-hosted-runners#overview-of-github-hosted-runners), o que significa que uma nova instância do runner é configurada para cada execução de workflow. Isso não funcionaria bem com um software de bloqueio de nós, que permite que o software seja executado apenas em um dispositivo/VM específico. Além disso, embora os GitHub-hosted runners possam ser configurados para acessar redes privadas, isso não é uma funcionalidade padrão.
- **D** · GitHub-hosted runners não podem ser configurados dessa forma.
- **E** · `[node<version>]` não aponta para nenhum GitHub-hosted runner.

[Documentação oficial](https://docs.github.com/en/actions/concepts/runners/self-hosted-runners) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-173.md)

</details>

### 173. O seguinte workflow chama um workflow reutilizável em um de seus jobs. O workflow reutilizável possui `permissions` definidas no nível do workflow, conforme mostrado abaixo. Qual será o resultado de chamar o workflow reutilizável?

```yaml
# workflow chamador
on:
    issues:
        types: [opened]
    
    permissions:
        contents: write

    jobs:
        issue_creator:
            permissions:
                contents: read
            uses: ./.github/workflows/issue-creator.yml

# workflow reutilizável (issue-creator.yml)
on:
    workflow_call:

    permissions:
        contents: write

    jobs:
        create_issue:
            runs-on: ubuntu-latest
            steps: 
                env: GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}    
                - run: gh issue create --title "Issue report" --body "Hello!" --repo $GITHUB_REPOSITORY

```

**A)** O workflow reutilizável retornará um erro, pois o job que o chamou possui apenas permissões de `contents:read`



**B)** O workflow reutilizável criará um issue no repositório com o título `"Issue Report"`



**C)** O workflow reutilizável não será chamado, pois workflows reutilizáveis devem estar em uma subpasta de `.github/workflows`



**D)** Tanto o workflow chamador quanto o workflow reutilizável não serão chamados, porque `issues` não é um gatilho válido para GitHub Actions.



<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**

- **A** · Nesse cenário, o workflow chamador é acionado, mas seu job não será executado. Em vez disso, será gerado um erro dizendo que o arquivo de workflow chamador não é válido, pois o workflow reutilizável está solicitando permissões `contents: write`, mas tem apenas permissões `contents: read`.
- **B** · Isso ocorreria se o job `issue_creator` tivesse permissões de `contents:write`, que seriam herdadas pelo workflow reutilizável.
- **C** · Todos os workflows devem estar localizados no diretório `.github/workflows`.
- **D** · `issues` é um evento padrão de gatilho, conforme visto na [documentação](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#issues)

[Documentação oficial](https://docs.github.com/en/actions/how-tos/reuse-automations/reuse-workflows) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-174.md)

</details>

### 174. Catherine escreve o seguinte trabalho de workflow abaixo. Qual será o resultado do trabalho?

```yaml
jobs:
  doc-generate:
    name: "Generate Scaffold Doc"
    runs-on: ubuntu-latest
    steps:
      
      - name: Setup Python 3.13 
        uses: actions/setup-python@v6
        with:
          python-version: '3.13' 

      - name: Grant Execute Permission to Scaffolding Python Script
        run: chmod +x ./scripts/scaffold-doc.py

      - name: Execute Scaffolding Python Script
        run: python ./scripts/scaffold-doc.py
```

**A)** O script Python não será executado, porque `actions/checkout` não está incluído no workflow.



**B)** O script Python será executado com sucesso, porque o comando `chmod` concede permissão de execução ao script.



**C)** O script Python não será executado, porque `runs-on` não tem um valor de `python`.

**D)** O script Python não será executado, porque `actions/python-setup` não é a ação correta para configurar o Python.



<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**

- **A** · `actions/checkout` é necessário para fazer o checkout do código do repositório no sistema de arquivos do runner. Se não for usado, o script Python não será encontrado e, portanto, não será executado.
- **B** · Isso seria verdade se `actions/checkout` fosse usado.
- **D** · A maioria das ações oficiais que configuram linguagens de programação usa a estrutura `actions/setup-<language>`.

[Documentação oficial](https://github.com/actions/checkout) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-175.md)

</details>

### 175. Judith tem um fluxo de trabalho que deve ser acionado sempre que um commit for feito no repositório. O repositório nem sempre é tão ativo, então Judith deseja que o fluxo de trabalho seja executado programaticamente uma vez por semana como uma medida de segurança. Qual combinação de eventos ela deve usar para garantir esse comportamento?



**A)** `push` e `schedule`

**B)** `pull_request` (com `types:[closed]`) e `schedule`



**C)** `push` e `workflow_dispatch`



**D)** `push` e `weekly`



**E)** Isso não é possível: `schedule` não pode ser combinado com outros eventos

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**

- **B** · Pull requests podem ser fechados sem serem mesclados, e commits podem ser feitos em um repositório sem um pull request.
- **C** · A palavra "programmaticamente" na pergunta significa que o fluxo de trabalho deve ser acionado de forma não manual. Ter usuários acionando manualmente um fluxo de trabalho toda semana não é confiável—isso pode e deve ser automatizado via `schedule`.
- **D** · `weekly` não é um evento válido. Use `schedule` com a sintaxe `cron` para configurar o fluxo de trabalho para ser executado semanalmente.

[Documentação oficial](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-176.md)

</details>

### 176. Seu fluxo de trabalho deve iniciar às 00:00 AM toda segunda e sexta-feira. Qual dos trechos a seguir corresponde a esse comportamento?



**A)** ```yaml

on:
  schedule:
    - cron: '0 0 * * 1,5'
```

**B)** ```yaml

on:
  schedule:
    - cron: '0 12 * * Mon,Fri'
```

**C)** ```yaml

on:
  workflow_schedule:
    - cron: '0 0 * * 1,5'
```

**D)** ```yaml

on:
  workflow_schedule:
    - cron: '1,5 * * 0 0'
```

**E)** ```yaml

on:
  workflow_call:
    - days: [Mon,Fri]
    - times: [00]
```

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**

- **A** · A sintaxe `cron` tem seus itens definidos em ordem de magnitude crescente, com a exceção de que o item "dia(s) da semana" é o último item. Consulte a [documentação](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/crontab.html#tag_20_25_07) para mais informações e exemplos.
- **B** · O item "dia(s) da semana" deve estar no formato numérico. Além disso, os itens "minuto" e "hora" apontam para 12:00 PM, não 00:00 AM.

[Documentação oficial](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#schedule) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-177.md)

</details>

### 177. Você precisa garantir que seu ambiente `prod` exija aprovações manuais antes que os deploys possam prosseguir. Das opções a seguir, quais são verdadeiras sobre como isso é configurado?

Selecione **2** alternativas.



**A)** Se você listar revisores obrigatórios, apenas um deles precisa aprovar para continuar com o deployment.

**B)** Você pode impedir auto-revisões no caso de a pessoa que deseja fazer o deploy também ser um revisor obrigatório.

**C)** Se você listar revisores obrigatórios, todos eles precisam aprovar para continuar com o deployment.



**D)** Você não pode evitar auto-revisões, mas pode configurar alertas para ver quem disparou o deployment.

**E)** Apenas usuários individuais podem ser atribuídos como revisores obrigatórios, não equipes.



**F)** Revisores obrigatórios precisam de acesso pelo menos de `write` ao repositório para aprovar.



<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativas corretas · A, B**

- **C** · Surpreendentemente, apenas um dos revisores obrigatórios precisa aprovar o job do workflow. Para aplicar esse comportamento, você precisaria criar uma regra de proteção de deployment personalizada via um GitHub App.
- **E** · Tanto usuários individuais quanto equipes podem ser atribuídos como revisores obrigatórios.
- **F** · Revisores obrigatórios precisam de acesso pelo menos de `read`.

[Documentação oficial](https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments#required-reviewers) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-178.md)

</details>

### 178. Você está considerando uma ação do Marketplace para utilizar em seu workflow. Quais são alguns aspectos que você pode observar que indicam que a ação é confiável?

Selecione **2** alternativas.



**A)** Um selo de 'Verified Creator' na página do Marketplace da ação

**B)** O README é detalhado, definindo o propósito da ação e como ela funciona

**C)** O `action.yml` é muito breve

**D)** A quantidade de estrelas é baixa na página do Marketplace da ação

**E)** O código-fonte da ação não foi atualizado há muito tempo, indicando que o desenvolvimento dessa ação foi concluído



<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativas corretas · A, B**

- **E** · Se o repositório contendo a ação não foi atualizado há muito tempo, dependências e similares podem estar desatualizados, apresentando potenciais riscos de segurança.

[Documentação oficial](https://docs.github.com/en/actions/reference/security/secure-use#using-third-party-actions) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/actions/question-179.md)

</details>

