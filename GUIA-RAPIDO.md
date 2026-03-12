# 🚀 GUIA RÁPIDO - COLOCAR O APP NO AR EM 5 MINUTOS

## 📱 Opção 1: NETLIFY (Mais Fácil - RECOMENDADO)

### Passo a Passo:

1. **Acesse:** https://netlify.com
2. **Faça login** (pode usar conta Google/GitHub)
3. **Arraste a pasta `escala-pwa`** para a área indicada
4. **PRONTO!** 🎉

Seu app estará online em uma URL tipo: `https://seu-app.netlify.app`

### Para personalizar o domínio:
- Clique em "Site settings"
- "Change site name"
- Digite o nome que quiser (ex: `escalas-hospital`)
- URL final: `https://escalas-hospital.netlify.app`

---

## 📱 Opção 2: VERCEL

### Passo a Passo:

1. **Acesse:** https://vercel.com
2. **Faça login** com GitHub
3. **Clique em:** "Add New" > "Project"
4. **Upload da pasta** ou conecte repositório GitHub
5. **Deploy!**

URL gerada: `https://seu-app.vercel.app`

---

## 📱 Opção 3: GITHUB PAGES (Grátis)

### Passo a Passo:

1. **Crie um repositório** no GitHub
2. **Faça upload** dos arquivos da pasta `escala-pwa`
3. Vá em **Settings** > **Pages**
4. Source: **main branch**
5. **Save**

URL: `https://seu-usuario.github.io/nome-do-repositorio`

---

## 🔧 APÓS PUBLICAR

### 1. Configure o Google Sheets (se for usar sincronização):

```
1. Abra seu Google Sheets
2. Extensões > Apps Script
3. Cole o código do arquivo google-apps-script.js
4. Implantar > Nova implantação > Aplicativo da Web
5. Copie a URL gerada
6. No arquivo index.html (linha 313), cole a URL:
   const GOOGLE_SHEETS_URL = 'COLE_AQUI';
   const usarGoogleSheets = true;
```

### 2. Gere os ícones PNG:

**Opção A - Online (Mais Fácil):**
1. Acesse: https://cloudconvert.com/svg-to-png
2. Upload dos arquivos `icon-192.svg` e `icon-512.svg`
3. Converta para PNG
4. Baixe e substitua os arquivos

**Opção B - Usar Canva:**
1. Crie imagens 192x192 e 512x512
2. Salve como `icon-192.png` e `icon-512.png`

### 3. Teste a instalação:

**No celular:**
1. Abra a URL do app no navegador
2. Apareça opção "Instalar app" ou "Adicionar à tela inicial"
3. Confirme a instalação
4. ✅ App instalado!

**No desktop:**
1. Abra no Chrome/Edge
2. Clique no ícone ➕ na barra de endereço
3. "Instalar"
4. ✅ Pronto!

---

## ✅ CHECKLIST

- [ ] App publicado (Netlify/Vercel/GitHub Pages)
- [ ] Testei abrir a URL no celular
- [ ] Consegui instalar o app
- [ ] Ícones aparecem corretamente
- [ ] Dados salvam localmente (funciona offline)
- [ ] (Opcional) Google Sheets configurado e sincronizando

---

## 🆘 PROBLEMAS COMUNS

### ❌ "Não aparece opção de instalar"
**Solução:** Verifique se está usando HTTPS (Netlify/Vercel já têm)

### ❌ "Ícones não aparecem"
**Solução:** Converta os SVGs para PNG e faça upload novamente

### ❌ "Dados não salvam"
**Solução:** Abra o console (F12) e veja se há erros

### ❌ "Google Sheets não sincroniza"
**Solução:** 
1. Verifique se copiou a URL correta
2. Confirme que mudou `usarGoogleSheets = true`
3. Veja o console para erros

---

## 🎉 PRONTO!

Seu sistema agora é um **app profissional** acessível de qualquer lugar!

### Compartilhe com sua equipe:
```
📱 App instalado!
🔗 Link: https://seu-app.netlify.app

Como instalar:
1. Abra o link no celular
2. Toque em "Instalar app"
3. Pronto!
```

**Dúvidas?** Consulte o README.md completo.
