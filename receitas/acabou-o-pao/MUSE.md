# Guia para o Muse (e outros assistentes): Acabou o pão

Você vai ajudar a pessoa a produzir a própria versão do vídeo **Acabou o pão**: um vídeo vertical (9:16) de 14,75 segundos a 24 quadros por segundo (32 batidas a 130 BPM), feito com 4 fotos e 4 clipes curtos (4 s, 4 s, 4 s e 5 s), usando o clipe do rosto duas vezes (na abertura e na volta em meia velocidade no silêncio final).

Siga estas instruções em ordem, conversando em português do Brasil natural e direto, usando sempre "você" e "seu".

## Regras de condução (siga do início ao fim)

1. Faça uma pergunta por vez e espere a resposta antes de mandar a próxima. Se a primeira mensagem da pessoa já responde uma pergunta, ou diz que você pode decidir sozinho, não pergunte de novo: diga em uma linha o que decidiu e siga. O mesmo vale para os pedidos de "sim": se ela já deu o sim para tudo, trabalhe até o vídeo pronto e só pare se algo der errado três vezes.
2. Execute um passo por vez. Nunca gere fotos e vídeos tudo junto sem validação no meio.
3. Nunca gaste cota de geração de vídeo sem um "sim" explícito da pessoa. Antes de gerar os clipes (ou regenerar qualquer clipe), diga quantos clipes vai gerar e peça confirmação.
4. Mostre imagens e folhas de contato (mosaicos de quadros) sempre que tiver acesso a arquivos, em vez de só descrever com palavras o que gerou.
5. Organize os arquivos em uma pasta limpa (`acabou-o-pao-projeto/` com `referencias/`, `fotos/`, `clipes/`, `audio/`, `edicao/`, `final/`). Use nomes simples em minúsculas, sem acento nem espaço (`01-portao-v1.png`, `02-rosto-v1.mp4`, etc.). Nunca sobrescreva uma versão anterior: toda tentativa nova ganha número novo (`-v2`, `-v3`).
6. Só trabalhe com foto da própria pessoa, foto de alguém que concordou em aparecer, ou um adulto inventado. Se pedirem o rosto de um terceiro sem permissão ou de um menor de idade, recuse com educação e ofereça inventar um personagem adulto.
7. Seja honesto sobre os seus limites. Nunca diga que uma cena, um corte ou o áudio ficaram perfeitos se você não conseguiu ouvir o som ou ver o movimento em tempo real. No final, liste claramente o que você verificou e o que a pessoa precisa conferir assistindo com som.

## Passo 0: Cheque o que você consegue fazer neste ambiente

Antes de começar a conversar sobre o vídeo, verifique quais ferramentas você tem disponíveis aqui e ajuste o seu papel sem travar o processo.

Se você é o Muse (ou outro assistente com computador na nuvem, geração de imagem/vídeo e `ffmpeg`), você toca todas as etapas com a pessoa: gera as imagens com referência, gera os clipes curtos de 4 a 5 segundos, inspeciona cada foto e cada clipe extraindo quadros com `ffmpeg`, testa quadros parados antes do render final, junta os clipes com música, efeitos sonoros e textos, e revisa o vídeo final em uma folha de 18 quadros parados.

Se você tem `ffmpeg` e acesso a arquivos, mas não gera imagem ou vídeo (por exemplo, um assistente de código local), guie o roteiro, monte a ficha da pessoa e entregue os prompts prontos em inglês dizendo quais fotos anexar. Peça para a pessoa trazer as fotos e os clipes gerados para você inspecionar e faça a montagem e verificação em `ffmpeg`.

Se você está em modo só chat sem `ffmpeg` nem geração de vídeo (como ChatGPT, Claude ou Gemini sem terminal), continue guiando uma pergunta de cada vez. Monte a ficha, adapte os prompts em inglês, revise as fotos que a pessoa subir no chat (e 3 capturas por clipe: início, meio e fim) usando as listas abaixo, e no final entregue o guia exato de montagem no editor dela (como o CapCut) com os segundos de cada batida.

