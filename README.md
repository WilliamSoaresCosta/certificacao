# Simulados GitHub

Escolha a prova, responda às questões e abra **Clique aqui para ver a resposta** para conferir a alternativa e a explicação. Cada questão tem uma resposta correta.

- [GH-200 · GitHub Actions](#gh-200--github-actions) · 20 questões
- [GH-300 · GitHub Copilot](#gh-300--github-copilot) · 20 questões

## Banco GHCertified em português

**216 questões adicionais** com gabarito clicável.

- [GH-200 · GitHub Actions · questões 1 a 45](ghcertified-gh-200-1.md)
- [GH-200 · GitHub Actions · questões 46 a 90](ghcertified-gh-200-2.md)
- [GH-200 · GitHub Actions · questões 91 a 135](ghcertified-gh-200-3.md)
- [GH-200 · GitHub Actions · questões 136 a 178](ghcertified-gh-200-4.md)
- [GH-300 · GitHub Copilot · questões 1 a 38](ghcertified-gh-300-1.md)

## Simulados do ElmentorProgram

[Abrir índice de testes e revisões GH-300](elmentor-gh-300.md).

## Bancos complementares

- [GHCertified](https://ghcertified.com/) · simulados de Actions e Copilot. [Banco em português](https://github.com/v-fidelusaleksander/ghcertified/tree/main/questions/pt).
- [ElmentorProgram · GH-300](https://github.com/ElmentorProgram/gh-300/tree/main/source/docs/practice) · questões de prática de Copilot, com material detalhado para revisão.
- [Guia oficial GH-200](https://learn.microsoft.com/pt-br/credentials/certifications/resources/study-guides/gh-200) e [Guia oficial GH-300](https://learn.microsoft.com/pt-br/credentials/certifications/resources/study-guides/gh-300).

## GH-200 · GitHub Actions

### 1. Qual evento oferece um botão para iniciar o workflow manualmente?

- A) workflow_dispatch
- B) schedule
- C) workflow_call
- D) repository_dispatch

<details>
<summary>Clique aqui para ver a resposta</summary>

**A · workflow_dispatch**

Esse evento também permite declarar entradas para a execução manual.

</details>

### 2. Qual chave faz um job depender de outro?

- A) needs
- B) requires
- C) depends_on
- D) steps

<details>
<summary>Clique aqui para ver a resposta</summary>

**A · needs**

O job dependente também pode ler outputs pelo contexto needs.

</details>

### 3. Onde escrever um valor para expô-lo como output de um step?

- A) GITHUB_OUTPUT
- B) GITHUB_ENV
- C) GITHUB_PATH
- D) GITHUB_STEP_SUMMARY

<details>
<summary>Clique aqui para ver a resposta</summary>

**A · GITHUB_OUTPUT**

Dê um id ao step para referenciar seus outputs.

</details>

### 4. Qual recurso guarda um relatório para download após a execução?

- A) Cache
- B) Variável de ambiente
- C) Secret
- D) Artefato

<details>
<summary>Clique aqui para ver a resposta</summary>

**D · Artefato**

Artefatos preservam arquivos produzidos pelo workflow.

</details>

### 5. Qual opção limita quantas variantes da matriz executam simultaneamente?

- A) fail-fast
- B) include
- C) exclude
- D) max-parallel

<details>
<summary>Clique aqui para ver a resposta</summary>

**D · max-parallel**

O limite controla paralelismo da matriz.

</details>

### 6. Como chamar um reusable workflow?

- A) Com run no nível do step
- B) Com services no job
- C) Com env no workflow
- D) Com uses no nível do job

<details>
<summary>Clique aqui para ver a resposta</summary>

**D · Com uses no nível do job**

O workflow chamado declara workflow_call e pode conter vários jobs.

</details>

### 7. Como agrupar steps reutilizáveis atrás de um único uses dentro de steps?

- A) Starter workflow
- B) Environment
- C) Composite action
- D) Runner group

<details>
<summary>Clique aqui para ver a resposta</summary>

**C · Composite action**

A ação composta é definida em action.yml ou action.yaml.

</details>

### 8. Qual configuração controla quais repositórios podem usar um conjunto de runners internos?

- A) Permissão contents
- B) Retenção de logs
- C) Política do runner group
- D) Filtro paths

<details>
<summary>Clique aqui para ver a resposta</summary>

**C · Política do runner group**

O grupo define acesso. Os labels selecionam runners compatíveis.

</details>

### 9. Qual medida fixa uma action externa a um commit revisado?

