# Guideline de Design - CognitoAI

## Sumário Executivo

Este documento estabelece os padrões de design, experiência do usuário (UX) e interface do usuário (UI) para o projeto CognitoAI. O objetivo é garantir consistência visual, usabilidade e acessibilidade em todas as interfaces do sistema.

## Objetivos

- Criar experiências consistentes e intuitivas
- Garantir acessibilidade para todos os usuários
- Estabelecer identidade visual forte e reconhecível
- Promover eficiência e satisfação do usuário
- Facilitar manutenção e escalabilidade do design

## Princípios de Design

### 1. Centrado no Usuário
- Todas as decisões de design devem priorizar as necessidades do usuário
- Validação constante com usuários reais
- Empatia e compreensão profunda dos casos de uso

### 2. Simplicidade
- Interface limpa e descomplicada
- Apenas elementos essenciais visíveis
- Redução de carga cognitiva
- "Less is more"

### 3. Consistência
- Padrões visuais uniformes
- Comportamentos previsíveis
- Linguagem e terminologia consistentes
- Reutilização de componentes

### 4. Feedback
- Resposta imediata às ações do usuário
- Estados claros (loading, sucesso, erro)
- Mensagens compreensíveis
- Indicadores visuais de progresso

### 5. Acessibilidade
- WCAG 2.1 nível AA como mínimo
- Navegação por teclado
- Leitores de tela compatíveis
- Contraste adequado de cores

## Design System

### Cores

#### Paleta Principal

**Primary Colors**:
```
Primary Blue: #0066CC
  - Light: #3385D6
  - Dark: #004D99
  - Hover: #0052A3

Secondary Purple: #6B46C1
  - Light: #805AD5
  - Dark: #553C9A
  - Hover: #5A3DAF
```

**Neutral Colors**:
```
Black: #1A1A1A
Dark Gray: #4A4A4A
Medium Gray: #9B9B9B
Light Gray: #E0E0E0
White: #FFFFFF
Background: #F7F7F7
```

**Semantic Colors**:
```
Success: #10B981 (Green)
Warning: #F59E0B (Orange)
Error: #EF4444 (Red)
Info: #3B82F6 (Blue)
```

#### Uso de Cores

- **Primary**: Ações principais, links, elementos interativos
- **Secondary**: Ações secundárias, destaques
- **Neutral**: Texto, backgrounds, bordas
- **Semantic**: Feedbacks, alertas, status

#### Contraste

- Texto normal: Mínimo 4.5:1
- Texto grande (18pt+): Mínimo 3:1
- Elementos interativos: Mínimo 3:1

### Tipografia

#### Fontes

**Primary Font**: Inter
- Display: Inter (700, 600)
- Body: Inter (400, 500)
- Code: Fira Code

**Fallback Stack**:
```css
font-family: 'Inter', -apple-system, BlinkMacSystemFont, 
             'Segoe UI', 'Roboto', 'Helvetica Neue', Arial, 
             sans-serif;
```

#### Escala Tipográfica

```
H1: 48px / 3rem (Bold 700)
H2: 40px / 2.5rem (Bold 700)
H3: 32px / 2rem (SemiBold 600)
H4: 24px / 1.5rem (SemiBold 600)
H5: 20px / 1.25rem (Medium 500)
H6: 16px / 1rem (Medium 500)

Body Large: 18px / 1.125rem (Regular 400)
Body: 16px / 1rem (Regular 400)
Body Small: 14px / 0.875rem (Regular 400)
Caption: 12px / 0.75rem (Regular 400)
```

#### Line Height

- Títulos: 1.2
- Body: 1.5
- Captions: 1.4

#### Espaçamento de Letras

- Títulos: -0.02em
- Body: 0em
- Captions: 0.01em
- Uppercase: 0.05em

### Espaçamento

#### Sistema de Grid 8-Point

Todos os espaçamentos devem ser múltiplos de 8px:

```
XXS: 4px   (0.25rem)
XS:  8px   (0.5rem)
S:   16px  (1rem)
M:   24px  (1.5rem)
L:   32px  (2rem)
XL:  48px  (3rem)
XXL: 64px  (4rem)
```

#### Aplicação

- **Padding interno**: 16px, 24px
- **Margin entre elementos**: 8px, 16px, 24px
- **Seções**: 48px, 64px
- **Container max-width**: 1200px

### Componentes

#### Botões

**Tipos**:

1. **Primary Button**:
   - Background: Primary Blue
   - Text: White
   - Uso: Ação principal da página

2. **Secondary Button**:
   - Border: Primary Blue
   - Text: Primary Blue
   - Background: Transparent
   - Uso: Ações secundárias

