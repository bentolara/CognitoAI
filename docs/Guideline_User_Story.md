# Guideline de User Story - CognitoAI

## Sumário Executivo

Este documento define os padrões para criação, escrita e gerenciamento de User Stories no projeto CognitoAI. Estabelece formato, estrutura e boas práticas para garantir clareza, testabilidade e valor de negócio em cada história.

## Objetivos

- Padronizar escrita de User Stories
- Garantir compreensão clara dos requisitos
- Facilitar estimativas e planejamento
- Assegurar testabilidade e aceitação
- Promover foco no valor para o usuário

## O que é uma User Story?

Uma User Story é uma descrição curta e simples de uma funcionalidade contada da perspectiva do usuário. Ela captura **quem**, **o que** e **por quê** de um requisito de forma concisa.

### Características INVEST

Toda User Story deve ser:

- **I**ndependent (Independente): Pode ser desenvolvida separadamente
- **N**egotiable (Negociável): Detalhes podem ser discutidos
- **V**aluable (Valiosa): Entrega valor ao usuário/negócio
- **E**stimable (Estimável): Complexidade pode ser avaliada
- **S**mall (Pequena): Cabe em um sprint
- **T**estable (Testável): Critérios de aceitação claros

## Formato Padrão

### Template Base

```
Como [tipo de usuário],
Eu quero [realizar alguma ação],
Para que [obter algum benefício/valor].
```

### Exemplos

**Exemplo 1 - Autenticação**:
```
Como usuário do sistema,
Eu quero fazer login com email e senha,
Para que eu possa acessar minhas informações pessoais de forma segura.
```

**Exemplo 2 - Feature de Negócio**:
```
Como gerente de vendas,
Eu quero visualizar um dashboard com métricas de performance,
Para que eu possa acompanhar o desempenho da minha equipe em tempo real.
```

**Exemplo 3 - Funcionalidade Técnica**:
```
Como desenvolvedor,
Eu quero ter logs estruturados de todas as requisições,
Para que eu possa debugar problemas em produção mais rapidamente.
```

## Estrutura Completa de uma User Story

### 1. Título

**Formato**: `[ID] - [Ação] [Objeto]`

**Exemplos**:
- `US-001 - Implementar login de usuário`
- `US-045 - Adicionar filtros no relatório de vendas`
- `US-123 - Exportar dados para CSV`

**Diretrizes**:
- Começar com verbo no infinitivo
- Ser específico e descritivo
- Máximo 80 caracteres
- Usar linguagem do domínio de negócio

### 2. Descrição (Narrativa)

Usar o formato "Como/Eu quero/Para que" conforme template base.

**Dicas**:
- Identificar claramente o tipo de usuário/persona
- Descrever a ação desejada
- Explicar o benefício/valor

### 3. Critérios de Aceitação

**Formato**: Gherkin (Given-When-Then)

```gherkin
Critério 1: Login bem-sucedido
  Dado que sou um usuário cadastrado
  Quando eu informo email e senha corretos
  Então devo ser redirecionado para o dashboard
  E devo ver uma mensagem "Bem-vindo de volta!"

Critério 2: Login com credenciais inválidas
  Dado que sou um usuário cadastrado
  Quando eu informo email ou senha incorretos
  Então devo ver uma mensagem de erro
  E devo permanecer na tela de login
  E não devo ser autenticado

Critério 3: Validação de campos
  Dado que estou na tela de login
  Quando eu deixo o campo de email vazio
  Então devo ver a mensagem "Email é obrigatório"
  E o botão de login deve estar desabilitado
```

**Características dos Critérios**:
- Específicos e mensuráveis
- Testáveis (manual ou automaticamente)
- Sem ambiguidades
- Cobrem casos de sucesso e erro
- Incluem validações e edge cases

### 4. Informações Adicionais

#### Notas Técnicas
```
- Usar JWT para gerenciamento de sessão
- Hash de senha com bcrypt
- Timeout de sessão: 24 horas
- Rate limiting: 5 tentativas por minuto
```

#### Dependências
```
- Depende de: US-050 (API de autenticação)
- Bloqueia: US-125 (Reset de senha)
```

#### Design/Mockups
```
- Figma: [Link para mockup]
- Protótipo: [Link para protótipo interativo]
```

#### Dados de Teste
```
- Usuário teste: test@exemplo.com / senha123
- Caso de erro: invalid@exemplo.com / senhaerrada
```

### 5. Definition of Done

Checklist de itens que devem estar completos:

```
- [ ] Código desenvolvido e comitado
- [ ] Code review aprovado por 2 desenvolvedores
- [ ] Testes unitários escritos (cobertura > 80%)
- [ ] Testes de integração passando
- [ ] Documentação atualizada
- [ ] Critérios de aceitação validados
- [ ] Deploy em ambiente de homologação
- [ ] Aprovado pelo Product Owner
- [ ] Sem bugs críticos conhecidos
- [ ] Performance validada
```

## Tipos de User Stories

### 1. User Stories Funcionais

Focadas em funcionalidades visíveis ao usuário.

**Exemplo**:
```
Como cliente,
Eu quero adicionar produtos ao carrinho de compras,
Para que eu possa comprar múltiplos itens de uma vez.
```

### 2. User Stories Técnicas

Melhorias técnicas que beneficiam desenvolvimento futuro.

**Exemplo**:
```
Como desenvolvedor,
Eu quero refatorar o módulo de pagamentos,
Para que o código seja mais manutenível e testável.
```

**Nota**: Technical stories devem explicar o valor de negócio indireto.

### 3. Spikes (Investigação)

Para pesquisa e prova de conceito.

**Exemplo**:
```
Como tech lead,
Eu quero investigar a viabilidade de usar GraphQL,
Para que possamos decidir se vale migrar da API REST.
```

**Características**:
- Time-boxed (máximo 2-3 dias)
- Resultado: Documento com achados e recomendação
- Não produz código de produção

### 4. Bug Fixes

Correções de defeitos.

**Formato**:
```
Como [usuário afetado],
Eu preciso que [comportamento incorreto] seja corrigido,
Para que [impacto seja resolvido].

Bug: [Descrição do comportamento incorreto]
Comportamento esperado: [Como deveria funcionar]
Steps to reproduce: [Passos para reproduzir]
```

## Estimativas

### Story Points

**Escala Fibonacci**: 1, 2, 3, 5, 8, 13, 21

**Referência**:

| Pontos | Complexidade | Tempo Aprox. | Exemplo |
|--------|--------------|--------------|---------|
| 1 | Trivial | 2-4h | Ajuste de texto, correção de typo |
| 2 | Muito Simples | 4h-1d | Campo novo em formulário |
| 3 | Simples | 1-2d | CRUD básico |
| 5 | Média | 2-3d | Integração com API externa |
| 8 | Complexa | 3-5d | Feature com lógica de negócio complexa |
| 13 | Muito Complexa | 1 semana | Módulo completo |
| 21+ | Extrema | > 1 semana | **DEVE SER QUEBRADA** |

**Critérios para Estimativa**:
- Complexidade técnica
- Incerteza/risco
- Esforço necessário
- Quantidade de trabalho
- Dependências

### Planning Poker

**Processo**:
1. Product Owner apresenta a história
2. Equipe faz perguntas para esclarecer
3. Cada membro escolhe uma carta (1, 2, 3, 5, 8, 13, 21)
4. Todos revelam simultaneamente
5. Discutem divergências
6. Votam novamente até convergir

**Dicas**:
- Não estimar em horas, usar story points
- Comparar com histórias anteriores
- Maior valor = maior incerteza = precisa quebrar
- Consenso é importante

## Priorização

### Critérios de Priorização

**1. Valor de Negócio** (0-10):
- Impacto em receita
- Satisfação do cliente
- Vantagem competitiva

**2. Urgência** (0-10):
- Prazo de mercado
- Dependência de outras iniciativas
- Pressão de stakeholders

**3. Risco** (0-10):
- Complexidade técnica
- Incerteza de requisitos
- Dependências externas

**4. Esforço** (Story Points):
- Menor esforço = maior prioridade (se valor alto)

### Fórmula de Priorização

```
Prioridade = (Valor × Urgência) / (Esforço × Risco)
```

**Quanto maior o número, maior a prioridade.**

### Framework MoSCoW

- **Must Have**: Crítico para o release
- **Should Have**: Importante mas não crítico
- **Could Have**: Desejável se houver tempo
- **Won't Have**: Fora do escopo atual

## Hierarquia de Trabalho

### Estrutura

```
Tema
  └── Épico
        └── Feature
              └── User Story
                    └── Task/Subtask
```

### Definições

**Tema**:
- Objetivo de negócio alto nível
- Exemplo: "Melhorar experiência de checkout"

**Épico**:
- Grande corpo de trabalho (3-6 meses)
- Quebrado em múltiplas features
- Exemplo: "Sistema de pagamentos completo"

**Feature**:
- Conjunto de funcionalidades relacionadas (2-4 sprints)
- Exemplo: "Integração com PayPal"

**User Story**:
- Unidade de trabalho entregável (1 sprint)
- Exemplo: "Processar pagamento via PayPal"

