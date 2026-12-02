# GH-300 · GitHub Copilot · Questões 1 a 38

[Voltar ao índice](README.md)

Questões e gabaritos do [GHCertified e seus colaboradores](https://github.com/v-fidelusaleksander/ghcertified), disponibilizados sob a [GPL-3.0](LICENSE-GHCERTIFIED.txt). Adaptado em 2 de dezembro de 2026 para exibir o gabarito ao clicar. O gabarito segue a fonte comunitária.

### 1. O GitHub Copilot é gratuito para todos utilizarem?



**A)** Não  

**B)** Sim  

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · B**



[Documentação oficial](https://github.com/features/copilot/plans) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/copilot/question-001.md)

</details>

### 2. Qual opção abaixo NÃO é uma forma possível de conceder acesso ao Copilot para membros de uma organização?



**A)** Como membro de uma Organização, você pode habilitar o Copilot diretamente nas configurações da sua conta.

**B)** Através das configurações da sua Enterprise, habilite o GitHub Copilot para organizações selecionadas ou todas as organizações.

**C)** Através das configurações da sua Organização, habilite o GitHub Copilot para equipes ou usuários específicos, ou para toda a organização.

**D)** Você pode usar a REST API do GitHub para conceder acesso ao GitHub Copilot para equipes ou usuários específicos da sua organização.

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-for-organization/manage-access/grant-access) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/copilot/question-002.md)

</details>

### 3. Quais IDEs não são compatíveis com o GitHub Copilot?

Selecione **3** alternativas.



**A)** NetBeans

**B)** BlueJ

**C)** Code::Blocks

**D)** Visual Studio Code

**E)** Eclipse

**F)** Xcode

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativas corretas · A, B, C**



[Documentação oficial](https://docs.github.com/en/copilot/how-tos/get-code-suggestions/get-ide-code-suggestions) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/copilot/question-003.md)

</details>

### 4. Qual comando instala o GitHub Copilot CLI?



**A)** `npm install -g @github/copilot`

**B)** `gh install -g github/copilot-cli`

**C)** `npm install -g gh-copilot`

**D)** `gh extension install github/gh-copilot`

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/copilot/how-tos/copilot-cli/set-up-copilot-cli/install-copilot-cli) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/copilot/question-004.md)

</details>

### 5. Quais são alguns dos princípios da Engenharia de Prompts?

Selecione **3** alternativas.



**A)** Foque em uma única tarefa bem definida

**B)** Certifique-se de que as instruções sejam detalhadas e explícitas

**C)** Forneça um contexto rico para a IA

**D)** Escreva instruções longas e complexas



<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativas corretas · A, B, C**

- **D** · Se você quiser que o Copilot complete uma tarefa complexa ou grande, divida a tarefa em múltiplas tarefas simples e pequenas.

[Documentação oficial](https://docs.github.com/en/copilot/concepts/prompting/prompt-engineering) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/copilot/question-005.md)

</details>

### 6. Como você pode excluir arquivos específicos do GitHub Copilot?



**A)** Editando o arquivo .gitignore  



**B)** Navegando para as configurações do repositório no GitHub e adicionando os caminhos a serem excluídos  

**C)** Configurando exclusões no arquivo de configuração do Copilot  

**D)** Usando um comando no terminal  

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · B**

- **A** · .gitignore é usado para excluir o arquivo do git, não do copilot

[Documentação oficial](https://docs.github.com/en/copilot/how-tos/configure-content-exclusion/exclude-content-from-copilot) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/copilot/question-006.md)

</details>

### 7. Qual é a verdade sobre as exclusões de conteúdo do Copilot?

Selecione **2** alternativas.



**A)** Exclusões de contexto podem ser configuradas no nível do repositório e da organização

**B)** Copilot oferece diferentes planos com considerações de privacidade

**C)** Copilot ignora completamente os arquivos excluídos



**D)** As exclusões de conteúdo não afetam a conclusão de código

**E)** As exclusões de conteúdo são aplicadas instantaneamente



<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativas corretas · A, B**

