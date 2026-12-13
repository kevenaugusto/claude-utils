# Templates de Planos de Implementação

> **Documento de referência** — não é invocável. Lido por path pelo agente
> `agents/implementation-planner.md` (templates A, B, C, D).
>
> ⚠️ **Regra de preenchimento:** não copie conteúdo de outros projetos.
> Preencha **exclusivamente** a partir do documento de arquitetura informado.
> Todo marcador `<...>` deve ser substituído por valor real extraído da
> arquitetura — nunca por suposição, palpite ou stack suposta.

---

As seções citadas pelo nome são as do documento de arquitetura. A resolução delas e a
regra para dado ausente estão no agente (seções "Resolução e Extração de Seções" e "Dados
Ausentes e Erros").

---

## A — `incremento-N-visao-geral.md`

> Alinhado à arquitetura em `docs/architecture/<projeto>-architecture.md`.
> Objetivo do incremento: <foco declarado na tabela de Roadmap de Incrementos>.

---

### 0. Decisões técnicas adotadas

Extrair de Stack Tecnológica e de Decisões Arquiteturais e Trade-offs.
Convenção ausente na arquitetura segue a regra de dado ausente do agente.

| Tema | Decisão | Por quê |
|------|---------|---------|
| <extrair de Stack Tecnológica> | <valor literal> | <justificativa literal da arquitetura> |
| <extrair de Decisões Arquiteturais e Trade-offs> | <valor literal> | <trade-off declarado> |

---

### 1. Divisão do plano

| Arquivo | Conteúdo |
|---------|----------|
| `incremento-N-visao-geral.md` (este) | Escopo, decisões, sequência, DoD |
| `incremento-N-backend.md` | <ou "omitido — sem camada de backend"> |
| `incremento-N-frontend.md` | <ou "omitido — sem camada de frontend"> |
| `incremento-N-testes.md` | <ou "omitido — sem código a testar"> |

---

### 2. Escopo do incremento

Resultado do cruzamento de escopo. **Esta é a seção mais
importante** — é a fronteira do que será feito.

**Componentes necessários** (de Componentes e Responsabilidades, cruzados com os entregáveis de Roadmap de Incrementos):
- `<nome do componente>` — <responsabilidade, como consta em Componentes e Responsabilidades>

**Entidades envolvidas** (de Modelagem de Dados, apenas as tocadas pelos componentes acima):
- `<Entidade>` — <campos-chave e relações declaradas em Modelagem de Dados>

**Arquivos de destino** (de Estrutura do Projeto):
```
<caminhos literais extraídos da árvore de Estrutura do Projeto>
```

**Entregáveis declarados no roadmap** (Roadmap de Incrementos):
- <entregável, copiado literalmente>

**Fluxos do incremento** (de Fluxos de Integração):
- `<nome do fluxo>` — <passos cobertos neste incremento>

**Lacunas** — dados não definidos, seções ausentes e entregáveis sem componente:
- <lacuna, ou "nenhuma">

---

### 3. Sequência global de execução

1. **Dados** — <entidades e migrações deste incremento>
2. **Backend** — <componentes de Componentes (Backend); omitir a linha se não houver>
3. **Frontend** — <componentes de Componentes (Frontend); omitir a linha se não houver>
4. **Integração** — <como as pontas se conectam>
5. **Validação** — <como verificar, conforme comandos de Stack Tecnológica>

> **Justificativa da ordem:** <por que dados antes da API, conforme as
> dependências declaradas em Roadmap de Incrementos>.

---

### 4. O que fica explicitamente de fora

Incrementos N+1 em diante, conforme a tabela de Roadmap de Incrementos:
- <foco do incremento seguinte>
- <foco do incremento posterior>

Itens TBD de Decisões Pendentes:
- <item TBD que afeta este incremento>

---

### 5. Definition of Done

Critérios mensuráveis, derivados do escopo:
- [ ] <entidade X criada com os campos declarados em Modelagem de Dados>
- [ ] <componente Y responde conforme Componentes e Responsabilidades>
- [ ] <validação Z passa>
- [ ] <build/teste passa, comando conforme Stack Tecnológica>

---

### 6. Próximos passos

Liste apenas os arquivos gerados:

1. Executar `incremento-N-backend.md`
2. Executar `incremento-N-frontend.md`
3. Implementar testes conforme `incremento-N-testes.md`

---

### 7. Observações

> Não constam na arquitetura. São pontos de atenção do planejamento, para você
> avaliar; não fazem parte do escopo.

- <risco ou cuidado identificado, ou "nenhuma">

---

## B — `incremento-N-backend.md`

> Parte do plano do Incremento N. Visão geral em `incremento-N-visao-geral.md`.
>
> **Omitir este arquivo** se a subseção Backend de Componentes não tiver conteúdo.

---

### 1. Stack e decisões

Extrair literalmente de Stack Tecnológica. Não assumir versões nem ferramentas.

- Runtime: <de Stack Tecnológica>
- Gerenciador de dependências: <de Stack Tecnológica>
- Camada HTTP: <de Stack Tecnológica>
- Persistência / ORM: <de Stack Tecnológica>
- Migrações: <de Stack Tecnológica>
- Validação: <de Stack Tecnológica>

Convenções não funcionais de Decisões Arquiteturais e Trade-offs que afetam o backend:
- <convenção, copiada literalmente>

---

### 2. Estrutura de arquivos a criar

Subtree de Estrutura do Projeto, filtrado pelo escopo do incremento. **Copiar os paths
literais da arquitetura**, não inventar uma estrutura convencional.

```
<tree extraído de Estrutura do Projeto, com apenas os paths do escopo>
```

---

### 3. Passo a passo

Cada passo deriva da stack de Stack Tecnológica e de um componente de Componentes (Backend).

### Passo 1 — <etapa derivada da stack>

- Objetivo: <o que este passo entrega>
- Comando(s): <comandos reais daquela stack, extraídos ou derivados de Stack Tecnológica>
- Arquivos: <paths literais>
- Critério de aceite: <verificável>

### Passo 2 — <etapa>

<mesma estrutura>

### Passo N — <etapa>

<mesma estrutura>

> A quantidade de passos é determinada pelo escopo do incremento, não fixa.

---

### 4. Componentes do incremento

De Componentes (Backend), apenas os do cruzamento.

### `<NomeDoComponente>`

- Responsabilidade: <literal de Componentes e Responsabilidades>
- Interfaces expostas: <endpoints, signatures ou eventos — como Componentes e Responsabilidades definir>
- Dependências: <outros componentes do incremento>
- Arquivos: <paths literais de Estrutura do Projeto>

---

### 5. Entidades e persistência

De Modelagem de Dados, apenas as do escopo.

### `<Entidade>`

| Campo | Tipo | Constraints |
|-------|------|-------------|
| <campo> | <tipo> | <null/not null/unique/default> |

- Relações: <FKs, com cardinalidade>
- Enums: <valores literais>
- Migração: <nome do arquivo de migração conforme convenção de Stack Tecnológica>

---

### 6. Fluxos do incremento

Dos Fluxos de Integração, apenas os passos que envolvem o backend.

### `<Nome do Fluxo>`

- Passos cobertos: <passos do fluxo neste incremento>
- Casos de borda: <literais do documento>
- Critérios de aceite: <literais do documento>

---

### 7. Segurança e observabilidade

| Requisito | Origem | Onde aplicar |
|-----------|--------|--------------|
| <requisito> | <Segurança e Conformidade, ou Observabilidade> | <componente ou passo> |

---

### 8. Definition of Done (backend)

- [ ] <entidades persistidas conforme Modelagem de Dados>
- [ ] <componentes de Componentes (Backend) respondendo>
- [ ] <critérios de aceite dos fluxos atendidos>
- [ ] <validação automatizada passa>

---

### 9. Riscos do backend

| Risco | Mitigação |
|-------|-----------|
| <extrair de Riscos e Mitigações da arquitetura, filtrado> | <...> |

---

## C — `incremento-N-frontend.md`

> Parte do plano do Incremento N. Visão geral em `incremento-N-visao-geral.md`.
>
> **Omitir este arquivo** se a subseção Frontend de Componentes não tiver conteúdo.

---

### 1. Stack e decisões

- Framework: <de Stack Tecnológica>
- Roteamento: <de Stack Tecnológica>
- Gerenciamento de estado: <de Stack Tecnológica>
- Cliente HTTP: <de Stack Tecnológica>
- Build: <de Stack Tecnológica>

Convenções de Decisões Arquiteturais e Trade-offs que afetam o frontend:
- <convenção, copiada literalmente>

---

### 2. Estrutura de arquivos a criar

Subtree de Estrutura do Projeto, filtrado. Paths literais.

```
<tree de Estrutura do Projeto>
```

---

### 3. Passo a passo

### Passo 1 — <etapa derivada da stack>

- Objetivo: <...>
- Comando(s): <...>
- Arquivos: <paths literais>
- Critério de aceite: <...>

---

### 4. Componentes do incremento

De Componentes (Frontend), apenas os do escopo.

### `<NomeDoComponente>`

- Responsabilidade: <literal de Componentes e Responsabilidades>
- Rotas / entradas: <...>
- Dependências de dados: <endpoints ou hooks, conforme Componentes e Responsabilidades>
- Arquivos: <paths literais>

---

### 5. Fluxos do incremento

Dos Fluxos de Integração, apenas os passos que envolvem o frontend.

### `<Nome do Fluxo>`

- Passos cobertos: <passos do fluxo neste incremento>
- Casos de borda: <literais do documento>
- Critérios de aceite: <literais do documento>

---

### 6. Segurança e observabilidade

| Requisito | Origem | Onde aplicar |
|-----------|--------|--------------|
| <requisito> | <Segurança e Conformidade, ou Observabilidade> | <componente ou passo> |

---

### 7. Definition of Done (frontend)

- [ ] <build passa, comando de Stack Tecnológica>
- [ ] <componentes de Componentes (Frontend) funcionais>
- [ ] <formatação e tipos alinhados ao contrato da API>
- [ ] <critérios de aceite dos fluxos atendidos>

---

### 8. Riscos do frontend

| Risco | Mitigação |
|-------|-----------|
| <extrair de Riscos e Mitigações> | <...> |

---

## D — `incremento-N-testes.md`

> Baseado em `incremento-N-backend.md` e `incremento-N-frontend.md`.
>
> **Omitir** se o incremento não introduz código a testar.

---

### 1. Escopo e decisão

**O que testar** — apenas módulos com lógica pura ou efeito verificável:
- <módulo> — <por que é testável>
- <módulo> — <...>

**O que não testar unitariamente** — validado em compilação ou integração:
- <tipos, constantes, wiring>

**Justificativa:** <por que esta pirâmide para este projeto>

---

### 2. Ferramentas

**Derivadas de Stack Tecnológica** — não copiar as de outro projeto.

| Ferramenta | Papel |
|------------|-------|
| <framework de teste declarado em Stack Tecnológica> | <...> |
| <auxiliar, se declarado> | <...> |

---

### 3. Cenários por módulo

Para cada módulo testável do plano, incluindo os casos de borda e critérios de aceite
dos fluxos do incremento:

### `<Módulo>`

| Entrada | Resultado esperado | Cobertura |
|---------|--------------------|-----------|
| <caso> | <...> | <...> |

- Casos de borda: <...>
- Casos de erro: <...>

---

### 4. Configuração

Arquivos de configuração de teste, com os valores que a arquitetura definir.

- Localização: `<paths>`
- Comando de execução: `<comando de Stack Tecnológica>`
- Cobertura mínima: `<valor declarado na arquitetura>`

---

### 5. Definition of Done (testes)

- [ ] <todos os módulos de "Escopo e decisão" testados>
- [ ] <comando de "Configuração" passa>
- [ ] <relatório de cobertura gerado>