# claude-utils

Toolbox de skills e agentes reutilizáveis para Claude Code. Os arquivos
em `.claude/` são copiados para outros projetos — não são dependência deste
repositório.

## Fluxo principal

```
/architecture-generator "sua ideia"
        ↓
docs/architecture/<projeto>-architecture.md
        ↓
/implementation-planner "<arquivo>" <n>
        ↓
docs/plans/incremento-N-*.md
```

Arquitetura primeiro, planos depois. O segundo passo só aceita documentos
produzidos pelo primeiro.

---

## Slash commands

### `/architecture-generator "<ideia + restrições + funcionalidades>"`

Conduz um brainstorming de **12 dimensões, uma por vez**, e gera um documento de
arquitetura com 12 seções, de extensão proporcional ao porte do projeto. Roda na
conversa principal; não usa subagente.

Em cada dimensão o Claude mostra 2–3 opções com prós/contras, dá uma
recomendação fundamentada, e devolve o controle: você responde `A`, `B`, `C`,
`Outro` ou `TBD`. Após cada escolha ele checa conflitos conhecidos (serverless +
banco embedded, local-only + cloud DB, offline-first + serverless, etc.) e aponta
antes de avançar.

As 12 dimensões: modelo da aplicação · arquitetura de alto nível · linguagem /
backend · frontend · banco de dados · infraestrutura · auth · comunicação ·
observabilidade · qualidade · segurança · dados sensíveis e LGPD.

No final, resumo consolidado para aprovação, e só então grava o arquivo.

Exemplos:

```bash
/architecture-generator "SaaS de agendamento para salões: multi-tenant, WhatsApp Business API, pagamentos Stripe, relatórios. Stack: Node + React. Deploy na AWS. Time: 3 devs, 4 meses."

/architecture-generator "CLI para migração de dados Oracle → PostgreSQL: validação de schema, relatórios de discrepância, rollback. Stack: Python. Roda on-premise, sem cloud."
```

### `/implementation-planner "<caminho-do-architecture-md> <numero-incremento>"`

Lê um documento de arquitetura e gera os planos de implementação do incremento
escolhido.

Roda em um subagente isolado (`context: fork`), com as instruções de
`agents/implementation-planner.md`.

Funciona como função pura: **não faz perguntas**. Todas as decisões técnicas já
foram tomadas no brainstorming. Nunca supõe: emite erro quando falta uma seção
essencial e marca `[NÃO DEFINIDO: …]` quando falta um dado pontual.

O escopo do incremento é derivado do cruzamento entre as seções do documento —
roadmap, componentes, modelagem, estrutura e fluxos —, e os passos são derivados da stack
declarada. Por isso funciona para qualquer stack, sem assumir nada.

Emite de 3 a 4 arquivos em `docs/plans/`:

| Arquivo | Condição |
|---------|----------|
| `incremento-N-visao-geral.md` | sempre |
| `incremento-N-backend.md` | subseção Backend tem conteúdo |
| `incremento-N-frontend.md` | subseção Frontend tem conteúdo |
| `incremento-N-testes.md` | incremento introduz código a testar |

Para CLI, API ou worker — que não têm camada de frontend — são 3 arquivos, não 4.

### `/finance-app-implementation-planner "<caminho> <n>"`

Versão legada, **específica do projeto finance-app**. Mantida porque consome um
documento de arquitetura escrito à mão, não gerado pelo `architecture-generator`,
e carrega convenções específicas (monetário como string, `StrEnum`, SQLAlchemy
2.0, React Query, Vitest).

Não aplique a outros documentos.

---

## Estrutura

Três categorias, com mecânicas distintas:

```
.claude/
├── skills/       slash commands invocáveis por você
│   └── <nome>/SKILL.md
├── agents/       subagentes com instruções próprias
│   └── <nome>.md
└── references/   templates lidos por path
    └── <nome>.md
```

| Diretório | Como funciona | Como editar |
|-----------|---------------|-------------|
| `skills/` | vira `/nome-do-slug`. `disable-model-invocation: true` impede que o Claude invoque sozinho | frontmatter: `name`, `description`, `argument-hint`, `allowed-tools` |
| `agents/` | subagente. Só a skill `implementation-planner` o usa, via `context: fork`; o do finance-app é chamado à parte | corpo do arquivo |
| `references/` | não é invocável; é lido por path via `Read` | corpo do arquivo |

O layout `skills/<nome>/SKILL.md` é o suportado. Arquivo `.md` solto direto em
`skills/` **não carrega** — a skill precisa do subdiretório com `SKILL.md`.

### Inventário

| Slash command | Agente | Referência |
|---------------|--------|------------|
| `/architecture-generator` | — | — |
| `/implementation-planner` | `agents/implementation-planner.md` | `references/implementation-plan-templates.md` |
| `/finance-app-implementation-planner` | `agents/finance-app-implementation-planner.md` | `references/finance-app-plan-templates.md` |

---

## Instalação em um projeto

As skills são instaladas **por projeto**, não globalmente. Os comandos abaixo baixam
os arquivos do GitHub para o `.claude/` do projeto atual. Rode-os **na raiz do
projeto**.

### Arquitetura + planos

```bash
tmp="$(mktemp -d)" && git clone --depth 1 https://github.com/kevenaugusto/claude-utils.git "$tmp" && \
mkdir -p .claude/skills .claude/agents .claude/references && \
cp -R "$tmp/.claude/skills/architecture-generator" "$tmp/.claude/skills/implementation-planner" .claude/skills/ && \
cp "$tmp/.claude/agents/implementation-planner.md" .claude/agents/ && \
cp "$tmp/.claude/references/implementation-plan-templates.md" .claude/references/
```

### Só a arquitetura

```bash
tmp="$(mktemp -d)" && git clone --depth 1 https://github.com/kevenaugusto/claude-utils.git "$tmp" && \
mkdir -p .claude/skills && \
cp -R "$tmp/.claude/skills/architecture-generator" .claude/skills/
```

Depois, abra uma sessão nova do Claude Code no projeto para os slash commands
aparecerem.

Rodar os comandos de novo atualiza a instalação e **substitui** esses arquivos,
inclusive ajustes locais.

---

## Notas de manutenção

**Resolução de seções por título.** O `implementation-planner` localiza as seções
pelo título completo, sem fallback por posição. O gerador escreve sempre as 12
seções e marca `Não se aplica: <motivo>` no que não couber ao projeto. Renomear um
título no gerador exige atualizar o agente. Referências por número quebram em
silêncio — foi o que aconteceu no planner do finance-app, que lia a Seção 8 enquanto
o gerador escrevia o roadmap na Seção 10.

**Isolamento entre workflows.** Os workflows genéricos não referenciam nada do
finance-app. Ao escrever nesses arquivos, não use conhecimento de outro projeto
como exemplo: o guardião é o auto-check do agente, que exige que nenhuma stack
não declarada no documento lido apareça no plano.

**Regenerar.** O `/architecture-generator` pede autorização antes de sobrescrever um
documento existente. O `/implementation-planner` não sobrescreve: se já houver
planos do incremento, mova ou remova os arquivos antes de rodar de novo.

**Convenções técnicas** — thresholds de cobertura, serialização de valores
monetários, StrEnum, escolha de ORM — nos arquivos do finance-app são específicas
daquele projeto e não valem para os workflows genéricos.
