YouTube Downloader (versão em Rust) — Windows
==============================================

COMO USAR
---------
1. Descompacte este zip inteiro numa pasta (não rode de dentro do zip).
2. Dê dois cliques em "YouTube Downloader.exe".
3. Cole o URL do vídeo ou da playlist no campo de cima e aperte
   "Baixar" (ou Enter). O vídeo entra na fila com thumbnail, título
   e barra de progresso, e o download começa sozinho.
4. Pode colar outro URL enquanto um download está rolando: ele
   espera na fila. Playlist vira um item por vídeo na fila.

O botão "Qualidade máxima" no canto superior direito reaplica a
predefinição de qualidade máxima (MKV no modo vídeo, Original no
modo somente áudio). Ele fica aceso quando a predefinição já está
aplicada.

Na primeira abertura, o Windows SmartScreen pode avisar que o programa
não é assinado: clique em "Mais informações" e depois em
"Executar assim mesmo".

IMPORTANTE
----------
Você precisa de algumas coisas para faze-lo funcionar, você precisa criar uma subpasta na pasta onde está o .exe e colocar os seguintes apps (apenas .exe) "ffmpeg" "yt-dlp" e "deno". coloque o nome da pasta como "tools"
FORMATOS
--------
Vídeo: MKV (padrão, qualidade máxima sem reencodar), MP4, MOV, AVI.
Áudio: Original (padrão, sem conversão), MP3 320 kbps, WAV,
AAC 320 kbps (.m4a).

LINHA DE COMANDO (opcional)
---------------------------
"YouTube Downloader.exe" "https://www.youtube.com/watch?v=..."
"YouTube Downloader.exe" --audio "https://www.youtube.com/playlist?list=..."
"YouTube Downloader.exe" --help   (mostra todas as opções)

OBSERVAÇÕES
-----------
- A qualidade máxima depende do que o YouTube oferece para cada vídeo.
- Vídeos privados, com restrição de idade ou que exigem login podem
  não baixar.
- Baixe apenas conteúdo que você tem o direito de baixar, respeitando
  os termos do YouTube e os direitos autorais.
- Se os downloads começarem a falhar de repente, baixe a versão mais
  recente do yt-dlp.exe e substitua o arquivo em tools\ (o YouTube
  muda com frequência).
