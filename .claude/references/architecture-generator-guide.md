# Guia do Architecture Generator

> **Documento de referência** — não é invocável. Complementa a skill
> `skills/architecture-generator/SKILL.md`, que define o slash command.

---

## Descrição

Esta skill conduz um **brainstorming arquitetural estruturado e interativo** (uma dimensão por vez) para qualquer ideia de projeto de software, e produz um arquivo **`<projeto>-architecture.md`** completo seguindo o template de 12 seções definido em `.claude/skills/architecture-generator/SKILL.md`.

---

## Como Funciona

1. **Você invoca** `/architecture-generator` com a descrição do projeto
2. **A skill é carregada na conversa principal** — o `SKILL.md` não delega a um subagente
3. **O Claude conduz** o brainstorming interativo (12 dimensões, uma por vez)
4. **Você decide** a cada dimensão (ou marca como TBD)
5. **Ao final** → resumo consolidado → confirmação → geração do arquivo `.md`
6. **Arquivo salvo** em `docs/architecture/<slug>-architecture.md`

---

## O que o Agente Faz (Resumo das 12 Dimensões)

| # | Dimensão | Pergunta-Chave |
|---|---|---|
| 1 | **Modelo da Aplicação** | "O usuário final interage como?" (Web/Desktop/Mobile/CLI/API/Híbrido) |
| 2 | **Arquitetura de Alto Nível** | "Como os componentes se organizam e comunicam?" (Monolito/Modular/Micro/Serverless/Event-driven) |
| 3 | **Linguagem / Backend** | "Qual stack backend?" (Python/FastAPI, Node/NestJS, Go, Rust, Java, .NET) |
| 4 | **Frontend** | "Qual stack frontend?" (React/Vue/Svelte + TS, Next/Remix/Astro, nativo) |
| 5 | **Banco de Dados** | "Onde os dados vivem?" (SQL/NoSQL/NewSQL/embedded, ORM) |
| 6 | **Infraestrutura / Deploy** | "Onde roda?" (Local-only, Docker, VPS, Cloud, Serverless, K8s) |
| 7 | **Auth / Autorização** | "Quem acessa o quê?" (Próprio/JWT, OAuth/OIDC, mTLS, RBAC/ABAC) |
| 8 | **Comunicação** | "Como serviços conversam?" (REST, GraphQL, gRPC, tRPC, WS, SSE, MQ) |
| 9 | **Observabilidade** | "Como observamos?" (Logs, métricas, tracing, alerting, nível de investimento) |
| 10 | **Qualidade** | "Como garantimos qualidade?" (Testes, lint, CI/CD, contract testing, ADRs) |
| 11 | **Segurança** | "Como protegemos?" (Threat model, secrets, rate limit, CORS, CSP, scanning) |
| 12 | **Dados Sensíveis / LGPD** | "Como tratamos dados pessoais?" (Criptografia, retenção, anonimização, DSR) |

---

## Exemplo de Uso Completo

```bash
# No terminal, dentro do projeto alvo:
/architecture-generator "SaaS de agendamento para salões: multi-tenant, WhatsApp Business API, pagamentos Stripe, relatórios. Stack: Node + React. Deploy na AWS. Time: 3 devs, 4 meses."
```

**O que acontece:**
1. Agente inicia → "Entendido. Vou conduzir o brainstorming para **saas-agendamento-saloes**. Começamos pela **Dimensão 1: Modelo da Aplicação**."
2. Apresenta opções (Web SPA, Web SSR, Mobile, Desktop, Híbrido) com tabela de prós/contras
3. Você responde "A" ou "Web SPA" ou "TBD"
4. Avança para Dimensão 2... até 12
5. Mostra tabela consolidada → "Tudo correto? Posso gerar?"
6. Gera `docs/architecture/saas-agendamento-saloes-architecture.md` (700+ linhas, diagramas ASCII, tabelas completas)

---

## Arquivos Envolvidos

| Arquivo | Papel |
|---|---|
| `.claude/skills/architecture-generator/SKILL.md` | **Skill** — define o slash command, o fluxo, as 12 dimensões, os princípios, o formato de apresentação, os conflitos conhecidos e o template de saída (12 seções) |
| `.claude/agents/architecture-generator.md` | **Agente** — versão à parte da metodologia, com estilo de comunicação. A skill não o invoca nem manda lê-lo |
| `.claude/references/architecture-generator-guide.md` | **Este arquivo** — guia de uso, exemplos, personalização e troubleshooting. A skill não manda lê-lo |

