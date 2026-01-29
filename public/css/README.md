# Estrutura CSS - FAF Legal

## Arquivos CSS

### 1. `base.css` (Compartilhado)
Estilos base aplicados a **todas as páginas**. Inclui:

- ✅ **Variáveis CSS** (cores, espaçamentos, bordas, sombras)
- ✅ **Reset CSS**
- ✅ **Tipografia base**
- ✅ **Layout** (container, header, footer)
- ✅ **Componentes comuns** (títulos, parágrafos, links, listas)
- ✅ **Responsividade base**
- ✅ **Estilos de impressão**
- ✅ **Acessibilidade**

**Todas as páginas devem incluir este arquivo.**

### 2. `index.css`
Estilos específicos para **index.html** (página inicial). Inclui:

- Cards grid
- Botões
- Alertas info
- Responsivo para cards

### 3. `politica-de-privacidade.css`
Estilos específicos para **politica-de-privacidade.html**. Inclui:

- Tabelas estilizadas
- Alertas (warning, info, success, error)
- Navegação de âncoras (TOC)
- Code blocks
- Blockquotes

### 4. `termos-de-uso.css`
Estilos específicos para **termos-de-uso.html**. Inclui:

- Alertas
- Listas estilizadas com checkmarks

---

## Como Usar

### Em cada página HTML:

```html
<!-- Sempre incluir base.css primeiro -->
<link rel="stylesheet" href="./css/base.css" />

<!-- Depois incluir o CSS específico da página -->
<link rel="stylesheet" href="./css/[nome-da-pagina].css" />
```

### Exemplos:

**index.html:**
```html
<link rel="stylesheet" href="./css/base.css" />
<link rel="stylesheet" href="./css/index.css" />
```

**politica-de-privacidade.html:**
```html
<link rel="stylesheet" href="./css/base.css" />
<link rel="stylesheet" href="./css/politica-de-privacidade.css" />
```

---

## Variáveis CSS Disponíveis

### Cores
```css
--primary: #16a34a;
--primary-hover: #15803d;
--primary-light: #22c55e;

--text-primary: #111827;
--text-secondary: #6b7280;

--bg-primary: #ffffff;
--bg-secondary: #f9fafb;

--success: #22c55e;
--warning: #f59e0b;
--error: #ef4444;
--info: #3b82f6;
```

### Espaçamentos
```css
--spacing-xs: 4px;
--spacing-sm: 8px;
--spacing-md: 16px;
--spacing-lg: 24px;
--spacing-xl: 32px;
--spacing-2xl: 48px;
```

### Border Radius
```css
--radius-sm: 4px;
--radius-md: 8px;
--radius-lg: 12px;
--radius-xl: 16px;
--radius-full: 9999px;
```

### Sombras
```css
--shadow-sm: 0 1px 2px 0 rgba(0, 0, 0, 0.05);
--shadow-md: 0 4px 6px -1px rgba(0, 0, 0, 0.1), 0 2px 4px -1px rgba(0, 0, 0, 0.06);
--shadow-lg: 0 10px 15px -3px rgba(0, 0, 0, 0.1), 0 4px 6px -2px rgba(0, 0, 0, 0.05);
```

---

## Componentes Disponíveis

### Alertas
```html
<div class="alert alert-info">
  <strong>Título</strong>
  Mensagem do alerta
</div>
```

**Tipos:** `alert-info`, `alert-warning`, `alert-success`, `alert-error`

### Botões
```html
<a href="#" class="btn">Texto do Botão</a>
```

### Cards
```html
<div class="card">
  <h3>Título do Card</h3>
  <p>Descrição</p>
  <a href="#" class="btn">Ação</a>
</div>
```

---

## Manutenção

### Para adicionar uma nova página:

1. Crie um novo arquivo CSS: `public/css/nova-pagina.css`
2. Inclua apenas estilos específicos da página
3. No HTML, inclua:
   ```html
   <link rel="stylesheet" href="./css/base.css" />
   <link rel="stylesheet" href="./css/nova-pagina.css" />
   ```

### Para modificar estilos globais:

Edite `base.css` - as mudanças afetarão todas as páginas.

### Para modificar estilos de uma página específica:

Edite o CSS correspondente (ex: `index.css`, `politica-de-privacidade.css`).

---

## Design System

Baseado no **FAF/Take Saúde Design System**:
- Cor primária: Verde `#16a34a`
- Tipografia: System UI
- Border radius: 8px (botões), 12px (cards)
- Espaçamento: Múltiplos de 4px

---

**Última atualização:** Janeiro 2026
