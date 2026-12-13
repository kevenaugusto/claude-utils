---
name: implementation-planner
description: "Gera planos de implementação por incremento a partir de documentos de arquitetura gerados pelo architecture-generator"
argument-hint: "<caminho-do-architecture-md> <numero-incremento>"
allowed-tools: [Read, Write, Edit, Glob, Grep]
disable-model-invocation: true
context: fork
agent: implementation-planner
---

# /implementation-planner

Gera planos de implementação por incremento a partir de um documento de
arquitetura produzido pelo `/architecture-generator`.

---

## Execução

Argumentos recebidos: `$ARGUMENTS`

São dois: o caminho do documento de arquitetura, relativo à raiz do projeto, e o
número do incremento, conforme o Roadmap de Incrementos. Exemplo:
`"docs/architecture/meu-projeto-architecture.md" 1`

1. Antes de gerar qualquer plano, leia
   `.claude/references/implementation-plan-templates.md`. Se o arquivo não existir,
   emita erro com o caminho tentado, sem improvisar a estrutura dos planos.
2. Siga as instruções do agente `implementation-planner` e grave os planos em
   `docs/plans/`.
3. Ao terminar, informe os arquivos gerados e as lacunas sinalizadas, ou o erro.
