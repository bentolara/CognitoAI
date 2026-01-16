# Guideline Executivo - CognitoAI

## Sumário Executivo

Este documento estabelece as diretrizes executivas e de gestão para o projeto CognitoAI. Define os processos de tomada de decisão, metodologias de desenvolvimento, métricas de acompanhamento e práticas de governança que guiam a execução do projeto.

## Objetivos

- Estabelecer processos claros de gestão e execução
- Definir métricas e KPIs para acompanhamento
- Garantir alinhamento entre equipe técnica e stakeholders
- Promover eficiência e qualidade na entrega
- Facilitar tomada de decisões informadas

## Metodologia de Desenvolvimento

### Framework Ágil

O projeto CognitoAI adota **Scrum** como framework principal, com adaptações conforme necessário.

#### Papéis e Responsabilidades

**Product Owner (PO)**:
- Definir e priorizar o Product Backlog
- Aceitar ou rejeitar entregas
- Representar stakeholders e usuários
- Definir visão e roadmap do produto
- Participar de Sprint Planning e Review

**Scrum Master (SM)**:
- Facilitar cerimônias Scrum
- Remover impedimentos
- Proteger a equipe de interrupções
- Promover melhoria contínua
- Garantir conformidade com processo

**Development Team**:
- Estimar e planejar sprints
- Desenvolver com qualidade
- Auto-organização e colaboração
- Participar ativamente de todas as cerimônias
- Comprometer-se com metas do sprint

**Tech Lead**:
- Decisões arquiteturais e técnicas
- Code reviews críticos
- Mentoria técnica da equipe
- Alinhamento com padrões de qualidade

**UX/UI Designer**:
- Design de interfaces e experiências
- Validação com usuários
- Manutenção do design system
- Colaboração estreita com desenvolvimento

### Cerimônias Scrum

#### Sprint Planning (Início do Sprint)

**Duração**: 2h para sprint de 2 semanas

**Objetivos**:
- Definir objetivo do sprint
- Selecionar itens do backlog
- Quebrar em tarefas
- Estimar capacidade da equipe

**Saídas**:
- Sprint Goal
- Sprint Backlog
- Tarefas estimadas

#### Daily Standup (Diário)

**Duração**: 15 minutos

**Formato**:
- O que fiz ontem?
- O que farei hoje?
- Há impedimentos?

**Regras**:
- Sempre no mesmo horário
- Toda a equipe presente
- Discussões detalhadas após a reunião

#### Sprint Review (Fim do Sprint)

**Duração**: 1h para sprint de 2 semanas

**Objetivos**:
- Demonstrar trabalho concluído
- Coletar feedback
- Ajustar backlog se necessário

**Participantes**:
- Equipe completa
- Stakeholders
- Product Owner

#### Sprint Retrospective (Fim do Sprint)

**Duração**: 1h para sprint de 2 semanas

**Formato**:
- O que funcionou bem?
- O que pode melhorar?
- Ações de melhoria

**Saídas**:
- Action items para próximo sprint
- Melhorias de processo

#### Backlog Refinement (Semanal)

**Duração**: 1h

**Objetivos**:
- Refinar histórias futuras
- Esclarecer requisitos
- Estimar complexidade
- Identificar dependências

### Duração de Sprints

- **Padrão**: 2 semanas
- **Início**: Segunda-feira
- **Término**: Sexta-feira (da segunda semana)

### Estimativas

#### Planning Poker

**Escala Fibonacci**:
- 1, 2, 3, 5, 8, 13, 21

**Significado**:
- 1-2: Tarefas muito simples (horas)
- 3-5: Tarefas pequenas a médias (1-2 dias)
- 8: Tarefas grandes (3-4 dias)
- 13+: Muito grande, quebrar em menores

**Processo**:
1. PO apresenta história
2. Discussão de esclarecimentos
3. Votação simultânea
4. Discussão de divergências
5. Nova votação até consenso

### Velocity

- Calculado como média dos últimos 3 sprints
- Usado para planejamento de capacidade
- Revisado e ajustado regularmente

