# Antes de compartilhar

Simulação educacional para o 9º ano (Educação Midiática e IA, Aula 4). Site estático: HTML, CSS e JavaScript, sem servidor nem serviços externos.

Este arquivo é para o professor. Ele contém informações que antecipam a investigação.

## Estrutura

- `index.html`, `styles.css`, `script.js`: interface
- `data.js`: todos os conteúdos (perfis, publicações, comentários, republicações, páginas, resultados)
- `assets/escola-alagada.jpg`: fotografia
- `assets/audio-direcao.mp3`: áudio encaminhado
- `assets/fontes/`: Instrument Sans e Bai Jamjuree, com as licenças (SIL OFL)

## Fotografia em resolução original

O arquivo incluído tem 2576 × 1453 pixels, porque foi reduzido no envio. Para usar o original de 3769 × 2126, substitua `assets/escola-alagada.jpg` mantendo o mesmo nome. Nada mais precisa mudar: o zoom e o texto "Alterações" da seção Créditos se ajustam sozinhos.

## Áudio

O áudio definitivo já está em `assets/audio-direcao.mp3`. Para trocá-lo, substitua o arquivo mantendo o nome, ou altere `MIDIAS.audio.src` em `data.js`. Se a fala mudar, atualize também `MIDIAS.audio.transcricao`. Se o arquivo não for encontrado, a tela avisa e mantém a transcrição.

## Comentários

Em `COMENTARIOS` (`data.js`), `curtidas` é opcional e `em` indica o comentário respondido. A ordem "Mais relevantes" soma as curtidas e cinco pontos por resposta.

## Publicação no GitHub Pages

1. Crie um repositório e envie o conteúdo desta pasta, com `index.html` na raiz.
2. Abra Settings > Pages.
3. Em "Build and deployment", escolha "Deploy from a branch", a branch `main` e a pasta `/ (root)`. Salve.
4. Aguarde o endereço aparecer na mesma página.

Em repositório público, os estudantes podem encontrar este README. Se preferir, não envie este arquivo.

## Licença da fotografia

Nairb.Idi9, Wikimedia Commons, CC BY-SA 4.0. Essa licença vale para a fotografia, não para o código, os textos ou a identidade visual.
