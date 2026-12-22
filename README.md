<p align="center">
  <img src="imagens/icone.png" width="128" alt="Ícone do NightGrab: uma garra pegando a lua">
</p>

<h1 align="center">NightGrab</h1>

<p align="center">
  <b>Cole o link. O NightGrab pega pra você.</b><br>
  Baixe vídeo e áudio do YouTube, do X e de outros sites, no Windows e no Android.<br>
  No Android, fotos também.
</p>

<p align="center">
  <a href="https://alexdzindzik.github.io/nightgrab-vitrine/">Página do NightGrab</a> ·
  <a href="#telas">Telas</a> ·
  <a href="#recursos">Recursos</a> ·
  <a href="#só-no-pc">Só no PC</a> ·
  <a href="#só-no-android">Só no Android</a>
</p>

> **Baixe o NightGrab** para Windows e Android na
> [página de downloads](https://github.com/alexdzindzik/nightgrab-downloads/releases/latest).
> Este repositório é só uma vitrine: o código do NightGrab não é público.

## Telas

### No computador

Cole o link e o NightGrab reconhece o site, mostra a prévia do vídeo e as qualidades que ele
tem. Escolha MP4 ou só o áudio e pronto.

![Tela Baixar do NightGrab no Windows](imagens/pc-limpo-baixar.webp)

![Formato, qualidade e extras](imagens/pc-limpo-opcoes.webp)

## Só no PC

A versão para Windows tem recursos que o celular não tem:

- **Transcrever (novo):** o vídeo vem com o texto do que é falado, em `.txt` e em legenda
  `.srt`. Usa a legenda do site; se o vídeo não tiver, o Whisper (baixado uma vez em
  Configurações) ouve o áudio no próprio PC, sem mandar nada para a internet e de graça. O
  texto abre numa janela do próprio app, para ler, copiar ou salvar em outra pasta.
- **Capa e sem patrocínio:** põe a capa, o título e os capítulos dentro do arquivo e corta
  os trechos de patrocinador dos vídeos do YouTube.
- **Compatível H.264:** converte para H.264 e AAC só quando precisa, para o vídeo abrir no
  WhatsApp, em editores e em TVs antigas.
- **MP3, FLAC ou WAV:** no só áudio, escolha MP3 ou um formato sem perda.
- **Lote:** cole vários links de uma vez ou arraste um arquivo `.txt`.
- **Cookies do navegador:** usa a sua conta do Chrome, Edge, Brave ou Firefox para vídeos com
  restrição de idade e posts que pedem login.
- **Auto-colar e ao terminar:** copiou um link, ele já aparece no campo. Quando a fila acaba,
  o NightGrab pode abrir a pasta ou desligar o PC.

## Só no Android

O app já vem com tudo dentro, sem nada para instalar à parte. E tem recursos que a versão
para Windows não tem:

- **Fotos de posts:** Instagram, X, TikTok, Reddit, Pinterest, Bluesky, Imgur e outros,
  a maioria sem login (alguns posts do Reddit pedem conta). Veja o post em grade,
  baixe o carrossel inteiro ou escolha só as fotos que quer, no tamanho original.
- **Conta do Instagram:** só para os posts que pedem login. Você entra pela página do próprio
  Instagram; o app nunca vê a senha e guarda a sessão cifrada. Sair apaga tudo.
- **Escolha a pasta:** salve em `Download/NightGrab` ou em qualquer pasta que escolher no
  seletor do próprio Android.
- **Compartilhar:** mande o que baixou direto para o WhatsApp, o Telegram ou outro app. Num
  post de fotos, vão todas de uma vez.
- **Direto na galeria:** cada vídeo e foto aparece na galeria assim que termina.

<p align="center">
  <img src="imagens/android-fotos.webp" width="31%" alt="Post do Instagram com 12 fotos no celular">
  <img src="imagens/android-fila.webp" width="31%" alt="Fila no celular com as 12 fotos salvas">
  <img src="imagens/android-historico.webp" width="31%" alt="Histórico no celular">
</p>

## Recursos

- **Cole e baixe:** o link é reconhecido na hora, com título, miniatura, duração e tamanho.
- **Qualidade na sua mão:** 360p, 480p, 720p, 1080p, 1440p, 4K e Original, sem perder qualidade.
- **Vídeo ou só áudio:** MP4 para assistir em qualquer lugar ou MP3 com o melhor áudio disponível.
  No PC, também FLAC e WAV.
- **Fila de downloads:** pausar, retomar de onde parou e acompanhar a velocidade de cada um.
- **Histórico:** tudo que já baixou, com botões para abrir, mostrar na pasta e compartilhar.
- **Em português:** até as mensagens de erro dizem o que aconteceu e o que fazer.

**Sites:** YouTube, X / Twitter, TikTok, Instagram, Facebook, Reddit, Twitch, Vimeo,
Pinterest, Dailymotion e Archive.org.

Por baixo, o NightGrab usa o [yt-dlp](https://github.com/yt-dlp/yt-dlp) e o
[ffmpeg](https://ffmpeg.org). Feito em Rust.

## Grátis

O NightGrab é grátis e vem com tudo liberado: todas as qualidades, legendas, cortar
trecho e vários downloads ao mesmo tempo. Sem cadastro.

---

Use o NightGrab para baixar o seu próprio conteúdo, material licenciado ou de domínio público.
© 2026 NightGrab. Todos os direitos reservados.
