# Cursor Jira Development Workflow

Conjunto de quatro **Agent Skills para o Cursor** que organiza o fluxo de desenvolvimento a partir de histórias e subtarefas do Jira.

A proposta é dividir o trabalho em etapas claras: refinar a história, aprovar o planejamento, criar subtarefas, detalhar tecnicamente cada subtarefa e validar manualmente a implementação.

## Skills incluídas

| Skill | Finalidade |
|---|---|
| `refinar-historia` | Analisa a história do Jira, identifica regras de negócio e critérios de aceite e produz um plano geral de desenvolvimento. |
| `criar-subtarefas` | Transforma o plano aprovado em subtarefas objetivas e cria os cards vinculados à história no Jira. |
| `refinar-subtarefa` | Produz um plano técnico por subtarefa, identificando arquivos, métodos e códigos necessários para implementação manual. |
| `validar-subtarefa` | Compara o código implementado com o plano técnico, as regras de negócio e os critérios de aceite, sem modificar arquivos. |

## Fluxo de trabalho

1. **Refinar a história:** a Skill consulta a história no Jira e elabora o plano geral.
2. **Aprovar o plano:** a criação de subtarefas só acontece após aprovação explícita.
3. **Criar subtarefas:** a Skill divide o planejamento em cards filhos vinculados à história original.
4. **Refinar cada subtarefa:** para cada card, a Skill apresenta o detalhamento técnico necessário.
5. **Implementar manualmente:** o desenvolvedor realiza as alterações no código.
6. **Validar a implementação:** a Skill compara o código atual com o plano técnico e apresenta o resultado da validação.

## Requisitos

- Cursor com suporte a Agent Skills.
- Projeto de desenvolvimento aberto no Cursor.
- Integração MCP com o Jira configurada e autorizada para consultar histórias e criar subtarefas.
- Permissões necessárias no Jira para as operações utilizadas.

As Skills não substituem a revisão do desenvolvedor. A implementação e as correções permanecem sob responsabilidade de quem desenvolve.

## Instalação

1. Clone ou baixe este repositório.
2. Copie as pastas das Skills para o diretório `.cursor/skills/` do seu projeto.
3. Verifique se cada Skill mantém sua própria pasta e o arquivo `SKILL.md`.
4. Abra o projeto no Cursor e confira se as Skills estão disponíveis.
5. Configure a integração MCP do Jira no Cursor, caso ainda não esteja configurada.

A estrutura esperada no projeto é:

```text
.cursor/
└── skills/
    ├── refinar-historia/
    │   └── SKILL.md
    ├── criar-subtarefas/
    │   └── SKILL.md
    ├── refinar-subtarefa/
    │   └── SKILL.md
    └── validar-subtarefa/
        └── SKILL.md
```

## Observações

- A Skill `criar-subtarefas` depende de um plano aprovado explicitamente.
- A Skill `validar-subtarefa` exige que o plano técnico anterior esteja disponível no contexto. Se não estiver, deverá solicitá-lo.
- As Skills foram pensadas para apoiar um fluxo de implementação manual: elas planejam e validam, mas não alteram o código automaticamente.
- Adapte as instruções e permissões ao seu ambiente, projeto e processo de desenvolvimento antes de utilizar.

## Licença

Este projeto está disponível sob a licença [MIT](LICENSE).
