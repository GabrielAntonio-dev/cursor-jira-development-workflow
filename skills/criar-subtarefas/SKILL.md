---
name: criar-subtarefas
description: Divide uma história aprovada em subtarefas e cria os respectivos cards vinculados à história no Jira utilizando o MCP.
---

# Criar subtarefas no Jira

## Objetivo

Transformar o plano de desenvolvimento aprovado de uma história em subtarefas objetivas, criando os respectivos cards diretamente no Jira utilizando o MCP.

## 1. Condição de execução

Esta Skill somente deve ser executada após minha aprovação explícita do plano de desenvolvimento.

Quando acionada pela Skill `refinar-historia`:
- Utilize o plano aprovado presente no contexto da conversa.
- Identifique a história original do Jira.
- Não solicite novamente informações já disponíveis.
- Não refaça o refinamento da história.

Se não houver um plano aprovado disponível, interrompa a execução e solicite minha confirmação. Nunca crie subtarefas com base em um plano não aprovado.

## 2. Consultar o planejamento

Consulte a história original diretamente pelo MCP do Jira.

Utilize o plano de refinamento aprovado como referência principal.

Identifique todos os itens, etapas e entregas previstos no planejamento.

Considere as regras de negócio, dependências e impactos identificados durante o refinamento.

## 3. Dividir em subtarefas

Transforme os itens do plano em subtarefas coerentes e executáveis.

- Garanta que todos os pontos relevantes do planejamento estejam contemplados.
- Agrupe atividades relacionadas quando fizer sentido.
- Evite dividir excessivamente o trabalho em tarefas muito pequenas.
- Respeite a sequência lógica e as dependências entre as atividades.
- Cada subtarefa deve representar uma parte clara do desenvolvimento da história.

## 4. Criar os cards no Jira

Para cada subtarefa, crie um card vinculado à história original utilizando o MCP.

Cada card deve conter:
- **Resumo:** título curto, claro e objetivo.
- **Descrição:** explicação resumida do que precisa ser desenvolvido ou alterado.

As descrições devem ser suficientes para identificar o objetivo da subtarefa, sem incluir detalhamento técnico, caminhos de arquivos ou código. Isso será realizado posteriormente no refinamento individual de cada subtarefa.

Não crie subtarefas duplicadas ou atividades que não estejam previstas ou justificadas pelo planejamento aprovado.

## 5. Validação e resultado

Após criar as subtarefas:
- Verifique se todos os cards foram criados corretamente.
- Confirme se estão vinculados à história original.
- Verifique se nenhum item relevante do plano ficou sem cobertura.

Ao finalizar, apresente uma lista contendo:
- Código de cada subtarefa.
- Título.
- Breve descrição.

Informe também se todas as etapas do planejamento foram contempladas.

## 6. Restrições

- Não implemente código.
- Não altere arquivos do projeto.
- Não modifique a descrição da história original.
- Não altere o status da história ou das subtarefas.
- Não faça o refinamento técnico individual das subtarefas.
- Não execute atividades que não estejam previstas no plano aprovado.