## Gestão de Backlog

### Priorização

**Método MoSCoW**:
- **Must Have**: Essencial para o release
- **Should Have**: Importante mas não essencial
- **Could Have**: Desejável se houver tempo
- **Won't Have**: Fora do escopo atual

**Critérios de Priorização**:
1. Valor de negócio
2. Urgência
3. Risco/dependências
4. Esforço estimado
5. ROI (Return on Investment)

### Estrutura do Backlog

```
Épicos
  ├── Features
  │     ├── User Stories
  │     │     ├── Tasks
  │     │     └── Subtasks
```

### Definition of Ready (DoR)

História está pronta quando:
- [ ] Título claro e descritivo
- [ ] Critérios de aceitação definidos
- [ ] Estimada pela equipe
- [ ] Sem dependências bloqueantes
- [ ] Design aprovado (se aplicável)
- [ ] Dados de teste disponíveis

### Definition of Done (DoD)

Tarefa está completa quando:
- [ ] Código desenvolvido
- [ ] Code review aprovado
- [ ] Testes unitários escritos e passando
- [ ] Testes de integração passando
- [ ] Documentação atualizada
- [ ] Deploy em ambiente de teste
- [ ] Aprovado pelo PO
- [ ] Sem débitos técnicos conhecidos

## Gestão de Riscos

### Identificação de Riscos

**Categorias**:
- Técnicos (arquitetura, tecnologia)
- Recursos (equipe, infraestrutura)
- Cronograma (prazos, dependências)
- Negócio (mercado, stakeholders)
- Qualidade (bugs, dívida técnica)

### Matriz de Riscos

| Probabilidade / Impacto | Baixo | Médio | Alto |
|-------------------------|-------|-------|------|
| **Alta**                | Médio | Alto  | Crítico |
| **Média**               | Baixo | Médio | Alto |
| **Baixa**               | Baixo | Baixo | Médio |

### Gestão de Riscos

**Para cada risco identificado**:
1. **Descrição**: O que é o risco?
2. **Probabilidade**: Baixa/Média/Alta
3. **Impacto**: Baixo/Médio/Alto
4. **Mitigação**: Ações preventivas
5. **Contingência**: Plano B se ocorrer
6. **Responsável**: Quem monitora

### Revisão de Riscos

- Revisão semanal em Planning/Refinement
- Atualização de status
- Novos riscos identificados
- Riscos resolvidos removidos

## Métricas e KPIs

### Métricas de Desenvolvimento

**Velocity**:
- Pontos entregues por sprint
- Tendência ao longo do tempo
- Meta: Estabilidade e previsibilidade

**Sprint Burndown**:
- Trabalho restante por dia
- Identificação de desvios precoce
- Meta: Tendência linear descendente

**Release Burndown**:
- Progresso em direção ao release
- Velocidade projetada vs. real
- Meta: Entrega no prazo

**Lead Time**:
- Tempo desde criação até produção
- Meta: < 2 sprints para histórias médias

**Cycle Time**:
- Tempo desde início até conclusão
- Meta: < 5 dias úteis

### Métricas de Qualidade

**Code Coverage**:
- Cobertura de testes
- Meta: > 80% para código crítico

**Defect Density**:
- Bugs por 1000 linhas de código
- Meta: < 0.5 bugs/KLOC

**Bug Escape Rate**:
- Bugs encontrados em produção
- Meta: < 5% de bugs em produção

**Technical Debt Ratio**:
- Débito técnico / Base de código
- Meta: < 5%

**Code Review Time**:
- Tempo para review de PR
- Meta: < 24 horas

### Métricas de Negócio

**Feature Adoption**:
- % de usuários usando nova feature
- Tracking nos primeiros 30 dias

**User Satisfaction (NPS)**:
- Net Promoter Score
- Meta: > 50

**Time to Market**:
- Tempo da ideia até produção
- Meta: Redução contínua

**ROI**:
- Retorno sobre investimento
- Calculado trimestralmente

### Dashboard Executivo

**Atualização**: Semanal

