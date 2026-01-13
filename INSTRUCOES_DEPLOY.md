# 🚀 GUIA COMPLETO DE DEPLOY

## Opção 1: Vercel (Mais Fácil e Rápido) ⚡

### Passo a Passo:

1. **Criar Repositório no GitHub**
   - Acesse https://github.com/new
   - Nome do repositório: `independente-graficos` (ou outro nome)
   - Deixe como **Público**
   - **NÃO** adicione README (já temos um)
   - Clique em "Create repository"

2. **Fazer Upload dos Arquivos**
   - Na página do repositório criado, clique em "uploading an existing file"
   - Arraste todos estes arquivos:
     - `index.html`
     - `vercel.json`
     - `README.md`
     - `.gitignore`
   - Clique em "Commit changes"

3. **Deploy no Vercel**
   - Acesse https://vercel.com
   - Clique em "Sign Up" e faça login com sua conta GitHub
   - Clique em "New Project"
   - Selecione o repositório `independente-graficos`
   - Clique em "Import"
   - Clique em "Deploy"
   - **Pronto!** Em 1-2 minutos sua aplicação estará no ar! 🎉

4. **Sua URL será algo como:**
   - `https://independente-graficos.vercel.app`
   - Você pode configurar um domínio customizado depois!

---

## Opção 2: GitHub Pages (Grátis e Simples) 📄

### Passo a Passo:

1. **Criar Repositório no GitHub** (mesmo processo acima)

2. **Fazer Upload dos Arquivos** (mesmo processo acima)

3. **Ativar GitHub Pages**
   - No seu repositório, vá em "Settings" (Configurações)
   - No menu lateral, clique em "Pages"
   - Em "Source", selecione "Deploy from a branch"
   - Em "Branch", escolha `main` e pasta `/root`
   - Clique em "Save"
   - Aguarde 2-3 minutos

4. **Sua URL será:**
   - `https://SEU-USUARIO.github.io/independente-graficos`

---

## 🔧 Atualizações Futuras

Para atualizar o site depois:

### Via GitHub (web):
1. Vá no seu repositório
2. Clique em `index.html`
3. Clique no ícone de lápis (Edit)
4. Faça as mudanças
5. Clique em "Commit changes"
6. O Vercel/GitHub Pages atualiza automaticamente!

### Via Git (linha de comando):
```bash
git clone https://github.com/SEU-USUARIO/independente-graficos.git
cd independente-graficos
# Faça suas mudanças
git add .
git commit -m "Atualização"
git push
```

---

## 📱 Domínio Customizado (Opcional)

### No Vercel:
1. Vá em "Settings" do projeto
2. Clique em "Domains"
3. Adicione seu domínio
4. Configure DNS conforme instruções

### No GitHub Pages:
1. Vá em "Settings" → "Pages"
2. Em "Custom domain", adicione seu domínio
3. Configure DNS apontando para GitHub

---

## ❓ Problemas Comuns

**Página em branco após deploy:**
- Verifique se o arquivo se chama `index.html` (minúsculo)
- Aguarde 2-3 minutos após o deploy

**Gráficos não aparecem:**
- Limpe o cache do navegador (Ctrl+Shift+R)
- Verifique o console do navegador (F12)

**Precisa de ajuda?**
- Abra uma issue no GitHub
- Ou entre em contato!

---

**Boa sorte com o deploy! 🚀**