**Task**:
- Trabalho técnico específico (horas/dias)
- Exemplo: "Criar endpoint de callback do PayPal"

## Quebra de User Stories

### Quando Quebrar?

- Story maior que 8 pontos
- Não cabe em um sprint
- Múltiplos critérios de aceitação não relacionados
- Diferentes personas envolvidas

### Técnicas de Quebra

**1. Por Workflow/Passos**:
```
Original: "Implementar processo de compra completo"
Quebra:
  - Adicionar item ao carrinho
  - Revisar itens do carrinho
  - Inserir dados de pagamento
  - Confirmar pedido
```

**2. Por Regras de Negócio**:
```
Original: "Calcular desconto no checkout"
Quebra:
  - Aplicar desconto por cupom
  - Aplicar desconto por quantidade
  - Aplicar desconto por fidelidade
```

**3. Por CRUD**:
```
Original: "Gerenciar produtos"
Quebra:
  - Criar produto
  - Listar produtos
  - Editar produto
  - Excluir produto
```

**4. Por Critérios de Aceitação**:
```
Original: "Implementar busca de produtos"
Quebra:
  - Busca por nome
  - Busca por categoria
  - Busca com filtros
  - Ordenação de resultados
```

**5. Por Happy Path vs. Edge Cases**:
```
Primeira história: Fluxo feliz (caminho principal)
Histórias seguintes: Validações, erros, edge cases
```

## Gestão do Backlog

### Refinement (Grooming)

**Frequência**: Semanal (1h)

**Objetivos**:
- Esclarecer histórias futuras
- Adicionar critérios de aceitação
- Estimar complexidade
- Identificar dependências
- Quebrar histórias grandes

**Participantes**:
- Product Owner
- Scrum Master
- Development Team
- UX/UI (quando necessário)

### Estados de uma User Story

```
New → Backlog → Ready → In Progress → In Review → 
Testing → Done → Accepted
```

**Definições**:

- **New**: Criada mas não refinada
- **Backlog**: Em fila para refinamento
- **Ready**: Atende Definition of Ready
- **In Progress**: Desenvolvimento ativo
- **In Review**: Code review
- **Testing**: QA testando
- **Done**: Atende Definition of Done
- **Accepted**: Aprovada pelo PO

## Definition of Ready (DoR)

História pronta para desenvolvimento quando:

```
- [ ] Título claro e descritivo
- [ ] Narrativa no formato padrão
- [ ] Critérios de aceitação definidos
- [ ] Estimada pela equipe
- [ ] Priorizada no backlog
- [ ] Sem dependências bloqueantes
- [ ] Mockups/designs aprovados (se aplicável)
- [ ] APIs/contratos definidos (se aplicável)
- [ ] Dados de teste identificados
- [ ] Compreendida pela equipe
```

## Definition of Done (DoD)

História completa quando:

```
- [ ] Código desenvolvido
- [ ] Critérios de aceitação atendidos
- [ ] Code review aprovado (mínimo 2 aprovadores)
- [ ] Testes unitários escritos e passando
- [ ] Testes de integração passando
- [ ] Cobertura de testes > 80%
- [ ] Sem code smells críticos (SonarQube)
- [ ] Documentação atualizada
- [ ] Deploy em ambiente de teste
- [ ] Testes exploratórios realizados
- [ ] Aprovado pelo Product Owner
- [ ] Sem bugs críticos ou bloqueantes
- [ ] Performance aceitável
- [ ] Acessibilidade validada (se UI)
```

## Boas Práticas

### Do's (Faça)

✅ **Escreva na perspectiva do usuário**
- Foque no "quem", "o que" e "por quê"

✅ **Seja específico**
- Evite ambiguidades e termos vagos

✅ **Mantenha pequeno**
- Uma história = um sprint

✅ **Inclua critérios claros**
- Testáveis e mensuráveis

✅ **Colabore**
- Envolva PO, dev e QA na criação

✅ **Use exemplos**
- Dados concretos ajudam na compreensão

✅ **Atualize regularmente**
- Refine conforme aprende

### Don'ts (Não Faça)

❌ **Não escreva tarefas técnicas como histórias**
- Errado: "Criar tabela no banco de dados"
- Certo: "Armazenar preferências do usuário"

❌ **Não inclua detalhes de implementação**
- Deixe a equipe decidir o "como"

❌ **Não crie histórias genéricas**
- Errado: "Como usuário, eu quero usar o sistema"

❌ **Não esqueça o valor de negócio**
- Sempre explique o "para que"

❌ **Não deixe dependências implícitas**
- Documente todas as dependências

