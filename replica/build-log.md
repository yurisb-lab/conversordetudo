# Registro de construção — Conversor de Tudo

App em um único `index.html` (HTML + CSS + JS puro). Tudo roda no navegador; bibliotecas vêm do jsDelivr com versão fixa e só são baixadas quando a ferramenta é usada.

| Tela | Data | Status | O que falta | Mais difícil que o esperado |
|---|---|---|---|---|
| S01 Início (busca, categorias, favoritas) | 2026-10-31 | pronto | — | — |
| S02 Ferramenta: envio → opções → processando → resultado/erro | 2026-10-31 | pronto | — | reenviar o mesmo arquivo não disparava o evento (corrigido) |
| S03 Editor de miniaturas (Organizar) | 2026-10-31 | pronto | — | — |
| S04 Editor de página: colocar itens (Assinar, Editar) | 2026-10-31 | pronto | arrastar item entre páginas | posicionar em páginas giradas (resolvido com as coordenadas do pdf.js) |
| S05 Editor de página: áreas (Tarjar, Recortar) | 2026-10-31 | pronto | — | tarja automática em página girada (resolvido calculando os 4 cantos) |
| S06 Histórico | 2026-10-31 | pronto | — | — |
| S07 Como funciona / privacidade | 2026-10-31 | pronto | — | — |
| S08 Paleta de busca (Ctrl+K) | 2026-10-31 | pronto | — | — |

## Testes feitos (Chromium, 1280/1440 px e 390 px)
- 60 ferramentas executadas de ponta a ponta com arquivos reais; vídeos/áudios conferidos com ffprobe, PDFs com pdf-lib e renderização em imagem.
- Sem erros no console; sem rolagem horizontal em 390 px; tema claro e escuro.

## Revisão geral — 2026-12-24
Todas as ferramentas foram executadas de novo com arquivos reais, olhando também o conteúdo do resultado (menos Remover fundo e Transcrever, ver abaixo).

**Corrigido**
- Word, Excel, HTML e texto → PDF: o texto volta a ser selecionável, sem linhas cortadas entre páginas.
- Comprimir PDF e PDF em preto e branco não transformam mais as páginas em imagem.
- Tarja automática deixava a primeira letra de fora; agora mede cada letra e confere no desenho da página.
- Remover páginas apaga mesmo o conteúdo das páginas (antes ele continuava escondido no arquivo).
- OPUS em estéreo e "Capturar quadros a cada X segundos" travavam a aba (limitações do ffmpeg.wasm contornadas com `-compression_level 0` e `-huffman default`).
- Vídeos com largura ou altura ímpar; vídeos em pé ao limitar a resolução; AVI só era "copiado" para MP4 e não tocava em muitos aparelhos.
- Fotos de celular deitadas no PDF, HEIC, TIFF e SVG sem tamanho; compressão de PNG e de GIF animado.
- Planilhas: valores em real, datas, CEP com zero na frente e CSV com acentos do Excel.
- Cancelar para na hora; sair da tela não perde o resultado; menu no celular.

**Novo:** PowerPoint para PDF, Juntar vídeos, GIF para vídeo, Fotos para vídeo ou GIF, abrir RAR/7Z/TAR, ZIP com senha, recorte livre de imagem, prévia e compartilhar no resultado, escolher o arquivo primeiro na tela inicial, aviso quando há versão nova.

A cada publicação, atualize `APP_VERSION` no `index.html`: é o que faz aparecer o aviso de versão nova.

## Limitações conhecidas
- PDF/A e Traduzir não existem (não dá para fazer bem só no navegador).
- PowerPoint → PDF não desenha gráficos, SmartArt nem animações. Arquivos antigos .doc e .ppt não são aceitos.
- Remover fundo e Transcrever nunca foram executados com os modelos reais no ambiente de desenvolvimento (Hugging Face bloqueado lá): testar no site publicado.
- Vídeos muito grandes (>1–2 GB) podem estourar a memória do navegador (motor single-thread, compatível com GitHub Pages).