- **C** · Copilot pode usar informações de um arquivo excluído se as informações forem fornecidas pelo IDE.
- **E** · Após adicionar ou alterar exclusões de conteúdo, pode levar até 30 minutos para entrar em vigor

[Documentação oficial](https://docs.github.com/en/copilot/how-tos/configure-content-exclusion/exclude-content-from-copilot) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/copilot/question-007.md)

</details>

### 8. Qual das opções a seguir descreve o arquivo de configuração do Editor do GitHub Copilot?



**A)** Um arquivo JSON com configurações de segurança

**B)** Um arquivo Markdown com instruções em linguagem natural para personalizar respostas do Copilot Chat

**C)** Um arquivo YAML com instruções de build

**D)** Um arquivo XML com configurações de deploy

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · B**



[Documentação oficial](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/add-custom-instructions/add-repository-instructions) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/copilot/question-008.md)

</details>

### 9. Qual das seguintes opções descreve como usar a API de Produtividade do GitHub Copilot?



**A)** Para coletar logs de auditoria

**B)** Para excluir arquivos específicos

**C)** Para coletar métricas de uso dos membros da organização

**D)** Para atualizar o Copilot automaticamente

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · C**



[Documentação oficial](https://docs.github.com/en/copilot/tutorials/roll-out-at-scale/assign-licenses/track-usage-and-adoption) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/copilot/question-009.md)

</details>

### 10. Qual das seguintes opções integra o GitHub Copilot Chat com ferramentas externas?



**A)** GitHub Copilot Extensions

**B)** GitHub Copilot Marketplace

**C)** GitHub Copilot Integrations

**D)** GitHub Copilot Open

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/enterprise-cloud@latest/copilot/concepts/context/mcp) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/copilot/question-010.md)

</details>

### 11. Como você pode fornecer contexto ao GitHub Copilot para gerar respostas personalizadas para o seu repositório?



**A)** Criando um arquivo chamado `.github/copilot-instructions.md` no repositório

**B)** Enviando um e-mail para o suporte do GitHub com os detalhes do seu projeto

**C)** Modificando o arquivo `.gitconfig` para incluir instruções personalizadas



**D)** Criando uma issue no GitHub chamada `copilot-instructions` no repositório com o contexto necessário



<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**

- **C** · Modificar o arquivo `.gitconfig` não fornece instruções personalizadas ao GitHub Copilot.
- **D** · Criar uma issue no GitHub não fornece instruções personalizadas ao GitHub Copilot.

[Documentação oficial](https://docs.github.com/en/enterprise-cloud@latest/copilot/how-tos/copilot-on-github/customize-copilot/add-custom-instructions/add-repository-instructions) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/copilot/question-011.md)

</details>

### 12. O GitHub Copilot pode usar informações semânticas de um arquivo que está ignorado pelas exclusões de conteúdo do GitHub Copilot?



**A)** Sim, se as informações forem fornecidas indiretamente pelo IDE.

**B)** Não, ele ignorará todas as informações de arquivos excluídos.



<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**

- **B** · É possível que o Copilot utilize informações semânticas de um arquivo excluído se essas informações forem fornecidas indiretamente pelo IDE. Exemplos de tal conteúdo incluem informações de tipo e definições exibidas ao passar o mouse sobre símbolos usados no código, bem como propriedades gerais do projeto, como informações de configuração de build.

[Documentação oficial](https://docs.github.com/en/copilot/managing-copilot/configuring-and-auditing-content-exclusion/excluding-content-from-github-copilot#limitations-of-content-exclusions) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/copilot/question-012.md)

</details>

### 13. O que acontece quando você exclui conteúdo do GitHub Copilot?

Selecione **2** alternativas.



**A)** O preenchimento de código não estará disponível nos arquivos afetados.

**B)** O conteúdo nos arquivos afetados não influenciará as sugestões de preenchimento de código em outros arquivos.

**C)** O conteúdo nos arquivos afetados continuará a influenciar as respostas do GitHub Copilot Chat.

**D)** O preenchimento de código não será afetado nos arquivos afetados.

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativas corretas · A, B**



