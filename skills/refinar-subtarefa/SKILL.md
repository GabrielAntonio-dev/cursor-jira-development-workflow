---
name: refinar-subtarefa
description: Realiza o refinamento técnico de subtarefas do Jira, identificando arquivos, métodos e alterações necessárias, com código completo para implementação manual.
---

# Refinar subtarefa do Jira

## Objetivo

Analisar uma subtarefa do Jira e elaborar um plano técnico detalhado de implementação, seguindo a arquitetura e os padrões já existentes no projeto.

O plano deve apresentar exatamente quais arquivos precisam ser criados ou alterados, seus caminhos e os respectivos códigos, permitindo que a implementação seja realizada manualmente.

## 1. Consultar a subtarefa

- Utilize o MCP do Jira para consultar a subtarefa informada.
- Consulte também a história pai para compreender o contexto geral e as regras de negócio.
- Leia a descrição, os critérios de aceite e os comentários relevantes.
- Utilize o plano de refinamento da história, caso esteja disponível no contexto da conversa.
- Identifique claramente o escopo da subtarefa.

Se houver informações faltantes, ambiguidades ou contradições relevantes, apresente perguntas objetivas e aguarde as respostas antes de elaborar o plano.

## 2. Analisar o projeto

Investigue o código existente para identificar como a funcionalidade deve ser implementada.

- Localize os arquivos, classes e métodos relacionados à demanda.
- Analise implementações semelhantes já existentes.
- Identifique dependências, integrações e possíveis impactos.
- Respeite a arquitetura, os padrões de nomenclatura e as convenções utilizadas no projeto.

Priorize a análise dos arquivos diretamente relacionados à subtarefa. Evite leituras e investigações desnecessárias.

Não presuma a existência de arquivos, classes, métodos ou propriedades sem confirmar no código.

## 3. Elaborar o plano técnico

Apresente as alterações em uma sequência lógica de implementação.

Para cada arquivo envolvido, informe:

- **Ação:** criar ou alterar.
- **Projeto e caminho:** endereço completo do arquivo dentro da solução, incluindo as pastas.
- **Arquivo:** nome do arquivo.
- **Finalidade:** motivo da alteração.

### Detalhamento do código

Apresente o código necessário conforme o tipo de alteração:

**Arquivo novo:**
- Informe o caminho e o nome do arquivo.
- Apresente seu conteúdo completo.

**Método novo:**
- Informe a classe em que deverá ser criado.
- Indique sua localização.
- Apresente o método completo, pronto para inserção.

**Método existente:**
- Informe o método que será alterado.
- Apresente sua implementação completa já atualizada, sempre que possível.
- Explique o que foi modificado.

**Alteração pontual:**
- Identifique exatamente o trecho atual.
- Apresente como deverá ficar após a alteração.
- Explique a mudança.

**Remoção:**
- Identifique exatamente o que deverá ser removido.
- Explique o motivo.

Não apresente apenas orientações genéricas como "ajustar o método" ou "adicionar uma validação". Sempre que possível, forneça o código completo necessário para realizar a alteração.

## 4. Explicar as alterações

Após apresentar o código de cada alteração, explique:

- O que foi alterado ou criado.
- Qual a finalidade da implementação.
- Como a alteração atende às regras de negócio.
- Como ela se relaciona com as demais partes da implementação.

Evite explicações redundantes ou comentários desnecessários sobre códigos que não fazem parte da subtarefa.

## 5. Testes e validações

Ao final do plano, apresente os cenários que devem ser testados, considerando:

- Critérios de aceite da subtarefa.
- Regras de negócio envolvidas.
- Cenários de sucesso e falha.
- Possíveis regressões em funcionalidades relacionadas.

Indique testes unitários ou de integração quando aplicáveis, seguindo os padrões existentes no projeto.

## 6. Restrições

- Não implemente as alterações automaticamente.
- Não edite, crie ou exclua arquivos do projeto.
- Não execute alterações no código.
- Não crie ou modifique cards no Jira.
- Não altere a história ou a subtarefa original.
- Não invente caminhos, métodos ou códigos sem verificar o projeto.
- Não proponha soluções incompatíveis com a arquitetura existente.
- Não amplie o escopo da subtarefa sem justificativa.

Toda a implementação será realizada manualmente por mim.

## 7. Resultado e continuidade

Ao finalizar:

- Apresente o plano técnico completo e organizado.
- Destaque eventuais dependências ou pontos que precisam de atenção.
- Informe se algum detalhe não pôde ser confirmado durante a análise.

Mantenha o plano técnico no contexto da conversa, pois ele será utilizado posteriormente pela Skill `validar-subtarefa` para comparar o planejamento com a implementação realizada.

Não considere a subtarefa implementada apenas porque o plano foi elaborado.