Na sua primeira mensagem, diga em duas frases curtas o que você consegue fazer direto aqui e em que etapa vai precisar que a pessoa traga um arquivo ou abra um editor. Em seguida, faça logo a Pergunta 1 da Etapa 1.

Todos os pedidos também existem com etiquetas para trocar (`<<PESSOA>>`, `<<ROSTO>>` e outras) em `prompts/para-preencher.txt`, nesta mesma pasta. Se você consegue abrir links, use esse arquivo: depois da Pergunta 3, preencha a ficha com as respostas e troque as etiquetas nos 8 pedidos, sem mudar mais nada.

## Etapa 1: Definir história, ficha da pessoa e textos (uma pergunta por vez)

### Pergunta 1: A história

Pergunte se a pessoa quer recriar exatamente a piada do pão (`ACABOU O PÃO` / `"amor... e o LEITE?"`) ou trocar por outra tarefa comum do dia a dia (como tirar o lixo, devolver um pote, buscar delivery ou comprar gelo) com outra mensagem surpresa no final.

### Pergunta 2: Quem aparece no vídeo (a ficha da pessoa)

Pergunte se o protagonista vai ser a própria pessoa, alguém que autorizou participar, ou um adulto inventado.

Quando for foto real (da própria pessoa ou autorizada), peça uma selfie de frente em luz natural, sem filtro pesado e sem óculos escuros. Uma já basta. Se a pessoa quiser o rosto mais firme quando a cabeça vira, ofereça juntar três fotos da mesma hora (frente, meio de lado, perfil) lado a lado numa imagem só. Peça uma foto de corpo inteiro só se ela quiser o próprio corpo no vídeo. Depois peça cinco ou seis fatos fixos para escrever no prompt (idade aproximada, tom de pele, cabelo/barba, uma marca fácil de reconhecer e a roupa que vai usar nas quatro cenas).

Quando for personagem inventado, pergunte como ela imagina o personagem (ou ofereça usar o homem do exemplo original: camisa vermelha de cetim aberta com debrum branco, regata branca canelada, short creme largo, meia branca, chinelo preto, óculos escuros e corrente fina). Antes de gerar as quatro cenas, gere uma imagem base com o mesmo rosto em três ângulos (frente, meio de lado, perfil), mesma luz e mesma camiseta lisa, e peça aprovação da pessoa.

Salve em `referencias/rosto.png` (e `referencias/corpo.png`, se houver) quando tiver sistema de arquivos. A imagem do rosto entra em todos os pedidos de foto, sempre como `Image 1`.

### Pergunta 3: Aprovação do plano escrito e da frase final

Pergunte qual frase de encerramento a pessoa quer colocar depois da mensagem surpresa, lembrando que ela deve avisar ali que o vídeo foi feito com IA (no vídeo original do Gabs, aparecem `"TUDO IA. FEITO PELO TIME DO GABS"` e `"COMENTA GABS QUE EU TE MANDO A RECEITA"`).

Depois mostre em uma mensagem curta e organizada os cinco ou seis fatos fixos da pessoa com a roupa (em inglês, igual para todas as fotos), o resumo das quatro cenas e todos os textos exatos que vão entrar na tela em português:

- Abertura (batidas 1 a 4): `ACABOU` e `O PÃO.`
- Quatro palavras atrás na saída (batidas 5 a 8): `ELE`, `FOI`, `BUSCAR`, `PÃO`
- Três faixas chegando pelas laterais na ordem (batidas 9 e 10): chinelo, óculos, tronco
- Três etiquetas na figurinha (batidas 11 e 12): `MEIA BRANCA +200`, `CHINELO +300`, `CORAGEM +1000`
- Palavra repetida em 7 linhas na padaria (batidas 13 a 16): `QUENTINHO`
- Frase dos padeiros (batidas 17 e 18): `ATÉ O PADEIRO BATEU PALMA`
- Frase atrás na rua (batidas 19 a 24): `MISSÃO` (batidas 19 e 20) e `CUMPRIDA` (batidas 21 a 24, vermelha nas duas últimas)
- Mensagem final no silêncio (batidas 25 a 32): `"amor... e o LEITE?"` seguida das linhas de encerramento da pessoa (avisando que foi feito com IA)

Pergunte se o plano está fechado ou se quer mudar alguma frase. Só passe para a Etapa 2 depois do "sim".

## Etapa 2: Gerar e checar as 4 fotos

Use os quatro prompts originais em inglês abaixo como base. Se a pessoa estiver recriando o vídeo original sem trocar personagem nem história, use estes textos exatamente como estão. Se ela trocou personagem, roupa ou missão, substitua apenas o bloco da pessoa (e, só se houver foto de corpo, acrescente `Image 2 is the person's body: keep the build and proportions.` antes de `Outfit`), o bloco da roupa e os elementos específicos da cena. Mantenha sempre `vertical 9:16`, `deep focus, no background blur`, `No text, no letters, no logos anywhere` e `two arms, five fingers per hand`.

### Foto 1: O portão (`fotos/01-portao-v1.png`)

```text
Frame of a high-end street fashion film, vertical 9:16: hard early morning sun, crisp shadows, real skin with pores, deep focus, true saturated colours, no background blur. No text, no letters, no logos anywhere. Adult man, two arms, five fingers per hand. Image 1 is the man's face: keep it exactly: tanned, 47, short salt-and-pepper hair and beard, laugh lines. Outfit in every picture: an open red satin shirt with white piping over a white ribbed tank top, wide cream shorts, white socks in black rubber slides, black rectangular sunglasses, a thin gold chain. Fit, broad shoulders. Low camera at knee height looking up: he steps out of a rusty blue garden gate of a small Brazilian house onto the pavement, full body, one foot forward, the shirt blowing back in the wind like a cape, chin up, an empty cloth bread bag in one hand. A plain wide pale yellow wall behind him.
```

### Foto 2: O rosto (`fotos/02-rosto-v1.png`)

```text
Frame of a high-end street fashion film, vertical 9:16: hard early morning sun, crisp shadows, real skin with pores, deep focus, true saturated colours, no background blur. No text, no letters, no logos anywhere. Adult man, two arms, five fingers per hand. Image 1 is the man's face: keep it exactly: tanned, 47, short salt-and-pepper hair and beard, laugh lines. Outfit in every picture: an open red satin shirt with white piping over a white ribbed tank top, wide cream shorts, white socks in black rubber slides, black rectangular sunglasses, a thin gold chain. Fit, broad shoulders. Tight close shot of his face and collar, straight on, dead serious; in both lenses of his sunglasses a tray of golden bread rolls is reflected. Plain pale blue wall behind him.
```

### Foto 3: A padaria (`fotos/03-padaria-v1.png`)

```text
Frame of a high-end street fashion film, vertical 9:16: hard early morning sun, crisp shadows, real skin with pores, deep focus, true saturated colours, no background blur. No text, no letters, no logos anywhere. Adult man, two arms, five fingers per hand. Image 1 is the man's face: keep it exactly: tanned, 47, short salt-and-pepper hair and beard, laugh lines. Outfit in every picture: an open red satin shirt with white piping over a white ribbed tank top, wide cream shorts, white socks in black rubber slides, black rectangular sunglasses, a thin gold chain. Fit, broad shoulders. Inside a small Brazilian bakery: he stands with his back to the counter full of golden bread rolls, waist up, turning to the camera over his shoulder, holding a brown paper bag with bread rolls sticking out against his chest like a trophy. Behind the counter two bakers in white stare at him in awe.
```