[Documentação oficial](https://docs.github.com/en/copilot/managing-copilot/configuring-and-auditing-content-exclusion/excluding-content-from-github-copilot#about-content-exclusions-for-copilot) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/copilot/question-013.md)

</details>

### 14. Qual é a maneira mais fácil de começar a usar o GitHub Copilot?



**A)** Solicitar acesso ao suporte do GitHub e esperar pela aprovação antes de usar o GitHub Copilot.

**B)** Usar o site do Copilot e colar seu código ao pedir sugestões.

**C)** Instalar a extensão do Copilot no ambiente de sua preferência, como o Visual Studio Code.

**D)** Criar um novo repositório público no GitHub e habilitar o Copilot para analisar seu código e fornecer sugestões.

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · C**



[Documentação oficial](https://docs.github.com/en/copilot/get-started/quickstart) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/copilot/question-014.md)

</details>

### 15. O que o GitHub Copilot analisa para oferecer sugestões relevantes enquanto você desenvolve um novo código?



**A)** Analisa o contexto em todos os arquivos dentro do repositório.

**B)** Analisa o contexto no arquivo atual e em arquivos relacionados.

**C)** Analisa apenas o contexto dentro do arquivo atual.

**D)** Analisa apenas o contexto dentro da linha de código atual.

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · B**



[Documentação oficial](https://docs.github.com/en/copilot/using-github-copilot/best-practices-for-using-github-copilot#guide-copilot-towards-helpful-outputs) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/copilot/question-015.md)

</details>

### 16. Qual das opções a seguir descreve melhor o GitHub Copilot?



**A)** Um assistente de codificação com IA que ajuda os desenvolvedores sugerindo código e completando trechos de código.

**B)** Um sistema de controle de versão que rastreia e gerencia mudanças em uma base de código.

**C)** Um editor de código que fornece recursos de depuração e verificação de erros.

**D)** Uma ferramenta que testa e implanta automaticamente código em ambientes de produção.

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/copilot/get-started/what-is-github-copilot) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/copilot/question-016.md)

</details>

### 17. Como o GitHub Copilot lida com a retenção de dados para sugestões de código no IDE?



**A)** As sugestões são mantidas temporariamente na memória e descartadas após o uso, sem serem gravadas no disco

**B)** Todas as sugestões são armazenadas permanentemente em um banco de dados local para referência futura

**C)** As sugestões são automaticamente salvas em repositórios do GitHub para controle de versão

**D)** Trechos de código são armazenados em cache no disco por 30 dias antes de serem excluídos

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://learn.github.com/learning-pathways/github-copilot) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/copilot/question-017.md)

</details>

### 18. Quais etapas ocorrem quando o serviço de proxy do GitHub Copilot processa um prompt?



**A)** Testes para linguagem inadequada, verificações de relevância e detecção de tentativas de hack de prompt

**B)** Tradução para várias linguagens de programação e validação de sintaxe

**C)** Compilação e execução automática de código em um ambiente sandbox

**D)** Transmissão direta para repositórios públicos para verificação de referência

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://learn.github.com/learning-pathways/github-copilot) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/copilot/question-018.md)

</details>

### 19. Quais princípios representam corretamente os seis princípios-chave da Microsoft para IA Responsável que orientam o desenvolvimento do GitHub Copilot?



**A)** Justiça, Confiabilidade e Segurança, Privacidade e Segurança, Inclusão, Transparência e Responsabilidade

**B)** Eficiência, Velocidade, Precisão, Inovação, Confiabilidade e Segurança

**C)** Privacidade, Desempenho, Acessibilidade, Escalabilidade, Manutenibilidade e Teste

**D)** Segurança, Desenvolvimento, Operações, Manutenção, Suporte e Documentação

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://learn.microsoft.com/en-us/training/modules/responsible-ai-with-github-copilot/3-six-principles-of-responsible-ai) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/copilot/question-019.md)

</details>

### 20. Qual dos seguintes é um benefício potencial de usar o GitHub Copilot para melhorar os fluxos de trabalho dos desenvolvedores?



**A)** Ele pode sugerir trechos de código para aumentar a produtividade dos desenvolvedores.