3. **Tertiary Button**:
   - Text: Primary Blue
   - No border
   - Uso: Ações menos importantes

**Tamanhos**:
```
Large:  Padding 16px 32px, Font 16px
Medium: Padding 12px 24px, Font 14px
Small:  Padding 8px 16px, Font 12px
```

**Estados**:
- Default
- Hover (Primary Dark)
- Active (Primary Darker)
- Disabled (Gray 50% opacity)
- Loading (Spinner + Disabled)

**Especificações**:
```css
border-radius: 8px;
font-weight: 500;
transition: all 0.2s ease;
min-width: 120px;
```

#### Inputs

**Text Input**:
```css
border: 1px solid #E0E0E0;
border-radius: 8px;
padding: 12px 16px;
font-size: 16px;
background: #FFFFFF;
```

**Estados**:
- Default: Border #E0E0E0
- Focus: Border Primary Blue, Box-shadow
- Error: Border Error Red
- Disabled: Background #F7F7F7, Opacity 0.6
- Success: Border Success Green

**Label**:
- Position: Above input
- Font: 14px Medium
- Margin-bottom: 8px

**Helper Text**:
- Font: 12px Regular
- Color: Medium Gray
- Margin-top: 4px

**Error Message**:
- Font: 12px Regular
- Color: Error Red
- Icon: Alert icon

#### Cards

```css
background: #FFFFFF;
border-radius: 12px;
box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
padding: 24px;
```

**Hover State**:
```css
box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
transform: translateY(-2px);
transition: all 0.3s ease;
```

#### Modais

**Overlay**:
```css
background: rgba(0, 0, 0, 0.5);
backdrop-filter: blur(4px);
```

**Modal Container**:
```css
background: #FFFFFF;
border-radius: 16px;
max-width: 600px;
padding: 32px;
box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
```

**Estrutura**:
1. Header (Título + Close button)
2. Body (Conteúdo)
3. Footer (Ações)

#### Navegação

**Top Navigation**:
- Height: 64px
- Background: White
- Box-shadow: 0 1px 2px rgba(0, 0, 0, 0.05)
- Logo: Left aligned
- Menu items: Right aligned

**Sidebar Navigation**:
- Width: 256px
- Background: #F7F7F7
- Active item: Primary Blue background

#### Tabelas

**Header**:
- Background: #F7F7F7
- Font: 14px Medium
- Padding: 12px 16px

**Row**:
- Border-bottom: 1px solid #E0E0E0
- Padding: 16px
- Hover: Background #F7F7F7

**Pagination**:
- Bottom aligned
- Items per page selector
- Page numbers

### Ícones

**Biblioteca**: Heroicons, Font Awesome, ou Material Icons

**Tamanhos**:
- Small: 16px
- Medium: 24px
- Large: 32px

**Uso**:
- Sempre acompanhados de texto ou aria-label
- Cor consistente com contexto
- Stroke-width: 2px (outline icons)

### Animações e Transições

**Princípios**:
- Sutis e com propósito
- Não causar distração
- Melhorar feedback
- Duração curta (< 300ms)

**Timing Functions**:
```css
ease-in-out: cubic-bezier(0.4, 0, 0.2, 1)
ease-out: cubic-bezier(0.0, 0, 0.2, 1)
ease-in: cubic-bezier(0.4, 0, 1, 1)
```

**Durações**:
- Micro-interactions: 100-200ms
- Transições: 200-300ms
- Animações complexas: 300-500ms

**Aplicações**:
- Hover states: 200ms
- Button clicks: 100ms
- Modal open/close: 300ms
- Page transitions: 400ms

## Layout e Responsividade

### Breakpoints

```css
/* Mobile First */
mobile: 0px - 767px
tablet: 768px - 1023px
desktop: 1024px - 1439px
wide: 1440px+
```

### Grid System

**Desktop**: 12 colunas
**Tablet**: 8 colunas
**Mobile**: 4 colunas

**Gutter**: 24px (desktop/tablet), 16px (mobile)

### Padrões Responsivos

1. **Mobile First**:
   - Começar design pelo mobile
   - Progressive enhancement

2. **Content Priority**:
   - Conteúdo mais importante primeiro
   - Adaptação de layout, não remoção

3. **Touch Targets**:
   - Mínimo 44x44px
   - Espaçamento adequado entre elementos

## Acessibilidade

### WCAG 2.1 Level AA

#### Requisitos Obrigatórios

1. **Contraste de Cores**:
   - Texto normal: 4.5:1
   - Texto grande: 3:1
   - Elementos UI: 3:1

2. **Navegação por Teclado**:
   - Tab order lógico
   - Focus visible
   - Skip links
   - Escape para fechar modais