**Conteúdo**:
- Progresso do sprint atual
- Velocity trend
- Bugs críticos abertos
- Riscos críticos/altos
- Principais conquistas
- Bloqueios atuais

## Gestão de Mudanças

### Change Request Process

**Mudanças pequenas** (< 5 pontos):
1. Discussão com PO e Tech Lead
2. Aprovação verbal
3. Ajuste no backlog
4. Documentação no ticket

**Mudanças médias** (5-13 pontos):
1. Documentação formal
2. Análise de impacto
3. Aprovação do PO
4. Comunicação à equipe
5. Ajuste no roadmap

**Mudanças grandes** (> 13 pontos):
1. Documento de proposta de mudança
2. Análise de impacto detalhada
3. Apresentação para stakeholders
4. Aprovação formal
5. Revisão de roadmap e cronograma
6. Comunicação ampla

### Aprovações Necessárias

| Mudança | Aprovadores |
|---------|-------------|
| Requisitos funcionais | PO |
| Arquitetura | Tech Lead + PO |
| Design | UX Lead + PO |
| Cronograma | PO + Stakeholders |
| Orçamento | Stakeholders |

## Comunicação

### Matriz de Comunicação

| Stakeholder | Frequência | Canal | Conteúdo |
|-------------|-----------|-------|----------|
| Equipe Dev | Diária | Daily Standup | Status, bloqueios |
| Product Owner | Diária | Slack/Email | Decisões, dúvidas |
| Stakeholders | Semanal | Email Report | Progresso, riscos |
| C-Level | Quinzenal | Meeting | KPIs, ROI, roadmap |
| Usuários | Por release | Release Notes | Novidades, mudanças |

### Canais de Comunicação

**Slack/Teams**:
- Comunicação rápida
- Canais por time/projeto
- Notificações importantes

**Email**:
- Comunicação formal
- Decisões documentadas
- Relatórios

**Jira/Azure DevOps**:
- Gestão de trabalho
- Comentários técnicos
- Histórico de mudanças

**Confluence/Wiki**:
- Documentação
- Knowledge base
- ADRs

**Reuniões**:
- Decisões complexas
- Alinhamentos
- Workshops

## Gestão de Qualidade

### Code Review

**Obrigatório para**:
- Todos os pull requests
- Mínimo 2 aprovadores
- 1 deve ser senior/lead

**Checklist**:
- [ ] Funcionalidade correta
- [ ] Testes adequados
- [ ] Documentação atualizada
- [ ] Sem vulnerabilidades
- [ ] Performance aceitável
- [ ] Segue padrões do projeto

**SLA**: 24 horas úteis

### Testes

**Tipos obrigatórios**:
- Unitários (todas as features)
- Integração (APIs, serviços)
- End-to-End (fluxos críticos)

**Estratégia**:
- TDD para código crítico
- Coverage > 80%
- Testes automatizados em CI/CD
- Testes manuais exploratórios

### CI/CD

**Continuous Integration**:
- Build automático em cada commit
- Testes automatizados
- Code quality checks (SonarQube)
- Security scans

**Continuous Deployment**:
- Deploy automático em dev/test
- Deploy manual em staging/prod
- Rollback rápido se necessário
- Blue-green deployment

## Gestão de Releases

### Ciclo de Release

**Cadência**: A cada 4 sprints (8 semanas)

**Fases**:
1. **Planning** (Sprint N-4): Definir escopo
2. **Development** (Sprint N-3 a N-1): Desenvolvimento
3. **Stabilization** (Sprint N): Bug fixes, testes
4. **Release** (Final Sprint N): Deploy em produção

### Release Checklist

**1 semana antes**:
- [ ] Feature freeze
- [ ] Testes de regressão completos
- [ ] Performance testing
- [ ] Security audit
- [ ] Documentation review
- [ ] Release notes drafted

**No dia do release**:
- [ ] Backup de produção
- [ ] Deploy em horário de baixo tráfego
- [ ] Monitoramento ativo
- [ ] Smoke tests pós-deploy
- [ ] Comunicação aos usuários
- [ ] Equipe de plantão

