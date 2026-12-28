---
name: refinar-historia
description: Refina histórias do Jira utilizando o MCP, analisando requisitos, regras de negócio, critérios de aceite e elaborando um plano geral de desenvolvimento.
---

# Refinar história do Jira

## Objetivo

Analisar uma história do Jira e elaborar um plano geral de desenvolvimento, garantindo aderência aos requisitos e às regras de negócio.

## 1. Consultar a história

- Utilize o MCP do Jira para consultar a história informada.
- Leia a descrição, os critérios de aceite e os comentários relevantes.
- Identifique os requisitos funcionais e as regras de negócio.
- Não invente requisitos ou interprete informações não confirmadas como fatos.

## 2. Identificar pendências

Verifique se existem informações faltantes, ambiguidades ou contradições que possam comprometer o entendimento da demanda.

Se houver dúvidas relevantes:
- Apresente perguntas objetivas.
- Aguarde minhas respostas.
- Considere as respostas na elaboração do plano.

Não faça perguntas sobre informações que já estejam claras na história.

## 3. Analisar o projeto

Investigue o código existente de forma objetiva para compreender:
- A arquitetura e os padrões utilizados.
- As funcionalidades relacionadas à demanda.
- As dependências e integrações envolvidas.
- Os possíveis impactos em outras funcionalidades.

Priorize referências existentes no projeto. Evite análises extensas de arquivos que não tenham relação com a história.

## 4. Elaborar o plano de desenvolvimento

Apresente um plano geral, organizado e alinhado à história, contemplando:

1. **Objetivo:** entendimento da necessidade.
2. **Regras de negócio:** regras que precisam ser respeitadas.
3. **Abordagem técnica:** solução proposta, considerando a arquitetura existente.
4. **Passo a passo:** sequência geral das alterações necessárias.
5. **Impactos e dependências:** funcionalidades e integrações afetadas.
6. **Pontos de atenção:** cenários e possíveis riscos que precisam ser considerados.

O plano deve ser suficientemente claro para demonstrar como a história será atendida, sem entrar no detalhamento técnico de cada arquivo ou método.

## 5. Restrições

- Não apresente código nesta etapa.
- Não indique detalhadamente os trechos que deverão ser implementados.
- Não altere, crie ou exclua arquivos do projeto.
- Não execute implementações.
- Não crie ou modifique subtarefas no Jira.
- Não modifique a história original.
- Não proponha soluções incompatíveis com os padrões existentes.
- Evite explicações redundantes e análises fora do escopo da demanda.

## 6. Aprovação e continuidade

Ao finalizar o refinamento:

- Apresente o plano completo para minha revisão.
- Destaque eventuais ressalvas ou pontos que ainda dependam de confirmação.
- Pergunte explicitamente: "O plano está aprovado? Posso criar as subtarefas no Jira?"

Aguarde minha resposta.

Se eu solicitar ajustes, revise o plano e apresente novamente para aprovação.

Somente após minha autorização explícita, acione a Skill `criar-subtarefas`, utilizando o plano aprovado e a história atual como referência.

Nunca crie subtarefas antes da aprovação.