3. **Screen Readers**:
   - Semantic HTML
   - ARIA labels quando necessário
   - Alt text em imagens
   - Landmarks adequados

4. **Formulários**:
   - Labels associados
   - Error messages claros
   - Required fields indicados
   - Autocomplete apropriado

5. **Movimento e Animação**:
   - Respeitar prefers-reduced-motion
   - Sem auto-play de vídeos
   - Pausar animações longas

### Testing de Acessibilidade

- Testes com leitores de tela (NVDA, JAWS, VoiceOver)
- Navegação apenas com teclado
- Ferramentas automatizadas (axe, Lighthouse)
- Usuários com necessidades especiais

## Conteúdo e Escrita

### Tom e Voz

- **Profissional mas amigável**
- **Claro e direto**
- **Positivo e encorajador**
- **Respeitoso e inclusivo**

### Diretrizes de Texto

1. **Títulos e Labels**:
   - Curtos e descritivos
   - Iniciar com verbo (ações)
   - Title case para títulos

2. **Mensagens de Erro**:
   - Explicar o problema
   - Sugerir solução
   - Tom empático
   - Exemplo: "Email não encontrado. Verifique o endereço ou crie uma nova conta."

3. **Mensagens de Sucesso**:
   - Confirmar ação
   - Próximos passos (se aplicável)
   - Exemplo: "Conta criada com sucesso! Verifique seu email para confirmar."

4. **Placeholders**:
   - Exemplos reais
   - Não substituir labels
   - Exemplo: "nome@exemplo.com"

### Internacionalização

- Textos separados em arquivos de tradução
- Suporte a RTL quando aplicável
- Formatos de data/hora localizados
- Símbolos de moeda apropriados

## Imagens e Mídia

### Imagens

**Formatos**:
- JPG: Fotos
- PNG: Gráficos com transparência
- SVG: Ícones e ilustrações
- WebP: Quando suportado (com fallback)

**Otimização**:
- Compressão adequada
- Responsive images (srcset)
- Lazy loading
- Alt text descritivo

### Ilustrações

- Estilo consistente
- Paleta de cores alinhada
- Uso estratégico (não decorativo apenas)
- Representação diversa e inclusiva

## Estados e Feedback

### Estados de Loading

1. **Skeleton Screens**: Para conteúdo previsto
2. **Spinners**: Para processos
3. **Progress Bars**: Para uploads/downloads
4. **Shimmer Effect**: Para cards/listas

### Empty States

- Ilustração ou ícone
- Título explicativo
- Descrição breve
- CTA para primeira ação
- Exemplo: "Nenhum projeto ainda. Crie seu primeiro projeto agora!"

### Mensagens do Sistema

**Toast Notifications**:
- Position: Top-right
- Auto-dismiss: 5 segundos
- Tipos: Success, Error, Warning, Info
- Ação de fechar manual

**Alerts**:
- Inline com contexto
- Ícone apropriado
- Dismissible quando apropriado

## Checklist de Design

- [ ] Cores seguem a paleta definida
- [ ] Contraste atende WCAG AA
- [ ] Tipografia consistente
- [ ] Espaçamento segue grid 8pt
- [ ] Componentes do design system utilizados
- [ ] Responsivo em todos os breakpoints
- [ ] Navegável por teclado
- [ ] Testado com screen reader
- [ ] Animações sutis e com propósito
- [ ] Conteúdo claro e conciso
- [ ] Estados de loading/error/success implementados
- [ ] Touch targets mínimo 44x44px
- [ ] Imagens otimizadas com alt text

## Ferramentas Recomendadas

### Design

- Figma (primário)
- Adobe XD (alternativo)
- Sketch (alternativo)

### Prototyping

- Figma Prototype
- InVision
- Framer

### Handoff

- Figma Dev Mode
- Zeplin
- Storybook (componentes)

### Testing

- BrowserStack (cross-browser)
- Accessibility Insights
- axe DevTools
- Lighthouse

## Manutenção do Design System

### Versionamento

- Semantic versioning (1.0.0)
- Changelog documentado
- Breaking changes comunicadas

### Documentação

- Storybook para componentes
- Exemplos de uso
- Do's and Don'ts
- Código de implementação

### Governança

- Design reviews antes de implementação
- Contribuições via pull requests
- Reuniões mensais de design system
- Feedback loop com desenvolvedores

## Referências

- Material Design - Google
- Human Interface Guidelines - Apple
- Fluent Design System - Microsoft
- WCAG 2.1 Guidelines
- Laws of UX

---

**Versão**: 1.0  
**Data**: 2026-01-16  
**Mantido por**: Equipe de Design CognitoAI
