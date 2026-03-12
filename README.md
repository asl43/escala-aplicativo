# 📋 Sistema de Escala de Serviço - PWA

## 🚀 Seu sistema agora é um APP instalável!

Este é um **Progressive Web App (PWA)** completo com todas as funcionalidades do sistema original:

### ✅ Funcionalidades Mantidas
- ✅ Integração com Google Sheets (sincronização automática)
- ✅ Calendário mensal e semanal
- ✅ Cadastro de escalas em lote (plantonistas)
- ✅ Cadastro de escalas avulsas
- ✅ Estatísticas completas
- ✅ Filtros avançados
- ✅ Exportação para PDF
- ✅ Mini calendário
- ✅ Próximos serviços
- ✅ Modo escuro/claro
- ✅ Design responsivo

### 🆕 Novas Funcionalidades PWA
- 📱 **Instalável** como app nativo (Android/iOS/Desktop)
- 🔌 **Funciona offline** - dados salvos localmente
- 🔄 **Sincronização automática** quando voltar online
- 🚀 **Carregamento instantâneo** com cache
- 📲 **Ícone na tela inicial** do celular
- 🔔 **Notificações** (opcional)
- 💾 **Armazenamento persistente** local

---

## 📦 Arquivos do Projeto

```
escala-pwa/
├── index.html           # Aplicação principal
├── manifest.json        # Configurações do PWA
├── sw.js               # Service Worker (offline)
├── icon-192.svg        # Ícone 192x192 (SVG)
├── icon-512.svg        # Ícone 512x512 (SVG)
├── icon-192.png        # Ícone 192x192 (PNG) *criar*
├── icon-512.png        # Ícone 512x512 (PNG) *criar*
└── README.md           # Este arquivo
```

---

## 🛠️ Como Instalar e Usar

### Opção 1: Hospedagem Gratuita (Recomendado)

#### A) **Netlify** (Mais Fácil)
1. Acesse https://netlify.com
2. Arraste a pasta `escala-pwa` para o site
3. Pronto! Seu app estará online em segundos
4. URL exemplo: `https://seu-app.netlify.app`

#### B) **Vercel**
1. Acesse https://vercel.com
2. Faça login com GitHub
3. Importe a pasta do projeto
4. Deploy automático!

#### C) **GitHub Pages**
1. Crie um repositório no GitHub
2. Faça upload dos arquivos
3. Ative GitHub Pages nas configurações
4. URL: `https://seu-usuario.github.io/escala-pwa`

### Opção 2: Servidor Local (Para Testes)

```bash
# Opção 1: Python
python -m http.server 8000

# Opção 2: Node.js
npx http-server -p 8000

# Depois acesse: http://localhost:8000
```

---

## 📱 Como Instalar o App no Celular

### Android (Chrome)
1. Abra o site no Chrome
2. Toque no menu ⋮ (3 pontinhos)
3. Selecione **"Instalar app"** ou **"Adicionar à tela inicial"**
4. Confirme a instalação
5. ✅ Pronto! O app aparecerá como qualquer outro app

### iPhone/iPad (Safari)
1. Abra o site no Safari
2. Toque no botão de compartilhar 📤
3. Selecione **"Adicionar à Tela de Início"**
4. Dê um nome e confirme
5. ✅ App instalado!

### Desktop (Chrome/Edge)
1. Abra o site no navegador
2. Clique no ícone ➕ ou ⚙️ na barra de endereço
3. Selecione **"Instalar Sistema de Escala"**
4. ✅ App desktop instalado!

---

## ⚙️ Configuração do Google Sheets

### Passo 1: Criar Google Apps Script

1. Abra seu Google Sheets
2. Vá em **Extensões** > **Apps Script**
3. Cole o código abaixo:

```javascript
function doGet(e) {
  const action = e.parameter.acao;
  
  if (action === 'loadAll') {
    return ContentService.createTextOutput(
      JSON.stringify({
        escalas: getEscalasAvulsas(),
        escalasPlantonistas: getEscalasPlantonistas()
      })
    ).setMimeType(ContentService.MimeType.JSON);
  }
}

function doPost(e) {
  const dados = JSON.parse(e.postData.contents);
  const acao = dados.acao;
  
  if (acao === 'saveEscalaAvulsa') {
    saveEscalaAvulsa(dados.dados);
  } else if (acao === 'saveEscalaPlantonista') {
    saveEscalaPlantonista(dados.dados);
  }
  
  return ContentService.createTextOutput('OK');
}

function getEscalasAvulsas() {
  const sheet = SpreadsheetApp.getActiveSpreadsheet().getSheetByName('Escalas Avulsas');
  const data = sheet.getDataRange().getValues();
  return data.slice(1).map(row => ({
    nome: row[0],
    funcao: row[1],
    data: row[2],
    turno: row[3],
    tipoServico: row[4],
    motivo: row[5]
  }));
}

function getEscalasPlantonistas() {
  const sheet = SpreadsheetApp.getActiveSpreadsheet().getSheetByName('Escalas Plantonistas');
  const data = sheet.getDataRange().getValues();
  return data.slice(1).map(row => ({
    nome: row[0],
    funcao: row[1],
    tipoServico: row[2],
    turno: row[3],
    datas: JSON.parse(row[4] || '[]'),
    observacoes: row[5]
  }));
}

function saveEscalaAvulsa(dados) {
  const sheet = SpreadsheetApp.getActiveSpreadsheet().getSheetByName('Escalas Avulsas');
  sheet.appendRow([
    dados.nome,
    dados.funcao,
    dados.data,
    dados.turno,
    dados.tipoServico,
    dados.motivo
  ]);
}

function saveEscalaPlantonista(dados) {
  const sheet = SpreadsheetApp.getActiveSpreadsheet().getSheetByName('Escalas Plantonistas');
  sheet.appendRow([
    dados.nome,
    dados.funcao,
    dados.tipoServico,
    dados.turno,
    JSON.stringify(dados.datas),
    dados.observacoes
  ]);
}
```

