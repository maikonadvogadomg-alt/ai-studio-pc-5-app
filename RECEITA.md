# 🧬 Receita para recriar: Navegador SK

_Gerada sem IA, lendo 40 arquivo(s). Serve para remontar este app como HTML modular — com qualquer IA, um arquivo por vez._

## 1. O que é

- **Nome:** Navegador SK
- **Partes de código:** 28 (11 tela, 16 logica, 0 servidor, 0 dados, 1 estilo)
- **Tem servidor (rotas /api):** não — dá para ser só HTML
- **Peças de fora (bibliotecas):** child_process, crypto, electron, fs, http, msedge-tts, net, os, path, ws

## 2. Estrutura modular proposta

```
index.html            ← a página; chama os módulos NA ORDEM
css/app.css           ← o visual
js/00-core.js         ← a "locomotiva": cria window.APP (registrar, guardar, avisar)
js/10-base.js         ← Navegador SK — 00-base.js: peças comuns (era app/ferramentas/navegador-sk/js/00-base.js)
js/15-busca.js        ← Navegador SK — 10-busca.js: busca o site. No APK: direto (o Android nã (era app/ferramentas/navegador-sk/js/10-busca.js)
js/20-traducao.js     ← Navegador SK — 20-traducao.js: traduz para o português, de graça (trad (era app/ferramentas/navegador-sk/js/20-traducao.js)
js/25-leitura.js      ← Navegador SK — 30-leitura.js: tira só o texto principal da página (mod (era app/ferramentas/navegador-sk/js/30-leitura.js)
js/30-pagina.js       ← Navegador SK — 40-pagina.js: mostra o site aqui dentro (🌐 Página) ou  (era app/ferramentas/navegador-sk/js/40-pagina.js)
js/35-guardar.js      ← Navegador SK — 50-guardar.js: favoritos, histórico, páginas guardadas  (era app/ferramentas/navegador-sk/js/50-guardar.js)
js/40-inicio.js       ← Navegador SK — 90-inicio.js: liga os botões e reabre a última página ( (era app/ferramentas/navegador-sk/js/90-inicio.js)
js/45-pc-extras.js    ← logica (era app/js/pc-extras.js)
js/50-segredos.js     ← 🛡 SEGREDOS (20/11) — reconhece CHAVES SECRETAS para elas não irem par (era app/lib/segredos.js)
js/55-ponte.js        ← Ponte de arquivos do Mini SK — no PC, o próprio programa liga (no celu (era electron/ponte.cjs)
js/60-terminal.js     ← Terminal do computador para o Mini SK — fala o mesmo "idioma" do ttyd  (era electron/terminal.cjs)
js/65-saude.js        ← 🩺 Saúde do computador — para o Mini SK para PC. Mostra, em português  (era electron/saude.cjs)
js/70-voz.js          ← 🗣 voz.cjs — a voz Francisco GRÁTIS, já DENTRO do programa do PC (não  (era electron/voz.cjs)
js/75-preload-nav.js  ← 🌐 o Navegador do Mini SK só pode pedir uma coisa ao programa: abrir a (era electron/preload-nav.cjs)
js/80-preload.js      ← Conta para o Mini SK que ele está no PC (terminal e ponte já ligados p (era electron/preload.cjs)
js/85-banco-neon.js   ← Banco de Dados (Neon) — 🗄 Banco de Dados (Neon) v27/11 (era app/ferramentas/banco-neon.html)
js/90-chat-rapido.js  ← Chat IA Pro — Saulo — Chat IA Pro (era app/ferramentas/chat-rapido.html)
js/91-desmontador-backup.js← Restaurador Universal — ♻️ Restaurador Universal v21/11-A (era app/ferramentas/desmontador-backup.html)
js/92-dividir-juntar.js← Mesa: Divisor-22.html + Juntador-2.html (era app/ferramentas/dividir-juntar.html)
js/93-gerenciador-chaves.js← Gerenciador de Chaves — 🔑 Gerenciador de Chaves 27/11 (era app/ferramentas/gerenciador-chaves.html)
js/94-imagem.js       ← Mesa: Medidor-de-Imagem.html + Preparador-pprinfs.html + Conversor-1.h (era app/ferramentas/imagem.html)
js/95-leitor-backup.js← 📂 Leitor Universal de Arquivos — Leitor Universal de Arquivos (era app/ferramentas/leitor-backup.html)
js/96-markdown.js     ← Visualizador de Markdown — Visualizador de Markdown (era app/ferramentas/markdown.html)
js/97-navegador-sk.js ← Navegador SK (era app/ferramentas/navegador-sk/index.html)
js/98-app.js          ← AI Studio PC — Título (era app/index.html)
js/98-navegador.js    ← 🌐 Navegador — Mini SK (era electron/navegador.html)
js/99-app.js          ← o último: monta a tela com o que embarcou
```