**B)** Ele substitui completamente a necessidade de revisão de código em todos os projetos.

**C)** Ele mescla automaticamente os pull requests sem aprovação humana.

**D)** Ele funciona apenas com software escrito em uma única linguagem de programação.

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/copilot) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/copilot/question-020.md)

</details>

### 21. Qual afirmação descreve corretamente o GitHub Copilot CLI?



**A)** Ele permite que você use o Copilot a partir do seu terminal para responder perguntas, escrever e depurar código, e interagir com o GitHub.com

**B)** Ele é limitado à geração de aliases de shell para `gh copilot suggest` e `gh copilot explain`

**C)** Ele funciona apenas dentro da interface web do GitHub e não pode acessar arquivos de projetos locais

**D)** Ele executa automaticamente todos os comandos de shell sugeridos sem pedir aprovação

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/copilot/concepts/agents/copilot-cli/about-copilot-cli) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/copilot/question-021.md)

</details>

### 22. Qual é o principal objetivo do comando '/tests' do GitHub Copilot?



**A)** Ele gera um conjunto de testes unitários para o arquivo atualmente aberto, usando o contexto de arquivos de teste existentes, se disponível

**B)** Ele executa todos os testes unitários existentes no projeto sem gerar novos

**C)** Ele apenas valida a sintaxe de arquivos de teste existentes sem criar novos testes

**D)** Ele remove permanentemente todos os arquivos de teste existentes para começar do zero

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/copilot/tutorials/write-tests) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/copilot/question-022.md)

</details>

### 23. Como é calculado o uso de assentos para o GitHub Copilot no nível empresarial durante um ciclo de cobrança?



**A)** Número de assentos × (Dias decorridos / Total de dias no ciclo de cobrança)

**B)** Número total de commits × Número de desenvolvedores ativos

**C)** Número de sugestões de código × Número de conclusões aceitas

**D)** Tamanho total do repositório × Número de organizações

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/enterprise-cloud@latest/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-access/view-license-usage) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/copilot/question-023.md)

</details>

### 24. Como funciona o recurso de correspondência de código público do GitHub Copilot?



**A)** Ele busca correspondências comparando sugestões de código com um índice de repositórios públicos do GitHub, que é atualizado a cada poucos meses

**B)** Ele realiza buscas em tempo real em todos os repositórios do GitHub, incluindo os privados

**C)** Ele só corresponde códigos de repositórios que foram criados nas últimas 24 horas

**D)** Ele verifica código em plataformas externas de hospedagem de código fora do GitHub

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/copilot/how-tos/get-code-suggestions/find-matching-code) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/copilot/question-024.md)

</details>

### 25. Quais são as verificações de pós-processamento realizadas nas respostas do GitHub Copilot?



**A)** Linguagem tóxica, relevância, qualidade do código (incluindo vulnerabilidades de segurança), identificadores únicos e correspondência opcional de código público

**B)** Apenas validação de sintaxe e verificações de formatação de código

**C)** Benchmarking de desempenho e otimização de uso de memória

**D)** Apenas verificação de erros de compilação e exceções de tempo de execução

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://learn.github.com/learning-pathways/github-copilot) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/copilot/question-025.md)

</details>

### 26. Quais elementos o GitHub Copilot pode usar como contexto ao gerar sugestões?



**A)** Conteúdo no arquivo atual, arquivos vizinhos, URLs do repositório, caminhos de arquivos e interações de chat anteriores

**B)** Apenas a linha de código atual sendo editada sem nenhum contexto ao redor

**C)** Exclusivamente documentação externa da internet

**D)** Somente o arquivo README do projeto e nada mais

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://docs.github.com/en/copilot/using-github-copilot/getting-started-with-github-copilot#using-context-in-github-copilot) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/copilot/question-026.md)

</details>

### 27. Qual dos seguintes NÃO é um modo selecionável no GitHub Copilot Chat?



**A)** Perguntar

**B)** Planejar

**C)** Traduzir

**D)** Agente

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · C**