**Pós-release**:
- [ ] Monitoramento de métricas
- [ ] Hotfix plan preparado
- [ ] Post-mortem se necessário
- [ ] Retrospectiva de release

## Gestão de Incidentes

### Severidade de Incidentes

**Severidade 1 (Crítico)**:
- Sistema completamente inoperante
- Perda de dados
- Vulnerabilidade de segurança crítica
- **SLA**: Resposta em 15 min, resolução em 4h

**Severidade 2 (Alto)**:
- Funcionalidade principal afetada
- Performance severamente degradada
- **SLA**: Resposta em 1h, resolução em 24h

**Severidade 3 (Médio)**:
- Funcionalidade secundária afetada
- Workaround disponível
- **SLA**: Resposta em 4h, resolução em 5 dias

**Severidade 4 (Baixo)**:
- Problemas cosméticos
- Melhorias desejadas
- **SLA**: Resposta em 24h, resolução em 2 semanas

### Processo de Incidentes

1. **Detecção**: Alertas, usuários, monitoramento
2. **Triagem**: Classificar severidade
3. **Escalação**: Notificar responsáveis
4. **Investigação**: Root cause analysis
5. **Resolução**: Fix implementado
6. **Validação**: Testes em produção
7. **Comunicação**: Atualizar stakeholders
8. **Post-mortem**: Documentar e prevenir

## Tomada de Decisão

### Framework de Decisões

**Decisões Técnicas**:
- **Quem**: Tech Lead + Equipe
- **Quando**: Pode impactar arquitetura/qualidade
- **Como**: Consensus-seeking, documentar em ADR

**Decisões de Produto**:
- **Quem**: Product Owner
- **Quando**: Features, priorização, escopo
- **Como**: Baseado em valor de negócio

**Decisões de Processo**:
- **Quem**: Scrum Master + Equipe
- **Quando**: Melhorias de processo
- **Como**: Retrospectiva, votação

**Decisões Estratégicas**:
- **Quem**: Stakeholders + Leadership
- **Quando**: Roadmap, investimentos
- **Como**: Business case, análise de ROI

### Architecture Decision Records (ADR)

**Quando criar**:
- Escolha de tecnologia
- Mudança de padrão arquitetural
- Decisões com impacto a longo prazo

**Formato**:
```markdown
# ADR-XXX: [Título]

## Status
[Proposto | Aceito | Rejeitado | Superseded]

## Contexto
[Problema a resolver]

## Decisão
[Solução escolhida]

## Consequências
[Impactos positivos e negativos]

## Alternativas Consideradas
[Outras opções avaliadas]
```

## Onboarding

### Novo Membro da Equipe

**Semana 1**:
- Setup de ambiente
- Leitura de guidelines
- Apresentação do projeto
- Primeiro bug fix ou melhoria pequena

**Semana 2-4**:
- Primeira feature pequena
- Pair programming
- Participação em cerimônias
- Code reviews

**Mês 2-3**:
- Features de complexidade média
- Maior autonomia
- Mentoria de outros membros

**Check-ins**:
- Diário (Semana 1)
- Semanal (Mês 1)
- Quinzenal (Mês 2-3)

## Checklist Executivo

- [ ] Sprints planejados e executados conforme Scrum
- [ ] Todas as cerimônias realizadas
- [ ] Backlog refinado e priorizado
- [ ] Riscos identificados e gerenciados
- [ ] Métricas coletadas e analisadas
- [ ] Comunicação regular com stakeholders
- [ ] Qualidade validada (testes, reviews)
- [ ] Releases planejados e executados com sucesso
- [ ] Decisões documentadas (ADRs)
- [ ] Equipe engajada e produtiva

## Referências

- Scrum Guide - Schwaber & Sutherland
- The Lean Startup - Eric Ries
- Accelerate - Nicole Forsgren
- Project to Product - Mik Kersten

---

**Versão**: 1.0  
**Data**: 2026-01-16  
**Mantido por**: Liderança do Projeto CognitoAI