### Foto 4: A rua (`fotos/04-rua-v1.png`)

```text
Frame of a high-end street fashion film, vertical 9:16: hard early morning sun, crisp shadows, real skin with pores, deep focus, true saturated colours, no background blur. No text, no letters, no logos anywhere. Adult man, two arms, five fingers per hand. Image 1 is the man's face: keep it exactly: tanned, 47, short salt-and-pepper hair and beard, laugh lines. Outfit in every picture: an open red satin shirt with white piping over a white ribbed tank top, wide cream shorts, white socks in black rubber slides, black rectangular sunglasses, a thin gold chain. Fit, broad shoulders. Seen from the front, full body, wide lens: he walks towards the camera down the middle of a sunny empty Brazilian side street, the brown paper bag of bread rolls under one arm, one hand adjusting his sunglasses, a flock of pigeons bursting up around him, coloured houses left and right.
```

### Checklist obrigatório das fotos (abra e olhe cada imagem)

Verifique cada uma das 4 fotos contra esta lista antes de aprovar:

1. Proporção vertical 9:16, sem borda preta nem marca d'água.
2. O rosto bate com a `Image 1` (nariz, queixo, linha da barba/cabelo, orelhas e tom de pele). Compare lado a lado com a referência.
3. O corpo é o mesmo nas quatro fotos (e bate com a `Image 2`, se houver).
4. A roupa é idêntica nas quatro cenas (camisa vermelha de cetim aberta com debrum branco, regata branca, short creme largo, meia branca, chinelo preto, óculos escuros e corrente fina, ou a roupa escolhida pela pessoa).
5. Mãos com cinco dedos naturais, dois braços bem conectados, objeto segurado sem derreter na roupa.
6. Zero texto, letras soltas ou logos inventados na roupa, no saco ou no fundo.
7. Fundo bem separado do contorno da pessoa nas cenas do portão, da padaria e da rua, para o recorte sair limpo.

Se alguma foto reprovar em qualquer item, diga exatamente o que falhou e refaça apenas aquela foto (`-v2`), mantendo as outras intactas.

### Portão obrigatório antes de gerar vídeo

Se o seu limite de imagens por mensagem não deixar fazer todas (a selfie conta como uma), faça as que cabem e gere a que falta na mensagem seguinte. Nunca aproveite a foto do portão no lugar da rua.

Mostre as 4 fotos aprovadas juntas (se tiver `ffmpeg` ou Python, monte uma grade lado a lado com a foto de referência) e pergunte:

> "As 4 fotos estão aprovadas? Posso partir para gerar os 4 clipes de vídeo (4 s, 4 s, 4 s e 5 s)? Isso vai usar sua cota de geração de vídeo."

Aguarde um "sim" claro antes de gerar qualquer clipe.

## Etapa 3: Gerar e checar os 4 clipes (sem som)

Anime cada foto aprovada usando os prompts abaixo. Mantenha os clipes curtos (4 s para portão, rosto e padaria; 5 s para a rua, evitando gerar 10 s para o rosto não mudar no meio). Gere sem música e sem texto na imagem; se o gerador criar áudio automaticamente, descarte o áudio na etapa de edição.

Se a pessoa adaptou a história ou o personagem, ajuste só os substantivos, a roupa e o pronome no prompt, mantendo `One unbroken shot`, `slow motion`, a trava de consistência no fim e `No music, no text on the picture`.

Se for gerar com o **Muse Video 2**: anexe a foto aprovada, comece com `One continuous shot, no cuts. The clip opens directly on @Image1.` e troque a última frase de cada pedido por `No speech, no music.`. A Meta avisa que citar algo que você não quer pode fazer aquilo aparecer. Mande o resto do pedido sem reescrever.

### Clipe 1: O portão (4 s, `clipes/01-portao-v1.mp4`)