[Documentação oficial](https://code.visualstudio.com/docs/copilot/customization/custom-chat-modes#_builtin-chat-modes) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/copilot/question-027.md)

</details>

### 28. Ao adicionar contexto no chat, é possível adicionar arquivos individuais, mas não pastas inteiras. Essa afirmação é:



**A)** Falsa

**B)** Verdadeira

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://learn.microsoft.com/en-us/training/modules/get-started-github-copilot/10-examine-chat-view-features) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/copilot/question-028.md)

</details>

### 29. Quais dos seguintes podem ser adicionados como contexto para o seu prompt no GitHub Copilot Chat?

Selecione **3** alternativas.



**A)** Símbolos  

**B)** Saída de comandos do terminal  

**C)** Falhas nos testes  

**D)** Repositórios externos  

**E)** Variáveis de ambiente (como PATH)  

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativas corretas · A, B, C**



[Documentação oficial](https://learn.microsoft.com/en-us/training/modules/get-started-github-copilot/10-examine-chat-view-features) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/copilot/question-029.md)

</details>

### 30. O que são smart actions?



**A)** Smart actions são tarefas comuns e predefinidas, como explicar código, corrigir código ou gerar testes e documentos, que podem ser realizadas pelo GitHub Copilot Chat sem a necessidade de redigir um prompt para elas.

**B)** Smart actions é uma modalidade avançada do GitHub Copilot usada para depuração e correção de testes com falha. 

**C)** Smart actions são tarefas predefinidas projetadas para ajudar com tarefas comuns de codificação dentro de uma organização, que podem ser configuradas no nível do repositório e da organização.

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://learn.microsoft.com/en-us/training/modules/get-started-github-copilot/11-examine-inline-chat-smart-actions-quick-chat) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/copilot/question-030.md)

</details>

### 31. Quais recursos estão disponíveis no GitHub Copilot e no GitHub Copilot Chat?



**A)** Completações de linha de código, chat inline, visão de chat, chat rápido, ações inteligentes

**B)** Completações de linha de código, chat inline, visão de chat, ações inteligentes, pesquisa de código

**C)** Completações de linha de código, chat inline, contêiner de código, chat rápido

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://learn.microsoft.com/en-us/training/modules/develop-code-features-using-github-copilot-tools/2-examine-code-development-features-github-copilot) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/copilot/question-031.md)

</details>

### 32. Qual das frases está correta?

Selecione **2** alternativas.



**A)** Participantes do chat (como `@workspace` ou `@vscode`) podem ser usados para fornecer contexto adicional sobre a base de código, um domínio ou tecnologia específicos.

**B)** Comandos de barra (como `/tests`, `/fix` ou `/explain`) são uma forma concisa de indicar o que você deseja alcançar com o prompt.

**C)** Não é possível combinar participantes do chat, comandos e variáveis do chat em um único prompt.

**D)** Participantes do chat só podem ser usados para marcar outros membros na mesma organização.



<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativas corretas · A, B**

- **D** · Participantes do chat como `@workspace` ou `@vscode` são projetados para fornecer contexto sobre a base de código, domínio ou tecnologia, e não para marcar outras pessoas.

[Documentação oficial](https://learn.microsoft.com/en-us/training/modules/develop-code-features-using-github-copilot-tools/3-examine-github-copilot-best-practices) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/copilot/question-032.md)

</details>

### 33. Para que serve um alias ao usar o GitHub Copilot?



**A)** Usar um alias permite que o GitHub Copilot CLI execute automaticamente comandos na linha de comando.

**B)** Usar um alias permite indicar nos commits do Git que o GitHub Copilot realizou alterações.

**C)** Usar um alias permite que o GitHub revise e crie pull requests em seu nome.

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://learn.microsoft.com/en-us/training/modules/github-copilot-across-environments/5-git-hub-copilot-for-the-command-line) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/copilot/question-033.md)

</details>

### 34. Quais afirmações estão corretas sobre o GitHub Copilot CLI?

Selecione **3** alternativas.



**A)** Os prompts não são retidos, enquanto as análises de uso são retidas por padrão.

**B)** É possível optar por não participar das análises de uso opcionais.

