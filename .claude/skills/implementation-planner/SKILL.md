---
name: implementation-planner
description: "Gera planos de implementação por incremento a partir de documentos de arquitetura gerados pelo architecture-generator"
argument-hint: "<caminho-do-architecture-md> <numero-incremento>"
allowed-tools: [Read, Write, Edit, Bash, Glob, Grep, Task, Agent]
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

1. Antes de gerar qualquer plano, leia
   `.claude/references/implementation-plan-templates.md`. Se o arquivo não existir,
   emita erro com o caminho tentado, sem improvisar a estrutura dos planos.
2. Siga as instruções do agente `implementation-planner` (resolução de seções,
   cruzamento, derivação, erros e auto-check).
3. Ao terminar, informe os arquivos gerados e as lacunas sinalizadas, ou o erro.

---

## Como usar

```bash
/implementation-planner "docs/architecture/meu-projeto-architecture.md" 1
```

**Parâmetros:**

1. **Caminho do documento de arquitetura** — relativo à raiz do projeto
2. **Número do incremento** — inteiro, conforme a tabela do Roadmap de Incrementos

---

## O que faz

1. Lê o documento e resolve as seções **pelo título completo**
2. Confirma que o incremento N existe na tabela de roadmap
3. **Cruza** roadmap, componentes, modelagem e estrutura para isolar o escopo
4. Deriva os passos a partir da stack declarada na arquitetura
5. Gera os arquivos em `docs/plans/`

Não faz perguntas: todas as decisões técnicas já foram tomadas no brainstorming
do gerador. Nunca supõe: erro quando falta o essencial, `[NÃO DEFINIDO: …]` para
dado pontual.

---

## Saída

```
docs/plans/
├── incremento-N-visao-geral.md   ← sempre
├── incremento-N-backend.md       ← se a subseção Backend tiver conteúdo
├── incremento-N-frontend.md      ← se a subseção Frontend tiver conteúdo
└── incremento-N-testes.md        ← se o incremento introduzir código a testar
```

Para CLI, API ou worker — que não têm camada de frontend — são gerados 3
arquivos, não 4. A regra é a presença real de conteúdo na arquitetura.

---

## Pré-requisitos

O documento de arquitetura precisa ter estas seções, com estes títulos:

| Seção | Uso |
|-------|-----|
| Stack Tecnológica | Comandos e ferramentas |
| Modelagem de Dados | Entidades e campos |
| Componentes e Responsabilidades | O que existe e sua responsabilidade |
| Estrutura do Projeto | Árvore de arquivos |
| Roadmap de Incrementos | Escopo e ordem dos incrementos |

Sem alguma delas não há plano — o agente emite erro especificando qual faltou. As
demais seções enriquecem os planos e, se ausentes, são registradas como lacuna.

---

## Arquivos relacionados

| Arquivo | Papel |
|---------|-------|
| `.claude/agents/implementation-planner.md` | **Agente** — resolução de seções, cruzamento, derivação, erros |
| `.claude/references/implementation-plan-templates.md` | **Templates** — estrutura dos 4 arquivos de plano |
| `.claude/skills/architecture-generator/SKILL.md` | Produz o documento que este agente consome |

---

## Personalização

Para adaptar os planos gerados, edite `.claude/references/implementation-plan-templates.md`:
- Seções de cada template → estrutura dos markdowns gerados

A resolução de seções e a regra de dado ausente estão no agente (Blocos 2 e 7).