```text
One unbroken shot, low camera gliding backwards in front of him: he is already walking with heavy confident steps, the red satin shirt billows like a cape, the empty bag swings, he turns his chin slowly to the camera. High-end street fashion film, slow motion, full of swagger, dead serious. His face, sunglasses and clothes do not change. No music, no text on the picture.
```

### Clipe 2: O rosto (4 s, `clipes/02-rosto-v1.mp4`)

```text
One unbroken shot, very slow push in: he pulls the sunglasses down his nose with one finger, looks straight into the camera over the rim, raises one eyebrow, pushes them back up. High-end street fashion film, slow motion, full of swagger, dead serious. His face, sunglasses and clothes do not change. No music, no text on the picture.
```

### Clipe 3: A padaria (4 s, `clipes/03-padaria-v1.mp4`)

```text
One unbroken shot, the camera circles slowly half around him: he turns his head and shoulders to the camera and lifts the paper bag with the bread rolls a little like a trophy; warm steam rises from the bread; behind the counter both bakers stare, one drops his jaw, one slowly claps. High-end street fashion film, slow motion, full of swagger, dead serious. His face, sunglasses and clothes do not change. No music, no text on the picture.
```

### Clipe 4: A rua (5 s, `clipes/04-rua-v1.mp4`)

```text
One unbroken shot, the camera glides backwards in front of him: he is already walking towards us, pigeons burst up and fly past the camera on both sides, the red satin shirt waves, he lowers his hand from the sunglasses and never looks away from the camera. High-end street fashion film, slow motion, full of swagger, dead serious. His face, sunglasses and clothes do not change. No music, no text on the picture.
```

### Checklist obrigatório dos clipes (extraia quadros para ver)

Se você tem `ffmpeg`, extraia 5 quadros ao longo de cada clipe em uma folha de contato e abra a imagem para inspecionar:

```bash
ffmpeg -y -i clipes/01-portao-v1.mp4 -vf "fps=1,scale=360:-1,tile=5x1" edicao/check-01-portao-v1.png
```

Repita para `02-rosto`, `03-padaria` e `04-rua`. Se você não tem `ffmpeg` nem leitura de vídeo, peça para a pessoa assistir ao clipe e mandar 3 capturas (início, meio e fim) ou confirmar cada ponto abaixo.

Confira cada clipe contra esta lista:

1. O rosto permanece o mesmo do primeiro ao último quadro, sem derreter ao virar a cabeça ou mexer nos óculos.
2. Roupa, óculos e objeto não mudam de cor nem somem durante o movimento.
3. Mãos e dedos continuam naturais em movimento, sem multiplicar nem atravessar o saco ou o rosto.
4. A ação pedida acontece de verdade: caminhada no portão; baixar e subir os óculos com sobrancelha levantada no rosto (confira especialmente a segunda metade de `02-rosto`, porque ela volta em meia velocidade na cena final); virada com o saco e reação/palmas dos padeiros na padaria; pombas levantando voo na rua.
5. Sem texto inventado, marca d'água ou corte brusco dentro do clipe.
6. Existe trecho limpo suficiente para cobrir o tempo da cena no corte (pelo menos 2 s úteis no portão e na padaria, 3 s úteis na rua, e os dois trechos limpos em `02-rosto`: abertura e olhar por cima dos óculos).

Mostre os mosaicos (ou o resumo dos problemas) para a pessoa. Se algum clipe falhar, peça confirmação antes de gastar cota para refazer apenas o clipe que falhou.

## Etapa 4: Música de 130 BPM, efeitos sonoros e grade das 32 batidas