## 3. As partes, uma por uma

| # | Era | Vira | Tipo | O que faz | Usa |
|---|---|---|---|---|---|
| 1 | `app/ferramentas/navegador-sk/js/00-base.js` | `js/10-base.js` | logica | Navegador SK — 00-base.js: peças comuns | — |
| 2 | `app/ferramentas/navegador-sk/js/10-busca.js` | `js/15-busca.js` | logica | Navegador SK — 10-busca.js: busca o site. No APK: direto (o Android não tem o bloqueio do  | — |
| 3 | `app/ferramentas/navegador-sk/js/20-traducao.js` | `js/20-traducao.js` | logica | Navegador SK — 20-traducao.js: traduz para o português, de graça (tradutor do Google), man | — |
| 4 | `app/ferramentas/navegador-sk/js/30-leitura.js` | `js/25-leitura.js` | logica | Navegador SK — 30-leitura.js: tira só o texto principal da página (modo leitura) | — |
| 5 | `app/ferramentas/navegador-sk/js/40-pagina.js` | `js/30-pagina.js` | logica | Navegador SK — 40-pagina.js: mostra o site aqui dentro (🌐 Página) ou só o texto (📖 Leitu | — |
| 6 | `app/ferramentas/navegador-sk/js/50-guardar.js` | `js/35-guardar.js` | logica | Navegador SK — 50-guardar.js: favoritos, histórico, páginas guardadas e o menu ⋮ | — |
| 7 | `app/ferramentas/navegador-sk/js/90-inicio.js` | `js/40-inicio.js` | logica | Navegador SK — 90-inicio.js: liga os botões e reabre a última página (sem sumir nada) | — |
| 8 | `app/js/pc-extras.js` | `js/45-pc-extras.js` | logica | $id, esc, lerPref, gravarPref | — |
| 9 | `app/lib/segredos.js` | `js/50-segredos.js` | logica | 🛡 SEGREDOS (20/11) — reconhece CHAVES SECRETAS para elas não irem parar no chat, na IA ne | — |
| 10 | `electron/ponte.cjs` | `js/55-ponte.js` | logica | Ponte de arquivos do Mini SK — no PC, o próprio programa liga (no celular, roda no Termux) | — |
| 11 | `electron/terminal.cjs` | `js/60-terminal.js` | logica | Terminal do computador para o Mini SK — fala o mesmo "idioma" do ttyd (o do Termux), então | — |
| 12 | `electron/saude.cjs` | `js/65-saude.js` | logica | 🩺 Saúde do computador — para o Mini SK para PC. Mostra, em português simples: espaço nos  | — |
| 13 | `electron/voz.cjs` | `js/70-voz.js` | logica | 🗣 voz.cjs — a voz Francisco GRÁTIS, já DENTRO do programa do PC (não precisa de Python).  | — |
| 14 | `electron/main.cjs` | css/app.css | logica | Mini SK para PC — abre o Mini SK numa janela própria e liga, por dentro: - o 💻 Terminal d | ponte.cjs, terminal.cjs, saude.cjs, voz.cjs |
| 15 | `electron/preload-nav.cjs` | `js/75-preload-nav.js` | logica | 🌐 o Navegador do Mini SK só pode pedir uma coisa ao programa: abrir a página no navegador | — |
| 16 | `electron/preload.cjs` | `js/80-preload.js` | logica | Conta para o Mini SK que ele está no PC (terminal e ponte já ligados pelo programa) | — |
| 17 | `app/ferramentas/banco-neon.html` | `js/85-banco-neon.js` | tela | Banco de Dados (Neon) — 🗄 Banco de Dados (Neon) v27/11 | — |
| 18 | `app/ferramentas/chat-rapido.html` | `js/90-chat-rapido.js` | tela | Chat IA Pro — Saulo — Chat IA Pro | — |
| 19 | `app/ferramentas/desmontador-backup.html` | `js/91-desmontador-backup.js` | tela | Restaurador Universal — ♻️ Restaurador Universal v21/11-A | — |
| 20 | `app/ferramentas/dividir-juntar.html` | `js/92-dividir-juntar.js` | tela | Mesa: Divisor-22.html + Juntador-2.html | — |
| 21 | `app/ferramentas/gerenciador-chaves.html` | `js/93-gerenciador-chaves.js` | tela | Gerenciador de Chaves — 🔑 Gerenciador de Chaves 27/11 | — |
| 22 | `app/ferramentas/imagem.html` | `js/94-imagem.js` | tela | Mesa: Medidor-de-Imagem.html + Preparador-pprinfs.html + Conversor-1.html | — |
| 23 | `app/ferramentas/leitor-backup.html` | `js/95-leitor-backup.js` | tela | 📂 Leitor Universal de Arquivos — Leitor Universal de Arquivos | — |
| 24 | `app/ferramentas/markdown.html` | `js/96-markdown.js` | tela | Visualizador de Markdown — Visualizador de Markdown | — |
| 25 | `app/ferramentas/navegador-sk/css/estilo.css` | css/app.css | estilo | — | — |
| 26 | `app/ferramentas/navegador-sk/index.html` | `js/97-navegador-sk.js` | tela | Navegador SK | manifest.json, icone.svg, estilo.css, 00-base.js |
| 27 | `app/index.html` | `js/98-app.js` | tela | AI Studio PC — Título | guia-maikon.js, jszip.min.js, segredos.js, pc-extras.js |
| 28 | `electron/navegador.html` | `js/98-navegador.js` | tela | 🌐 Navegador — Mini SK | — |

## 4. Montar passo a passo (cada bloco é um pedido pronto: 📋 Copiar → colar na IA)

### Passo 0 — combinar as regras com a IA

```text
Vamos recriar o app "Navegador SK" como HTML MODULAR, que abre pelo index.html, sem servidor e sem nada da Replit.
Regras: (1) index.html chama os arquivos js/ na ordem, antes do </body>; (2) js/00-core.js cria window.APP com APP.registrar(modulo), APP.guardar(chave, valor) em IndexedDB/localStorage e APP.avisar(texto); (3) cada arquivo js/NN-nome.js cuida de UM assunto, começa com (function (APP) { e termina com })(window.APP); (4) js/99-app.js vem por último e monta a tela com os módulos registrados; (5) textos em português do Brasil.
Vou pedir UM arquivo por vez. Responda só com o arquivo completo, sem cortar nada. Primeiro: crie index.html, css/app.css e js/00-core.js.
```

### Passo 1 — `js/10-base.js` (era `app/ferramentas/navegador-sk/js/00-base.js`, 39 linhas)

```text
Crie js/10-base.js. Ele faz: Navegador SK — 00-base.js: peças comuns.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 2 — `js/15-busca.js` (era `app/ferramentas/navegador-sk/js/10-busca.js`, 69 linhas)

```text
Crie js/15-busca.js. Ele faz: Navegador SK — 10-busca.js: busca o site. No APK: direto (o Android não tem o bloqueio do navegador). No navegador: tenta direto e depois a CASCATA de proxies grátis (a mesma do extrator do Gemini, que funciona): AllOrigins → corsproxy.io → CodeTabs → AllOrigins (cru). Último recurso: leitor r.jina.ai (só o texto).
No app original ele tinha estas funções/partes: comTempo, pareceHtml, lerTexto.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 3 — `js/20-traducao.js` (era `app/ferramentas/navegador-sk/js/20-traducao.js`, 47 linhas)

```text
Crie js/20-traducao.js. Ele faz: Navegador SK — 20-traducao.js: traduz para o português, de graça (tradutor do Google), mantendo a página.
No app original ele tinha estas funções/partes: tradTexto.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 4 — `js/25-leitura.js` (era `app/ferramentas/navegador-sk/js/30-leitura.js`, 35 linhas)

```text
Crie js/25-leitura.js. Ele faz: Navegador SK — 30-leitura.js: tira só o texto principal da página (modo leitura).
No app original ele tinha estas funções/partes: limpa.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 5 — `js/30-pagina.js` (era `app/ferramentas/navegador-sk/js/40-pagina.js`, 120 linhas)

```text
Crie js/30-pagina.js. Ele faz: Navegador SK — 40-pagina.js: mostra o site aqui dentro (🌐 Página) ou só o texto (📖 Leitura), com tradução.
No app original ele tinha estas funções/partes: modo, traduzir, linkReal, montarPagina, montarLeitura, mostrar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 6 — `js/35-guardar.js` (era `app/ferramentas/navegador-sk/js/50-guardar.js`, 78 linhas)

```text
Crie js/35-guardar.js. Ele faz: Navegador SK — 50-guardar.js: favoritos, histórico, páginas guardadas e o menu ⋮.
No app original ele tinha estas funções/partes: favs, pintarFavs, textoAtual, titulo, precisa.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 7 — `js/40-inicio.js` (era `app/ferramentas/navegador-sk/js/90-inicio.js`, 22 linhas)

```text
Crie js/40-inicio.js. Ele faz: Navegador SK — 90-inicio.js: liga os botões e reabre a última página (sem sumir nada).
No app original ele tinha estas funções/partes: pintarModo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 8 — `js/45-pc-extras.js` (era `app/js/pc-extras.js`, 329 linhas)

```text
Crie js/45-pc-extras.js. Ele é uma parte de logica do app.
No app original ele tinha estas funções/partes: $id, esc, lerPref, gravarPref, toast, decodificar, fotoEmTexto, carregarTesseract, ocr, registrar, tabelaDesempenho, vozNatural, limparTexto, pedacos, falarNatural, botaoCalar, vozBoaDoAparelho, ligarVoz.
Ele chamava estes endereços: http://127.0.0.1:7790/falar. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 9 — `js/50-segredos.js` (era `app/lib/segredos.js`, 47 linhas)

```text
Crie js/50-segredos.js. Ele faz: 🛡 SEGREDOS (20/11) — reconhece CHAVES SECRETAS para elas não irem parar no chat, na IA nem na nuvem. Usado pelo Meu Chat e pelo SK Jurídico HTML. - ehSecreta(chave): true se for a chave "service_role", "sb_secret_…", token "sbp_…" etc. (A palavra "service_role" fica ESCONDIDA dentro da chave eyJ…: é preciso abrir a chave para ver.).
No app original ele tinha estas funções/partes: papelJwt, achar, tampar, ehSecreta.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 10 — `js/55-ponte.js` (era `electron/ponte.cjs`, 81 linhas)

```text
Crie js/55-ponte.js. Ele faz: Ponte de arquivos do Mini SK — no PC, o próprio programa liga (no celular, roda no Termux). Leva o projeto da árvore para ~/minisk/NOME e traz de volta o que o terminal criou (dist, arquivos novos…). Só o próprio celular enxerga (127.0.0.1) e só quem tem o código entra.
No app original ele tinha estas funções/partes: nomeProj, dentro, responder, corpo, andar.
O original usava as bibliotecas http, fs, path, os: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 11 — `js/60-terminal.js` (era `electron/terminal.cjs`, 98 linhas)

```text
Crie js/60-terminal.js. Ele faz: Terminal do computador para o Mini SK — fala o mesmo "idioma" do ttyd (o do Termux), então o painel 📱/💻 do Mini SK funciona sem mudar nada. Cada linha que você digita roda como um comando (cmd no Windows). Ctrl+C para o comando que está rodando. "cd" muda de pasta.
No app original ele tinha estas funções/partes: matar, iniciarTerminal, mandar, curto, prompt, trocarLinha, parar, expandir, rodar, tecla.
O original usava as bibliotecas ws, child_process, path, fs, os: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 12 — `js/65-saude.js` (era `electron/saude.cjs`, 159 linhas)

```text
Crie js/65-saude.js. Ele faz: 🩺 Saúde do computador — para o Mini SK para PC. Mostra, em português simples: espaço nos discos, memória, o que está usando as portas, as peças instaladas (Node, npm, Git, Ollama), o tamanho das pastas do Mini SK e o que dá para limpar. Também faz cópia de segurança (backup) dos projetos para outra pasta / HD externo.
No app original ele tinha estas funções/partes: rodar, tamanho, discos, nomesDosProgramas, portas, versao, analisar, apagarConteudo, limpar, backup, fecharPrograma.
O original usava as bibliotecas child_process, os, fs, path: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 13 — `js/70-voz.js` (era `electron/voz.cjs`, 85 linhas)

```text
Crie js/70-voz.js. Ele faz: 🗣 voz.cjs — a voz Francisco GRÁTIS, já DENTRO do programa do PC (não precisa de Python). Liga sozinha junto com o programa, em http://127.0.0.1:7790 — o mesmo endereço do voz-francisco.py, então os apps (Meu Chat, Assistente Jurídico…) usam igualzinho: ⚙️ → Voz → 🗣 Francisco. Usa a voz do Microsoft Edge (pacote msedge-tts). Precisa de internet. Só aceita pedidos deste PC.
No app original ele tinha estas funções/partes: umAudio, falar, vozes, cabecalhos, json, ligar.
O original usava as bibliotecas http, msedge-tts: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 14 — `js/75-preload-nav.js` (era `electron/preload-nav.cjs`, 4 linhas)

```text
Crie js/75-preload-nav.js. Ele faz: 🌐 o Navegador do Mini SK só pode pedir uma coisa ao programa: abrir a página no navegador do Windows.
O original usava as bibliotecas electron: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 15 — `js/80-preload.js` (era `electron/preload.cjs`, 6 linhas)

```text
Crie js/80-preload.js. Ele faz: Conta para o Mini SK que ele está no PC (terminal e ponte já ligados pelo programa).
No app original ele tinha estas funções/partes: arg.
O original usava as bibliotecas electron: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 16 — `js/85-banco-neon.js` (era `app/ferramentas/banco-neon.html`, 579 linhas)

```text
Crie js/85-banco-neon.js. Ele faz: Banco de Dados (Neon) — 🗄 Banco de Dados (Neon) v27/11.
No app original ele tinha estas funções/partes: vazio, quando, txtHtml, colunas, parse, pareceComando, media, deTabelas, detectar, formatoMarkdown, mostrarModelo, traduzir, listar, grade, cel, nomeSeguro, ver, baixar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 17 — `js/90-chat-rapido.js` (era `app/ferramentas/chat-rapido.html`, 1104 linhas)

```text
Crie js/90-chat-rapido.js. Ele faz: Chat IA Pro — Saulo — Chat IA Pro.
No app original ele tinha estas funções/partes: detectProvider, getSysPrompt, applyPreset, saveSystemPrompt, initSysPanel, toggleFeedback, addFeedbackBar, saveFeedback, openDB, dbPut, dbGetAll, dbGet, dbDelete, boot, restoreUI, autoSave, scheduleSave, autoSaveDraft.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 18 — `js/91-desmontador-backup.js` (era `app/ferramentas/desmontador-backup.html`, 634 linhas)

```text
Crie js/91-desmontador-backup.js. Ele faz: Restaurador Universal — ♻️ Restaurador Universal v21/11-A.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 19 — `js/92-dividir-juntar.js` (era `app/ferramentas/dividir-juntar.html`, 1 linhas)

```text
Crie js/92-dividir-juntar.js. Ele faz: Mesa: Divisor-22.html + Juntador-2.html.
No app original ele tinha estas funções/partes: processarArquivo, processarZip, dividir, dividirEmSecoes, renderPartes, selecionarParte, mudarTab, atualizarVisual, baixarParte, baixarParteId, baixarTudo, baixarIndice, copiarParte, lerTexto, addLog, limparTudo, formatBytes, escapeHtml.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 20 — `js/93-gerenciador-chaves.js` (era `app/ferramentas/gerenciador-chaves.html`, 198 linhas)

```text
Crie js/93-gerenciador-chaves.js. Ele faz: Gerenciador de Chaves — 🔑 Gerenciador de Chaves 27/11.
No app original ele tinha estas funções/partes: aviso, b64, de64, chaveDe, ler, gravar, abrir, inicio, esconder, nomeTipo, pintar, limpar, buscar, testar, hoje, baixar.
Ele chamava estes endereços: http://127.0.0.1:, https://corsproxy.io/?. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 21 — `js/94-imagem.js` (era `app/ferramentas/imagem.html`, 1 linhas)

```text
Crie js/94-imagem.js. Ele faz: Mesa: Medidor-de-Imagem.html + Preparador-pprinfs.html + Conversor-1.html.
No app original ele tinha estas funções/partes: fmt, caber, gemini, claude, openai, abrirImagem, versao, linhas, pintar, trocarAba, adicionarImagens, soltarArquivos, atualizarGrade, removerImagem, limparImagens, gerarMosaico, baixarMosaico, copiarMosaicoBase64.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 22 — `js/95-leitor-backup.js` (era `app/ferramentas/leitor-backup.html`, 1262 linhas)

```text
Crie js/95-leitor-backup.js. Ele faz: 📂 Leitor Universal de Arquivos — Leitor Universal de Arquivos.
No app original ele tinha estas funções/partes: processFile, detectFormat, renderAll, renderAIStudio, renderMsg, renderChatGPT, renderMessages, renderGenericJSON, renderText, renderRaw, showTab, toggleConv, resetApp, esc, escJS, fmtDate, formatBytes, infoBox.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 23 — `js/96-markdown.js` (era `app/ferramentas/markdown.html`, 778 linhas)

```text
Crie js/96-markdown.js. Ele faz: Visualizador de Markdown — Visualizador de Markdown.
No app original ele tinha estas funções/partes: loadFile, readFile, render, buildTOC, bindCodeCopies, copySection, copySectionMD, extractText, extractMarkdownSection, exportHTML, toggleSearch, clearSearch, doSearch, walkAndHighlight, searchKey, toggleTOC, escapeHTML, escapeAttr.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 24 — `js/97-navegador-sk.js` (era `app/ferramentas/navegador-sk/index.html`, 70 linhas)

```text
Crie js/97-navegador-sk.js. Ele faz: Navegador SK.
Ele usa o que já foi criado em: js/10-base.js, js/15-busca.js, js/20-traducao.js, js/25-leitura.js, js/30-pagina.js, js/35-guardar.js, js/40-inicio.js (pelo APP).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 25 — `js/98-app.js` (era `app/index.html`, 1925 linhas)

```text
Crie js/98-app.js. Ele faz: AI Studio PC — Título.
No app original ele tinha estas funções/partes: est, uid, isMobile, escapeHtml, copyText, AMBIENTE, activeConv, MODULE_Storage, pacote, idb, salvarIdb, lerIdb, marcarSalvo, save, carregarIdb, saveSoon, load, aplicar.
Ele usa o que já foi criado em: js/50-segredos.js, js/45-pc-extras.js (pelo APP).
Ele chamava estes endereços: https://api.anthropic.com/v1/messages, http://127.0.0.1:, https://corsproxy.io/?, https://api.anthropic.com/v1/models?limit=100, https://google.serper.dev/search. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 26 — `js/98-navegador.js` (era `electron/navegador.html`, 69 linhas)

```text
Crie js/98-navegador.js. Ele faz: 🌐 Navegador — Mini SK.
No app original ele tinha estas funções/partes: historico, guardar, arrumar, botoes.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 27 — `js/99-app.js` e conferir

```text
Crie js/99-app.js: ele olha APP.modulos e monta o menu/abas com um botão para cada módulo. Depois, me mande o index.html atualizado com todos os <script src="js/…"> na ordem certa: js/00-core.js, js/10-base.js, js/15-busca.js, js/20-traducao.js, js/25-leitura.js, js/30-pagina.js, js/35-guardar.js, js/40-inicio.js, js/45-pc-extras.js, js/50-segredos.js, js/55-ponte.js, js/60-terminal.js, js/65-saude.js, js/70-voz.js, js/75-preload-nav.js, js/80-preload.js, js/85-banco-neon.js, js/90-chat-rapido.js, js/91-desmontador-backup.js, js/92-dividir-juntar.js, js/93-gerenciador-chaves.js, js/94-imagem.js, js/95-leitor-backup.js, js/96-markdown.js, js/97-navegador-sk.js, js/98-app.js, js/98-navegador.js, js/99-app.js.
```

## 5. Conferir no final

- [ ] Abrir o index.html na prévia: aparece a tela sem erro (▤ console vazio)?
- [ ] Cada botão abre a sua parte?
- [ ] Fechar e abrir de novo: os dados continuam?
- [ ] Nada com "replit", "REPL_", "@workspace" no código (🏗️ Preparar confere).
- [ ] 📱 PWA → deixar instalável; 📦 APK ou 🖥️ .exe.