❌ **Não estime sozinho**
- Use a sabedoria coletiva da equipe

## Templates e Exemplos

### Template Completo

```markdown
# [ID] - [Título da História]

## Narrativa
Como [tipo de usuário],
Eu quero [realizar ação],
Para que [obter benefício].

## Critérios de Aceitação

### Critério 1: [Nome]
Dado que [contexto inicial]
Quando [ação executada]
Então [resultado esperado]

### Critério 2: [Nome]
Dado que [contexto inicial]
Quando [ação executada]
Então [resultado esperado]

## Informações Adicionais

### Notas Técnicas
- [Considerações técnicas importantes]

### Dependências
- Depende de: [IDs de histórias]
- Bloqueia: [IDs de histórias]

### Design
- Mockup: [Link]
- Protótipo: [Link]

### Dados de Teste
- [Cenários e dados para teste]

## Definition of Done
- [ ] Item 1
- [ ] Item 2
...
```

### Exemplo Completo - Feature de E-commerce

```markdown
# US-234 - Adicionar produtos ao carrinho

## Narrativa
Como cliente do e-commerce,
Eu quero adicionar produtos ao meu carrinho de compras,
Para que eu possa comprar múltiplos itens em uma única transação.

## Critérios de Aceitação

### Critério 1: Adicionar produto com sucesso
Dado que estou visualizando um produto disponível
Quando eu clico no botão "Adicionar ao Carrinho"
Então o produto deve ser adicionado ao carrinho
E devo ver uma notificação "Produto adicionado com sucesso"
E o contador do carrinho deve ser incrementado

### Critério 2: Adicionar produto sem estoque
Dado que estou visualizando um produto sem estoque
Quando eu tento adicionar ao carrinho
Então devo ver uma mensagem "Produto indisponível"
E o produto não deve ser adicionado ao carrinho

### Critério 3: Adicionar quantidade específica
Dado que estou na página do produto
Quando eu seleciono quantidade "3"
E clico em "Adicionar ao Carrinho"
Então 3 unidades devem ser adicionadas
E o total do carrinho deve refletir a quantidade

### Critério 4: Limite de quantidade
Dado que estou adicionando um produto
Quando eu tento adicionar mais que o estoque disponível
Então devo ver mensagem "Apenas X unidades disponíveis"
E apenas a quantidade disponível deve ser adicionada

## Informações Adicionais

### Notas Técnicas
- Validar estoque em tempo real antes de adicionar
- Usar API: POST /api/cart/items
- Cache de carrinho: 24 horas
- Limite máximo: 99 unidades por produto

### Dependências
- Depende de: US-220 (API de carrinho)
- Depende de: US-225 (Verificação de estoque)

### Design
- Mockup: https://figma.com/file/xxx
- Interação: Animação de "adicionar"

### Dados de Teste
- Produto disponível: ID 12345 (estoque: 50)
- Produto sem estoque: ID 67890 (estoque: 0)
- Produto estoque baixo: ID 11111 (estoque: 2)

## Definition of Done
- [ ] Código desenvolvido e comitado
- [ ] Code review aprovado
- [ ] Testes unitários (cobertura > 80%)
- [ ] Testes de integração com API
- [ ] Teste de UI automatizado
- [ ] Validação de estoque funcionando
- [ ] Animações suaves
- [ ] Performance < 200ms
- [ ] Testado em Chrome, Firefox, Safari
- [ ] Aprovado pelo PO
```

## Checklist para User Stories

- [ ] Segue formato "Como/Eu quero/Para que"
- [ ] Título claro e descritivo
- [ ] Atende critérios INVEST
- [ ] Critérios de aceitação em formato Given-When-Then
- [ ] Todos os cenários cobertos (sucesso, erro, edge cases)
- [ ] Estimada pela equipe
- [ ] Priorizada adequadamente
- [ ] Dependências identificadas
- [ ] Design/mockups anexados (se aplicável)
- [ ] Dados de teste especificados
- [ ] DoD definido e compreendido
- [ ] Valor de negócio claro

## Ferramentas Recomendadas

- **Jira**: Gestão completa de user stories
- **Azure DevOps**: Alternativa enterprise
- **Trello**: Simples e visual
- **Linear**: Moderno e rápido
- **Shortcut (ex-Clubhouse)**: Focado em desenvolvimento

## Referências

- User Stories Applied - Mike Cohn
- Agile Estimating and Planning - Mike Cohn
- The Art of Agile Development - James Shore

---

**Versão**: 1.0  
**Data**: 2026-01-16  
**Mantido por**: Product Team CognitoAI