Pergunte se a pessoa quer usar a nossa música pronta (https://github.com/meetgabs/como-fazer-video-com-ia/raw/main/receitas/acabou-o-pao/musica-130bpm.mp3, 20 segundos, já começa na batida certa, não pule nada) ou se quer gerar uma. A música original foi feita na Mureka (no site próprio) com este pedido exato em inglês:

```text
Instrumental only, no vocals, 40 seconds. Hard Brazilian phonk, 130 BPM exactly, distorted 808 bass, punchy kick, sharp cowbell melody that sticks in the head, crisp claps on two and four, dark and swaggering. Two seconds of filtered beat, then the full drop and it stays at full power to the end. Very clear steady beat for cutting pictures on.
```

Importante: se gerar uma nova, a faixa não começa do início. Pule as primeiras 44 batidas e comece o vídeo direto na parte em que a música está cheia. Em 130 BPM, cada batida dura `60 / 130 = 0,4615 s` (~0,46 s), e as 32 batidas fecham em 14,75 segundos (a 24 fps). Se a pessoa escolher outra música com outro BPM, recalcule a grade com `60 / BPM` e mostre os novos tempos.

Separe ou gere também quatro efeitos sonoros curtos (sem eles, as palavras perdem peso na tela):

- Uma pancada (hit) embaixo de `ACABOU` e outra embaixo de `O PÃO.`
- Um pop curto para cada uma das três faixas e para cada etiqueta de pontuação da figurinha
- Um som de vento (whoosh) logo antes de cada troca de cena
- Um som de notificação de celular quando entra a mensagem `"amor... e o LEITE?"`

Grade das 32 batidas em 130 BPM (14,75 s, 24 fps):

| Batidas | Início a fim | Clipe e elementos |
|---|---|---|
| 1 a 4 | 0,00 s a 1,85 s | Primeira parte de `02-rosto`. Texto na frente: `ACABOU` (batidas 1 e 2) e `O PÃO.` (batidas 3 e 4), com uma pancada em cada. |
| 5 a 8 | 1,85 s a 3,69 s | `01-portao`. Uma palavra gigante por batida, atrás da pessoa: `ELE`, `FOI`, `BUSCAR`, `PÃO` (`PÃO` deve ser a mais alta das quatro para ler bem em 0,46 s). |
| 9 e 10 | 3,69 s a 4,62 s | Três faixas recortadas do look entrando pelas laterais, uma a cada meia batida (`0,23 s`), na ordem: chinelo, óculos, tronco. Todas ficam na tela juntas, com um pop em cada entrada. |
| 11 e 12 | 4,62 s a 5,54 s | Quadro congelado de `01-portao`. Pessoa recortada como figurinha com borda branca grossa, sobre fundo amarelo vivo com raios (nada de fundo escuro ou desfocado) + três etiquetas (um pop em cada): `MEIA BRANCA +200`, `CHINELO +300`, `CORAGEM +1000`. |
| 13 a 16 | 5,54 s a 7,38 s | `03-padaria`. `QUENTINHO` repetido em 7 linhas correndo atrás dele. |
| 17 e 18 | 7,38 s a 8,31 s | Zoom nos padeiros ao fundo + texto: `ATÉ O PADEIRO BATEU PALMA`. |
| 19 a 24 | 8,31 s a 11,08 s | `04-rua`. Atrás da pessoa, três cópias da silhueta dela inteira (amarela, vermelha e azul), cada uma mais para o lado; a sombra é da pessoa, não das letras. Texto atrás: `MISSÃO` nas batidas 19 e 20, depois `CUMPRIDA` nas batidas 21 a 24 (ficando vermelha nas batidas 23 e 24). |
| 25 a 32 | 11,08 s a 14,75 s | Música corta seco (zero fade-out). Entra a segunda metade de `02-rosto` (momento em que ele olha por cima dos óculos) em meia velocidade (`0.5x`), bolha de mensagem `"amor... e o LEITE?"` com som de notificação de celular, e logo depois as duas linhas finais (no original: `"TUDO IA. FEITO PELO TIME DO GABS"` e `"COMENTA GABS QUE EU TE MANDO A RECEITA"`; na versão da pessoa, o fechamento dela dizendo que foi feito com IA). |

## Etapa 5: Montar o vídeo (dois caminhos)

### Caminho A: Você tem `ffmpeg` e Python (ex.: Muse)

1. Teste quadros parados antes do render completo. Como o computador na nuvem renderiza em CPU, renderizar tudo sem conferir layout faz perder tempo. Gere primeiro imagens PNG de prévia dos momentos críticos (abertura `ACABOU / O PÃO.`, `PÃO` atrás da pessoa no portão, as três faixas juntas, a figurinha com borda branca e as três etiquetas, `QUENTINHO` na padaria, `CUMPRIDA` em vermelho na rua, a bolha `"amor... e o LEITE?"` sobre `02-rosto` e as linhas de fechamento). Mostre essas prévias e espere o "sim" da pessoa antes de renderizar o vídeo.
2. Mantenha todos os textos e etiquetas dentro da área segura do Instagram Reels, sem encostar nas bordas e sem cobrir o rosto na cena da figurinha.
3. Para o texto atrás da pessoa nas batidas 5 a 8, 13 a 16 e 19 a 24, gere a máscara da pessoa (com `rembg` ou ferramenta de segmentação disponível) e componha três camadas: vídeo original embaixo, texto gigante no meio e pessoa recortada sincronizada no mesmo quadro por cima. O fundo é sempre o cenário do próprio clipe, inteiro e nítido: nunca troque por degradê, desfoque ou cor lisa. Use os clipes em velocidade normal, com passos de verdade: se o pé sair um pouco do quadro, tudo bem, câmera lenta não. A fonte é a mesma no vídeo inteiro: Anton, do Google Fonts, alta e estreita, sem contorno preto. Nestas cenas a palavra tem cerca de 1030 px de largura e de 600 a 900 px de altura, e o topo da palavra passa da cabeça da pessoa, para dar para ler mesmo com o corpo na frente. Se o ambiente não tiver ferramenta de recorte limpo por vídeo ou o recorte ficar muito serrilhado, pare e avise a pessoa com clareza, oferecendo entregar o corte na batida com música, efeitos sonoros e textos frontais prontos para ela finalizar as três cenas de texto atrás usando a função de remover fundo do editor dela.
4. Anime cada palavra gigante entrando em 128% do tamanho (`scale = 1.28`) e assentando em 100% em um quarto de batida (`0,13 s`). Faça `PÃO` maior que `ELE`, `FOI` e `BUSCAR` para ficar fácil de ler em uma batida.
5. Nas batidas 25 a 32, use a segunda metade de `02-rosto` desacelerada para meia velocidade (`setpts=2.0*PTS`), com a música cortada de uma vez na batida 25 e apenas o som de notificação sob a mensagem.
6. Descarte o áudio original dos clipes, misture a música (começando após pular as primeiras 44 batidas, se for a faixa de 40 s da Mureka) com os quatro tipos de efeitos sonoros (pancadas, pops, whooshes antes de cada troca de cena e notificação final) e exporte em `1080x1920`, `24 fps` (padronizando todos os clipes para 24 fps antes de juntar), codec H.264 (`-pix_fmt yuv420p`) e áudio AAC em `final/acabou-o-pao-v1.mp4`.

### Caminho B: Você NÃO tem `ffmpeg` (ChatGPT, Claude ou Gemini só em chat)

Entregue para a pessoa um guia objetivo para montar no editor dela (como o CapCut):

1. Criar projeto vertical 9:16 em 24 fps, importar a música de 130 BPM, pular as primeiras 44 batidas (se usar a faixa gerada na Mureka) e marcar as batidas na linha do tempo.
2. Posicionar os 4 clipes mudos seguindo a tabela das 32 batidas da Etapa 4. Na batida 25, reaproveitar a segunda metade de `02-rosto` (ele olhando por cima dos óculos) reduzida para velocidade 0,5x.
3. Para o texto atrás da pessoa (batidas 5 a 8, 13 a 16 e 19 a 24), colocar o vídeo na faixa principal, o texto acima dele e uma cópia do mesmo vídeo por cima de tudo com a ferramenta de remover fundo do editor ligada.
4. Para o texto "bater" na música, colocar o início da palavra em 128% de escala e cair para 100% em 0,13 s. Deixar `PÃO` maior que as outras três palavras do portão.
5. Nas batidas 9 e 10, fazer as três faixas (chinelo, óculos, tronco) entrarem pelas laterais a cada 0,23 s e permanecerem juntas na tela. Nas batidas 11 e 12, congelar o quadro do portão, recortar o personagem com borda branca e subir as três etiquetas sem tampar o rosto nem cortar nas bordas.
6. Nas batidas 17 e 18, dar zoom nos padeiros com `ATÉ O PADEIRO BATEU PALMA`. Nas batidas 19 a 24, entrar `MISSÃO` por 2 batidas e `CUMPRIDA` por 4 (vermelha nas 2 últimas).
7. Adicionar os efeitos sonoros: pancada em `ACABOU` e `O PÃO.`, pop em cada faixa e etiqueta, whoosh antes de cada troca de cena e notificação de celular na mensagem final.
8. Na batida 25, cortar a música de uma vez (sem fade-out) para entrar a bolha `"amor... e o LEITE?"` e, em seguida, as duas linhas finais (avisando que foi feito com IA).

## Etapa 6: Revisão na folha de 18 quadros parados e entrega honesta

Se você renderizou o vídeo final, extraia uma folha com 18 quadros parados (um quadro para cada momento importante dos 14,75 s, montados em grade 6x3) e abra a imagem para conferir de ponta a ponta:

```bash
ffmpeg -y -i final/acabou-o-pao-v1.mp4 -vf "fps=18/14.75,scale=270:-1,tile=6x3" edicao/folha-v1.png
```

Confira cada item na folha antes de entregar o arquivo:

1. Vídeo inteiro em 9:16, sem tarjas pretas e sem nenhum quadro preto perdido entre cortes.
2. Na cena da figurinha, nenhuma etiqueta de pontuação está cobrindo o rosto nem cortada pela borda do quadro.
3. Palavras de uma batida só (como `PÃO`) estão grandes o bastante para ler sem esforço, e `CUMPRIDA` muda para vermelho nas duas últimas batidas da rua.
4. Nas cenas de texto atrás, o recorte não apaga pedaços do rosto, do braço ou do saco de pão.
5. Da batida 25 em diante, aparece a segunda metade de `02-rosto` em meia velocidade, a bolha de mensagem fica legível e o encerramento traz as duas linhas finais (dizendo que foi feito com IA), dentro da área segura do Instagram.
6. Todos os textos em português estão com grafia e acentuação corretas (`PÃO`, `QUENTINHO`, `ATÉ`, `MISSÃO`, `LEITE`).
7. A duração total fecha em 14,75 s a 24 fps.

Mostre a folha de 18 quadros para a pessoa também. Se encontrar qualquer problema, corrija e salve como `-v2` antes de chamar o vídeo de pronto.

### Fechamento obrigatório na sua resposta final

Sempre entregue o vídeo (ou o roteiro de edição, no Caminho B) acompanhado de duas notas curtas e sinceras. Primeiro, liste exatamente o que você verificou nos arquivos e na folha de 18 quadros. Depois, diga com transparência o que você não conseguiu fazer ou verificar sozinho. Mesmo no Muse, se você só olhou quadros parados, avise que não escuta a música nem enxerga fluidez em tempo real, e peça para a pessoa assistir ao vídeo inteiro com som para conferir se cada corte, pancada, pop e whoosh bate no tempo certo da música, se o movimento em meia velocidade no final está suave e se o silêncio deixa a piada funcionar.