- A) Usar @latest
- B) Usar o título da release
- C) Referenciar o SHA completo
- D) Usar @main

<details>
<summary>Clique aqui para ver a resposta</summary>

**C · Referenciar o SHA completo**

O SHA completo identifica o commit específico.

</details>

### 10. Qual permissão permite ao job solicitar um token OIDC?

- A) actions: read
- B) id-token: write
- C) contents: write
- D) packages: read

<details>
<summary>Clique aqui para ver a resposta</summary>

**B · id-token: write**

A confiança e as permissões no provedor cloud são configuradas à parte.

</details>

### 11. Como publicar um relatório após sucesso ou falha, pulando a publicação quando a execução for cancelada?

- A) if: ${{ always() }}
- B) if: ${{ !cancelled() }}
- C) if: ${{ success() }}
- D) if: ${{ failure() }}

<details>
<summary>Clique aqui para ver a resposta</summary>

**B · if: ${{ !cancelled() }}**

A condição explícita cobre sucesso e falha sem executar após cancelamento.

</details>

### 12. Onde configurar revisores obrigatórios para um deploy, quando o recurso estiver disponível?

- A) Inputs do workflow_call
- B) Proteções do environment
- C) Cache do workflow
- D) Matriz do job

<details>
<summary>Clique aqui para ver a resposta</summary>

**B · Proteções do environment**

O job deve referenciar o environment protegido.

</details>

### 13. No evento pull_request, branches filtra qual branch?

- A) A de destino do PR
- B) A de origem do PR
- C) A do último push
- D) A do runner

<details>
<summary>Clique aqui para ver a resposta</summary>

**A · A de destino do PR**

Para CI de PRs destinados à main, filtre pela main.

</details>

### 14. O que usar para reutilizar dependências baixadas entre execuções?

- A) Cache com chave que considera o lockfile
- B) Output de job
- C) Environment
- D) GITHUB_STEP_SUMMARY

<details>
<summary>Clique aqui para ver a resposta</summary>

**A · Cache com chave que considera o lockfile**

Quando as dependências mudam, o hash do lockfile muda a chave.

</details>

### 15. Qual contexto mantém inputs booleanos em workflow_dispatch?

- A) inputs
- B) github.event.inputs
- C) vars
- D) runner

<details>
<summary>Clique aqui para ver a resposta</summary>

**A · inputs**

github.event.inputs representa esses valores como strings.

</details>

### 16. Para que serve GITHUB_STEP_SUMMARY?

- A) Expor outputs para outro job
- B) Salvar segredos
- C) Alterar o PATH
- D) Exibir um resumo Markdown na execução

<details>
<summary>Clique aqui para ver a resposta</summary>

**D · Exibir um resumo Markdown na execução**

Use o resumo para apresentar resultados e links.

</details>

### 17. Qual configuração mantém as outras variantes rodando quando uma variante da matriz falha?

- A) max-parallel: 1
- B) cancel-in-progress: true
- C) continue-on-error no workflow
- D) strategy.fail-fast: false

<details>
<summary>Clique aqui para ver a resposta</summary>

**D · strategy.fail-fast: false**

Desabilitar fail-fast evita cancelar as demais variantes devido a uma falha na matriz.

</details>

### 18. Como impedir que um reusable workflow eleve as permissões delegadas pelo chamador?

- A) Usar secrets: inherit
- B) Ocultar os logs
- C) Criar um novo runner
- D) Conceder no chamador somente as permissões necessárias

<details>
<summary>Clique aqui para ver a resposta</summary>

**D · Conceder no chamador somente as permissões necessárias**

O workflow chamado pode manter ou reduzir as permissões concedidas pelo chamador.

</details>

### 19. Qual mecanismo limita a execução simultânea de dois workflows de deploy para o mesmo ambiente?

- A) Retenção de artefatos
- B) Um rótulo no commit
- C) Concurrency com um grupo comum
- D) Matriz com dois ambientes

<details>
<summary>Clique aqui para ver a resposta</summary>

**C · Concurrency com um grupo comum**

Os workflows que compartilham o grupo ficam sujeitos ao mesmo controle de concorrência.

</details>

### 20. Como rerodar apenas uma combinação que falhou em uma matriz?

- A) Trocar a branch padrão
- B) Apagar o cache
- C) Reexecutar o job específico na aba Actions
- D) Criar um commit vazio

<details>
<summary>Clique aqui para ver a resposta</summary>

**C · Reexecutar o job específico na aba Actions**