---

## Invocação Interna (como o skill executa)

Ao rodar `/architecture-generator "..."`, o conteúdo do `SKILL.md` entra como
instrução na conversa principal, com o seu texto como argumento. O frontmatter não
define `context: fork` nem `agent:`, e o corpo não pede a delegação.

- `allowed-tools` inclui `Task` e `Agent`: isso libera o uso das ferramentas, mas
  não obriga a chamada ao agente.
- `disable-model-invocation: true`: só você dispara a skill.
- O agente `architecture-generator` existe à parte e pode ser chamado
  explicitamente. Ele cita a skill e este guia como instruções a seguir.

---

## Requisitos do Projeto

- `.claude/skills/architecture-generator/SKILL.md` presente no projeto alvo
- Diretório `docs/architecture/` será criado se não existir
- A ferramenta `Write` (ou `Bash`) grava o arquivo final

---

## Personalização

O que vale para o `/architecture-generator` é o que está em
`.claude/skills/architecture-generator/SKILL.md`:

- Seção **Output Final** → estrutura do markdown gerado
- Seção **12 Dimensões** → perguntas do brainstorming
- Seção **Princípios do Brainstorming** → conduta durante a sessão
- Seção **Formato de Apresentação por Dimensão** → como as opções aparecem
- Seção **Conflitos Conhecidos** → adicione regras do seu contexto

O **estilo de comunicação** está em `.claude/agents/architecture-generator.md` e só
se aplica quando o agente é chamado ou o arquivo é lido.

---

## Exemplos Adicionais

```bash
# App mobile offline-first para coleta de dados em campo
/architecture-generator "App mobile offline-first para coleta de dados em campo: formulários dinâmicos, fotos, GPS, sync quando online. Stack: Flutter + Firebase. LGPD obrigatório. Time: 2 devs, 3 meses."

# CLI tool para migração de dados legacy
/architecture-generator "CLI tool para migração de dados legacy Oracle → PostgreSQL: validação de schema, transformação de dados, relatórios de discrepância, rollback. Stack: Python (Typer/Rich). Roda on-premise. Zero dependências cloud."

# API-only para integração B2B
/architecture-generator "API B2B para emissão de notas fiscais: multi-tenant, assinatura digital, webhook callbacks, rate limiting por plano. Stack: Go + PostgreSQL. Deploy Kubernetes on-prem. Compliance: NF-e, LGPD, SOC2."
```

---

## Princípios do Skill

| Princípio | Prática |
|---|---|
| **Uma dimensão por vez** | Não sobrecarregue. Avance só após decisão confirmada. |
| **Sugira com fundamentação** | "Recomendo X porque Y; alternativa viável: Z." |
| **Nunca decida pelo usuário** | Apresente opções claras; o usuário escolhe. |
| **Valide consistência** | Se escolhas conflitarem, aponte e negocie. |
| **Permita "pular por agora"** | Marque como `TBD` e retome no final. |
| **Revise tudo junto ao final** | Antes de gerar arquivo, mostre resumo consolidado para aprovação. |

---

## Calibração de Qualidade

Um documento de arquitetura está pronto quando:

- **Tem as 12 seções preenchidas** — sem placeholders `<...>` ou `...` restantes
- **Diagramas ASCII legíveis** em Visão Geral, Modelagem (ER), Fluxos e Estrutura
- **Decisões numeradas (D1, D2...)** com alternativas e trade-off principal explícito
- **Entidades com tipos concretos**, constraints, FKs e enums — não "campo1, campo2"
- **Fluxos derivados do domínio real** — não reaproveitar exemplos de outros projetos
- **Roadmap com incrementos derivados das dependências**, não fases genéricas
- **Riscos com probabilidade, impacto e mitigação concreta**
- **700+ linhas** como referência de densidade

Se algum item não se aplica ao projeto, remover a seção em vez de deixar vazia.

---

## Troubleshooting

| Problema | Solução |
|----------|---------|
| Slash command não aparece | Verifique se `.claude/skills/architecture-generator/SKILL.md` existe |
| Arquivo não salvo | Verifique permissão de escrita em `docs/architecture/` |
| Sessão muito longa | Use "TBD" para decisões menores; resolva no final |
| Conflito não detectado | Adicione a regra na seção **Conflitos Conhecidos** do `SKILL.md` |
| Output incompleto | Verifique se as 12 dimensões foram concluídas antes de gerar |