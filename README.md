# FAF Legal

Documentos legais e políticas do aplicativo FAF (Faturamento de Atendimentos de Fisioterapia).

## 📄 Documentos Disponíveis

- **Política de Privacidade** - Como coletamos, usamos e protegemos dados pessoais (LGPD)
- **Termos de Uso** - Condições para uso do aplicativo
- *(Outros documentos serão adicionados conforme necessário)*

## 🏗️ Estrutura do Projeto

```
faf-legal/
├── public/                  # Páginas HTML públicas
│   ├── css/                # Estilos CSS
│   │   ├── base.css       # Estilos base (compartilhados)
│   │   ├── index.css      # Estilos da página inicial
│   │   ├── politica-de-privacidade.css
│   │   └── termos-de-uso.css
│   ├── index.html          # Página inicial (índice de documentos)
│   ├── politica-de-privacidade.html
│   └── termos-de-uso.html
├── src/
│   ├── assets/             # Assets adicionais (imagens, fontes)
│   │   └── css/           # CSS original (mantido para referência)
│   └── markdown/           # Versões markdown dos documentos
│       ├── politica-de-privacidade.md
│       └── termos-de-uso.md
├── package.json
└── README.md
```

## 🚀 Como Usar

### Desenvolvimento

```bash
# Instalar dependências
yarn install

# Iniciar servidor de desenvolvimento
yarn dev

# Acessar em: http://localhost:5173
```

### Build para Produção

```bash
# Gerar build otimizado
yarn build

# Preview do build
yarn preview
```

### Deploy

Os arquivos gerados em `dist/` podem ser hospedados em:
- GitHub Pages
- Vercel
- Netlify
- AWS S3 + CloudFront
- Qualquer servidor web estático

## 📋 Checklist de Atualização

Ao atualizar documentos legais:

- [ ] Atualizar versão markdown em `src/markdown/`
- [ ] Atualizar HTML correspondente em `public/`
- [ ] Atualizar data de vigência
- [ ] Incrementar número de versão
- [ ] Notificar usuários (se alteração substancial)
- [ ] Arquivar versão anterior (manter histórico)

## 🔗 Links Úteis

- **LGPD:** https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm
- **ANPD:** https://www.gov.br/anpd
- **Guia LGPD:** https://www.gov.br/anpd/pt-br/assuntos/guias

## 📞 Contato

**Encarregado de Dados (DPO):** [EMAIL_DPO]
**E-mail:** [EMAIL_CONTATO]

## 📝 Licença

Propriedade de F A F dos Santos LTDA. Todos os direitos reservados.