### Passo 2: Publicar como Web App

1. Clique em **Implantar** > **Nova implantação**
2. Selecione tipo: **Aplicativo da Web**
3. Configurações:
   - Executar como: **Eu**
   - Quem tem acesso: **Qualquer pessoa**
4. Clique em **Implantar**
5. Copie a **URL do aplicativo da web**

### Passo 3: Configurar no App

No arquivo `index.html`, linha ~313:

```javascript
const GOOGLE_SHEETS_URL = 'COLE_SUA_URL_AQUI';
const usarGoogleSheets = true; // Mude para true
```

---

## 🎨 Personalizar Ícones

### Opção 1: Usando os SVGs Gerados
1. Abra `icon-192.svg` e `icon-512.svg` em um editor
2. Personalize cores e textos
3. Converta para PNG em: https://cloudconvert.com/svg-to-png
4. Substitua os arquivos `icon-192.png` e `icon-512.png`

### Opção 2: Criar do Zero
1. Crie dois arquivos PNG:
   - `icon-192.png` (192x192 pixels)
   - `icon-512.png` (512x512 pixels)
2. Use ferramentas como Canva, Figma ou Photoshop
3. Salve na pasta do projeto

---

## 🔧 Solução de Problemas

### ❌ "App não está instalando"
- Verifique se está usando HTTPS (obrigatório para PWA)
- Hospedagens gratuitas (Netlify, Vercel) já vêm com HTTPS

### ❌ "Dados não estão sincronizando"
- Verifique se configurou o Google Sheets corretamente
- Confirme que `usarGoogleSheets = true` no código
- Veja o console do navegador (F12) para erros

### ❌ "Modo offline não funciona"
- Limpe o cache do navegador
- Recarregue a página (Ctrl+F5)
- Verifique se o Service Worker foi registrado (F12 > Application > Service Workers)

### ❌ "Ícones não aparecem"
- Converta os SVGs para PNG
- Verifique se os arquivos estão no caminho correto
- Nomes corretos: `icon-192.png` e `icon-512.png`

---

## 📊 Testes de Qualidade PWA

Para verificar se seu PWA está perfeito:

1. Acesse: https://www.pwabuilder.com/
2. Digite a URL do seu app
3. Veja o relatório completo
4. Corrija os problemas apontados

Ou use o Lighthouse no Chrome:
1. Abra o DevTools (F12)
2. Aba **Lighthouse**
3. Selecione **Progressive Web App**
4. Clique em **Generate report**

---

## 🚀 Próximos Passos (Opcional)

### 1. Publicar nas Lojas

Use **PWABuilder** para gerar pacotes:
- 📦 Google Play Store (.apk ou .aab)
- 📦 Microsoft Store (.msixbundle)
- 🍎 iOS requer Capacitor/Cordova adicional

### 2. Adicionar Notificações Push

Implemente notificações para lembrar dos plantões.

### 3. Adicionar Modo Offline Avançado

Sincronização inteligente com fila de operações.

---

## 📞 Suporte

Se tiver dúvidas:
1. Verifique este README completo
2. Consulte o console do navegador (F12)
3. Teste em modo anônimo do navegador
4. Limpe cache e cookies

---

## ✅ Checklist de Deploy

- [ ] Criou os ícones PNG (192x192 e 512x512)
- [ ] Configurou Google Sheets (se for usar)
- [ ] Fez upload para hospedagem (Netlify/Vercel/GitHub Pages)
- [ ] Testou instalação no celular
- [ ] Testou modo offline
- [ ] Verificou sincronização de dados
- [ ] Testou em diferentes navegadores

---

## 🎉 Pronto!

Seu sistema de escalas agora é um **app profissional e instalável**!

### Vantagens conquistadas:
✅ Acesso rápido pela tela inicial  
✅ Funciona sem internet  
✅ Dados salvos localmente  
✅ Sincronização automática  
✅ Visual moderno e responsivo  
✅ 100% funcional em qualquer dispositivo  

**Aproveite seu novo app!** 🚀📱