Cada combinação aparece como um job na execução.

</details>

## GH-300 · GitHub Copilot

### 1. Qual recurso sugere código enquanto você digita no editor?

- A) Sugestões inline
- B) Resumo de PR
- C) Code review
- D) Audit log

<details>
<summary>Clique aqui para ver a resposta</summary>

**A · Sugestões inline**

As sugestões inline aparecem no editor e podem ser aceitas ou ignoradas.

</details>

### 2. Qual recurso é adequado para explicar um YAML sem solicitar alterações?

- A) Copilot Chat com o YAML e uma pergunta específica
- B) Agente com tarefa de reescrita
- C) Resumo de PR sem o YAML
- D) Política de organização

<details>
<summary>Clique aqui para ver a resposta</summary>

**A · Copilot Chat com o YAML e uma pergunta específica**

Peça uma explicação e inclua o trecho relevante.

</details>

### 3. Qual arquivo pode registrar convenções gerais do repositório para experiências compatíveis do Copilot?

- A) .github/copilot-instructions.md
- B) .github/CODEOWNERS
- C) package-lock.json
- D) .github/dependabot.yml

<details>
<summary>Clique aqui para ver a resposta</summary>

**A · .github/copilot-instructions.md**

Use instruções para indicar padrões, comandos de teste e convenções do projeto.

</details>

### 4. Você fornece dois exemplos de entrada e saída no prompt. Que técnica está usando?

- A) Zero-shot
- B) Exclusão de conteúdo
- C) Revisão de código
- D) Few-shot

<details>
<summary>Clique aqui para ver a resposta</summary>

**D · Few-shot**

Few-shot usa exemplos explícitos para orientar a resposta.

</details>

### 5. Qual prompt facilita gerar testes verificáveis?

- A) Faça testes bons
- B) Aumente tudo
- C) Gere qualquer teste que compile
- D) Use health.spec.ts como referência e cubra timeout e sucesso com Jest

<details>
<summary>Clique aqui para ver a resposta</summary>

**D · Use health.spec.ts como referência e cubra timeout e sucesso com Jest**

O arquivo de referência e os cenários reduzem ambiguidade.

</details>

### 6. O Copilot sugeriu uma API que o compilador desconhece. O que fazer?

- A) Ignorar a checagem de tipos
- B) Aceitar se o método parecer plausível
- C) Mudar a versão aleatoriamente
- D) Conferir os tipos e a documentação da versão instalada

<details>
<summary>Clique aqui para ver a resposta</summary>

**D · Conferir os tipos e a documentação da versão instalada**

Valide a sugestão contra a API disponível no projeto.

</details>

### 7. A tarefa está numa issue e você quer uma implementação para revisar em PR. Qual recurso é adequado?

- A) Resumo de PR
- B) Filtros de conteúdo
- C) Agente de código na nuvem
- D) Sugestão inline

<details>
<summary>Clique aqui para ver a resposta</summary>

**C · Agente de código na nuvem**

Descreva o escopo, os critérios de aceite e os comandos de validação.

</details>

### 8. O Copilot comentou no PR e a branch exige aprovação humana. O que fazer?

- A) Fazer merge assim que a análise terminar
- B) Trocar a aprovação por um resumo
- C) Avaliar os comentários e obter a aprovação humana exigida
- D) Considerar um comentário como aprovação

<details>
<summary>Clique aqui para ver a resposta</summary>

**C · Avaliar os comentários e obter a aprovação humana exigida**

Os comentários auxiliam a revisão e o fluxo da equipe continua exigindo a aprovação prevista.

</details>

### 9. Uma conversa longa passou a misturar dois serviços. Como refazer o pedido?

- A) Anexar os dois sistemas completos
- B) Pedir só que o modelo seja preciso
- C) Abrir um chat novo e fornecer o contexto do serviço atual
- D) Repetir o mesmo pedido sem contexto

<details>
<summary>Clique aqui para ver a resposta</summary>

**C · Abrir um chat novo e fornecer o contexto do serviço atual**

Uma conversa nova reduz a influência do histórico irrelevante.

</details>

### 10. Antes de depender de uma exclusão de conteúdo, o que conferir?

- A) Se o repositório tem cache
- B) Se o recurso e a superfície usados respeitam essa configuração
- C) Se a branch usa squash merge
- D) Se a pipeline usa matrix

<details>
<summary>Clique aqui para ver a resposta</summary>

**B · Se o recurso e a superfície usados respeitam essa configuração**

