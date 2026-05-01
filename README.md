# 🌐 Summer Radar — Site

Site para busca de vagas summer em economia, usando Claude AI com web search.

---

## 🚀 Como publicar (Vercel — grátis, 2 minutos)

### Opção 1: direto pelo site da Vercel

1. Acesse https://vercel.com e crie uma conta (pode entrar com GitHub)
2. Clique em **Add New → Project**
3. Clique em **"Deploy without a Git repository"** (ou suba para o GitHub antes)
4. Faça upload da pasta `site/`
5. Clique em **Deploy**

Pronto — a Vercel gera uma URL como `https://summer-radar.vercel.app`.

### Opção 2: via GitHub Pages (também grátis)

1. Crie um repositório no GitHub
2. Suba o arquivo `index.html`
3. Vá em **Settings → Pages**
4. Em **Source**, selecione `main` e `/ (root)`
5. Salve — GitHub gera uma URL em minutos

---

## ⚙️ Configuração da API

O site usa a API da Anthropic diretamente do navegador.

> ⚠️ **Importante**: para uso pessoal/acadêmico isso funciona bem.
> Para um site público, mova a chamada de API para um backend (ex: Vercel Functions)
> para não expor sua chave.

Para uso pessoal, basta abrir o `index.html` e a chave é gerenciada pelo header padrão da Anthropic (sem autenticação explícita no frontend — funciona como o widget do Claude).

---

## 📁 Estrutura

```
site/
└── index.html   ← arquivo único, sem dependências externas
```

Tudo em um único arquivo HTML. Sem frameworks, sem npm, sem build step.

---

## 🛠️ Personalizações fáceis

**Mudar o título:**
```html
<title>Summer Radar · Vagas de Economia</title>
<h1>Summer Radar</h1>
```

**Adicionar mais empresas ao prompt:** edite a linha com `Foque em:` dentro do `<script>`.

**Mudar o tema de cores:** edite as variáveis CSS em `:root`.