**C)** As respostas geradas pelo Copilot CLI podem ser revisadas após cada sugestão.

**D)** Tanto os prompts quanto as análises de uso são retidos por padrão.



**E)** Não é possível optar por não participar das análises de uso opcionais porque são anonimizadas.

**F)** O GitHub Copilot CLI pode apenas explicar ou sugerir comandos, mas não executá-los em nome do usuário.

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativas corretas · A, B, C**

- **D** · Os prompts não são retidos por padrão.

[Documentação oficial](https://learn.microsoft.com/en-us/training/modules/github-copilot-across-environments/5-git-hub-copilot-for-the-command-line) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/copilot/question-034.md)

</details>

### 35. Você está desenvolvendo um aplicativo em Kotlin. O que você deve levar em consideração ao usar o GitHub Copilot?



**A)** Kotlin não está incluído nos idiomas onde o GitHub Copilot oferece suporte avançado. Como resultado, as sugestões de código podem não ter a mesma qualidade que as sugestões em um idioma com melhor suporte, como Ruby, Java ou C#.

**B)** Kotlin não está incluído nos idiomas onde o GitHub Copilot oferece suporte avançado. Como resultado, o GitHub Copilot não será capaz de explicar ou corrigir o código.

**C)** Kotlin não está incluído nos idiomas onde o GitHub Copilot oferece suporte avançado. Como resultado, o GitHub Copilot ainda poderá explicar ou corrigir o código, mas não será capaz de fornecer sugestões de código.

**D)** Nenhuma das opções está correta, pois Kotlin está incluído nos idiomas onde o GitHub Copilot oferece suporte avançado.

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://learn.microsoft.com/en-us/training/modules/github-copilot-across-environments/2-code-completion-with-git-hub-copilot) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/copilot/question-035.md)

</details>

### 36. Onde você pode encontrar informações sobre preocupações relacionadas à segurança, propriedade intelectual e privacidade em relação ao uso do GitHub Copilot?



**A)** GitHub Copilot Trust Center

**B)** GitHub Copilot Compliance Center

**C)** GitHub Copilot Compliance Hub

**D)** GitHub Copilot Legal Center

**E)** GitHub Copilot Legal and Trust Center

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · A**



[Documentação oficial](https://learn.microsoft.com/en-us/training/modules/github-copilot-management-and-customizations/3-github-copilot-contractual-protections-disabling-matching-public-code) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/copilot/question-036.md)

</details>

### 37. Quais planos de assinatura do GitHub Copilot suportam instruções personalizadas no nível da organização?



**A)** Todos os planos que incluem GitHub Copilot

**B)** Copilot Pro+ e acima

**C)** Copilot Business e Copilot Enterprise



**D)** Apenas Copilot Enterprise

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativa correta · C**

- **C** · As instruções personalizadas da organização são configuradas nas configurações da organização e exigem um plano Copilot Business ou Enterprise. Instruções personalizadas no nível do repositório estão disponíveis em todos os planos.

[Documentação oficial](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/add-custom-instructions/add-organization-instructions) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/copilot/question-037.md)

</details>

### 38. Quais afirmações estão corretas em relação ao uso de @workspace e #codebase?

Selecione **2** alternativas.



**A)** Embora `@workspace` e `#codebase` permitam fazer perguntas sobre todo o codebase, é recomendado o uso de `#codebase`.

**B)** A palavra-chave `#codebase` pode ser usada em todos os modos de chat.

**C)** A palavra-chave `@workspace` pode ser usada em todos os modos de chat.

**D)** A palavra-chave `@workspace` é responsável pelo prompt do usuário e pode, portanto, usar outras ferramentas.

<details>
<summary>Clique aqui para ver a resposta</summary>

**Alternativas corretas · A, B**



[Documentação oficial](https://learn.microsoft.com/en-us/training/modules/generate-documentation-using-github-copilot-tools/3-examine-github-copilot-prompts-keywords) · [Questão original](https://github.com/v-fidelusaleksander/ghcertified/blob/main/questions/pt/copilot/question-038.md)

</details>