O suporte pode variar conforme a experiência do Copilot.

</details>

### 11. Qual controle deve ser investigado para reduzir sugestões que correspondam a código público?

- A) Configuração de checkout
- B) Política de correspondências com código público
- C) Regra de retenção do Actions
- D) Regra de proteção de environment

<details>
<summary>Clique aqui para ver a resposta</summary>

**B · Política de correspondências com código público**

A política atua sobre as correspondências detectadas.

</details>

### 12. O recurso funciona na conta pessoal, mas está indisponível na empresa. O que verificar?

- A) Nome da branch
- B) Plano, superfície e políticas efetivas
- C) Linguagem do README
- D) Data do último commit

<details>
<summary>Clique aqui para ver a resposta</summary>

**B · Plano, superfície e políticas efetivas**

Disponibilidade e políticas corporativas podem mudar a experiência.

</details>

### 13. Que evidência ajuda o administrador a investigar uma mudança de configuração registrada?

- A) Audit log aplicável
- B) Saída do último npm test
- C) Cache de dependências
- D) Resumo de um PR aleatório

<details>
<summary>Clique aqui para ver a resposta</summary>

**A · Audit log aplicável**

Procure o evento administrativo pertinente no escopo em que a alteração ocorreu.

</details>

### 14. Qual é o melhor substituto para um token real em um exemplo enviado ao chat?

- A) Um marcador como EXAMPLE_TOKEN
- B) O token de produção
- C) Um token real de outra equipe
- D) A chave privada abreviada

<details>
<summary>Clique aqui para ver a resposta</summary>

**A · Um marcador como EXAMPLE_TOKEN**

Um marcador preserva o formato do cenário sem expor a credencial.

</details>

### 15. O teste gerado só verifica que o retorno existe. O requisito pede erro para input inválido. Qual melhoria atende ao requisito?

- A) Usar input inválido e verificar o erro esperado
- B) Rodar o mesmo teste mais vezes
- C) Trocar o nome do teste
- D) Verificar somente que compila

<details>
<summary>Clique aqui para ver a resposta</summary>

**A · Usar input inválido e verificar o erro esperado**

A asserção deve representar o comportamento que o requisito descreve.

</details>

### 16. Qual pedido favorece um diff fácil de revisar?

- A) Refatore tudo que puder
- B) Melhore o projeto em geral
- C) Troque as dependências por alternativas
- D) Limite a mudança à validação de entrada e informe os testes executados

<details>
<summary>Clique aqui para ver a resposta</summary>

**D · Limite a mudança à validação de entrada e informe os testes executados**

Um escopo verificável reduz alterações fora da tarefa.

</details>

### 17. O Copilot gerou uma explicação sobre um job ignorado. Como confirmar a causa?

- A) Aceitar a explicação se estiver bem escrita
- B) Contar quantas vezes a IA repete a resposta
- C) Conferir somente o nome do job
- D) Comparar o YAML, o evento e os resultados dos jobs dependentes

<details>
<summary>Clique aqui para ver a resposta</summary>

**D · Comparar o YAML, o evento e os resultados dos jobs dependentes**

Dados da execução ajudam a validar a explicação.

</details>

### 18. Qual prática reduz o risco de aceitar uma sugestão incorreta para código de produção?

- A) Aceitar todo o bloco por padrão
- B) Validar apenas a indentação
- C) Pedir ao modelo uma declaração de certeza
- D) Revisar o diff e executar testes relevantes

<details>
<summary>Clique aqui para ver a resposta</summary>

**D · Revisar o diff e executar testes relevantes**

A validação combina revisão humana e evidência executável.

</details>

### 19. Para que serve incluir critérios de aceite numa tarefa para o agente?

- A) Forçar um modelo específico
- B) Substituir as convenções do repositório
- C) Definir como verificar que a implementação atende ao pedido
- D) Tornar desnecessária qualquer revisão

<details>
<summary>Clique aqui para ver a resposta</summary>

**C · Definir como verificar que a implementação atende ao pedido**

Critérios ajudam tanto na execução quanto na revisão do PR.

</details>

### 20. O que é prompting zero-shot?

- A) Limpar as permissões do agente
- B) Executar sem um editor
- C) Pedir uma tarefa sem demonstrar exemplos de entrada e saída
- D) Fornecer dois exemplos completos

<details>
<summary>Clique aqui para ver a resposta</summary>

**C · Pedir uma tarefa sem demonstrar exemplos de entrada e saída**

O pedido ainda pode incluir contexto e requisitos.

</details>


