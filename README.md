# Lance Cego

*"Lance cego" is Portuguese for "blind move".*

**Open the app:** https://gusjfy.github.io/lance-cego/ · [Português ↓](#português)

Daily blindfold chess training: coordinates, square colors, diagonals, knight routes, piece reach, memory of real positions, blindfold openings and a 12-week plan with a day streak. Challenge friends to rebuild a position from memory and compare progress on a leaderboard.

The app opens in your browser's language and has a PT/EN button at the top. Without an account, progress stays in your browser. With an account (email or Google), it syncs across devices and unlocks the friends leaderboard and position challenges.

## How it was made

Built by Gus with help from Anthropic's [Claude](https://claude.ai): the idea, the training plan and the testing were mine; much of the code was written by Claude from my instructions and feedback from early users.

Accounts and sync use [Supabase](https://supabase.com). Default pieces: "cburnett" set by Colin M. L. Burnett (GPLv2+ / CC BY-SA 3.0); the Wood set is an adaptation of it under the same license.

## Using your chess.com pieces in the app

The images belong to chess.com. Use them only for yourself, in your own browser, and don't publish the files.

### 1. Get the piece links

1. Open [chess.com](https://www.chess.com) while logged in, with the piece theme you use (Settings → Board & Pieces).
2. Open a board in the starting position, e.g. [chess.com/analysis](https://www.chess.com/analysis).
3. Press **F12** (or right-click a piece → **Inspect**) and go to the **Console** tab.
4. Paste this line and press Enter:

   ```js
   [...new Set([...document.querySelectorAll('.piece')].map(p=>getComputedStyle(p).backgroundImage))].join('\n')
   ```

   > **About Chrome's warning:** when you paste, Chrome warns you not to paste code you don't understand into the Console. The warning is right and always worth heeding: scammers use this trick to steal accounts.
   >
   > What this line does: it reads the image address of each piece on screen and prints the list. It sends nothing anywhere, clicks nothing and doesn't touch your account. If you want to check, ask someone you trust or an AI to explain the line first.
   >
   > To allow pasting, type `allow pasting`, press Enter and paste again. **Only do this with code you understand.**
   >
   > **Rather not use the Console?** Right-click a piece → **Inspect**. In the **Styles** panel, find `background-image: url(...)`, right-click the link and open it in a new tab. Then change the end of the link for the other pieces (step 2).

5. You'll get 12 links like:
   `https://images.chesscomfiles.com/chess-themes/pieces/neo/150/wk.png`
   `neo` is your theme name. The file name tells the piece: `w` = white, `b` = black; `k` king, `q` queen, `r` rook, `b` bishop, `n` knight, `p` pawn.

### 2. Save the images

Open each link in a tab and use **right-click → Save image as**, keeping the name (`wk.png`, `bq.png`…). That's 12 files:

`wk wq wr wb wn wp bk bq br bb bn bp` (all `.png`)

Tip: after opening the first one, just change the end of the link in the address bar.

### 3. Upload to the app

1. In the app, open **Themes**.
2. Under **Pieces**, choose **My images**.
3. Click **Upload several images** and select all 12 files at once. The app recognizes the names and puts each piece in place.

### Board (optional)

- **Colors:** in Themes, use the **Light** and **Dark** pickers to match your board.
- **Texture (wood, marble…):** on chess.com, open the board editor, clear the pieces, take a screenshot of just the board, crop it square (a1 bottom-left) and upload it under **Board image**.

---

## Português

**Abra o app:** https://gusjfy.github.io/lance-cego/

Treino diário de xadrez às cegas: coordenadas, cor das casas, diagonais, trajetos do cavalo, alcance das peças, memória de posições reais, aberturas às cegas e um plano de 12 semanas com sequência de dias. Desafie amigos a remontar uma posição de memória e compare o progresso no ranking.

O app abre no idioma do seu navegador e tem um botão PT/EN no topo. Sem conta, o progresso fica só no seu navegador. Com conta (e-mail ou Google), ele sincroniza entre aparelhos e libera o ranking com amigos e os desafios de posição.

### Como foi feito

Feito por Gus com a ajuda do [Claude](https://claude.ai), da Anthropic: a ideia, o plano de treino e os testes foram meus; boa parte do código foi escrita pelo Claude a partir das minhas instruções e do feedback de quem usou.

Contas e sincronização usam [Supabase](https://supabase.com). Peças padrão: conjunto "cburnett" de Colin M. L. Burnett (GPLv2+ / CC BY-SA 3.0); o conjunto Madeira é uma adaptação dele, sob a mesma licença.

### Usar as peças do chess.com no app

As imagens pertencem ao chess.com. Use só para você, no seu navegador, e não publique os arquivos.

#### 1. Pegar os links das peças

1. Abra o [chess.com](https://www.chess.com) já logado, com o tema de peças que você usa (Configurações → Tabuleiro e peças).
2. Abra um tabuleiro na posição inicial, por exemplo em [chess.com/analysis](https://www.chess.com/analysis).
3. Aperte **F12** (ou clique com o botão direito numa peça → **Inspecionar**) e vá na aba **Console**.
4. Cole a linha abaixo e aperte Enter:

   ```js
   [...new Set([...document.querySelectorAll('.piece')].map(p=>getComputedStyle(p).backgroundImage))].join('\n')
   ```

   > **Sobre o aviso do Chrome:** ao colar, o Chrome mostra um aviso para não colar no Console código que você não entende. O aviso é correto e vale sempre: golpistas usam esse truque para roubar contas.
   >
   > O que esta linha faz: lê o endereço da imagem de cada peça que está na tela e mostra a lista. Ela não envia nada para lugar nenhum, não clica em nada e não mexe na sua conta. Se quiser conferir, peça para alguém de confiança ou para uma IA explicar a linha antes.
   >
   > Para liberar a colagem, digite `allow pasting` (ou `permitir colar`), aperte Enter e cole de novo. **Só faça isso com código que você entende.**
   >
   > **Prefere não usar o Console?** Clique com o botão direito numa peça → **Inspecionar**. No painel **Styles** (Estilos), procure `background-image: url(...)`, clique com o botão direito no link e abra em nova aba. Depois troque o final do link para as outras peças (passo 2).

5. Vão aparecer 12 links parecidos com:
   `https://images.chesscomfiles.com/chess-themes/pieces/neo/150/wk.png`
   O trecho `neo` é o nome do seu tema. O final do arquivo diz a peça: `w` = brancas, `b` = pretas; `k` rei, `q` dama, `r` torre, `b` bispo, `n` cavalo, `p` peão.

#### 2. Salvar as imagens

Abra cada link numa aba e use **botão direito → Salvar imagem como**, mantendo o nome (`wk.png`, `bq.png`…). São 12 arquivos:

`wk wq wr wb wn wp bk bq br bb bn bp` (todos `.png`)

Dica: depois de abrir o primeiro, é só trocar o final do link na barra de endereço.

#### 3. Enviar para o app

1. No app, abra **Temas**.
2. Em **Peças**, escolha **Minhas imagens**.
3. Clique em **Enviar várias imagens** e selecione os 12 arquivos de uma vez. O app reconhece os nomes e coloca cada peça no lugar.

#### Tabuleiro (opcional)

- **Cores:** em Temas, use os seletores **Clara** e **Escura** para copiar as cores do seu tabuleiro.
- **Textura (madeira, mármore…):** no chess.com, abra o editor de tabuleiro, limpe as peças, tire um print só do tabuleiro, recorte em quadrado (a1 embaixo à esquerda) e envie em **Imagem do tabuleiro**.
