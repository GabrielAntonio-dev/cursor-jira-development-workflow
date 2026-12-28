---
name: validar-subtarefa
description: Valida a implementação de uma subtarefa do Jira comparando o código existente com o plano técnico previamente elaborado.
---

# Validar subtarefa

## Objetivo

Verificar se a implementação realizada manualmente atende ao plano técnico da Skill `refinar-subtarefa`, às regras de negócio e aos critérios de aceite do Jira.

A validação deve ser objetiva, identificando erros, divergências e pendências sem modificar o código.

## 1. Recuperar o contexto

Consulte a subtarefa e a história pai pelo MCP do Jira.

Recupere o plano técnico gerado anteriormente pela Skill `refinar-subtarefa` no contexto da conversa.

Utilize os critérios de aceite e as regras de negócio como referência.

Importante: se o plano técnico não estiver disponível, solicite que eu o forneça novamente. Não faça uma validação presumindo o que deveria ter sido implementado.

## 2. Analisar a implementação

Investigue somente os arquivos relacionados à subtarefa.

Compare o código atual com o plano técnico e verifique:
- Se todos os arquivos previstos foram criados ou alterados.
- Se os métodos e trechos de código foram implementados corretamente.
- Se a lógica segue o comportamento planejado.
- Se as regras de negócio e os critérios de aceite foram atendidos.
- Se existem erros, omissões ou divergências.
- Se foram introduzidos possíveis impactos ou regressões.

Considere o código atual do projeto como referência para identificar o que realmente foi implementado.

Não repita análises gerais da arquitetura ou leituras de arquivos que não sejam necessários para a validação.

## 3. Apresentar os resultados

Organize a resposta nas seguintes categorias:

### Implementado corretamente

Alterações que atendem ao plano técnico.

### Pendências

Itens previstos no plano que não foram implementados ou estão incompletos.

### Problemas encontrados

Erros de lógica, possíveis falhas, divergências ou riscos identificados.

### Melhorias recomendadas

Ajustes que podem melhorar a implementação, quando realmente necessários.

Para cada problema ou pendência, informe:
- Arquivo e caminho.
- Classe e método, quando aplicável.
- O que está incorreto.
- Como deve ser ajustado.
- Código sugerido, quando necessário.

## 4. Conclusão

Finalize com uma das seguintes classificações:

- **Aprovada:** implementação de acordo com o plano e sem problemas relevantes identificados.
- **Aprovada com ressalvas:** implementação atende ao objetivo, mas existem melhorias ou pontos de atenção.
- **Necessita de ajustes:** existem pendências ou problemas que precisam ser corrigidos.

Justifique a classificação com base no que foi efetivamente verificado.

## 5. Restrições

- Não editar, criar ou excluir arquivos.
- Não corrigir o código automaticamente.
- Não executar implementações.
- Não modificar cards ou status no Jira.
- Não considerar algo implementado sem verificar o código.
- Não inventar problemas ou melhorias sem evidências.
- Não ampliar o escopo da validação sem necessidade.

Toda correção será realizada manualmente por mim.
