# Guia para o Muse (e outros assistentes): Sete looks, um giro

Você vai ajudar a pessoa a produzir a própria versão do vídeo **Sete looks, um giro**: um vídeo vertical (9:16) de 7,4 segundos a 24 quadros por segundo (16 batidas a 130 BPM) em loop infinito sem fim visível, feito com 7 fotos na mesma pose e 7 clipes curtos de giro (2 segundos cada; ou 4 segundos no Muse Video 2, usando os primeiros 2 a 3 segundos), montados em 8 pedaços de 2 batidas (`0,92 s`), com o oitavo pedaço sendo o Clipe 1 tocado ao contrário.

Siga estas instruções em ordem, conversando em português do Brasil natural e direto, usando sempre "você" e "seu".

## Regras de condução (siga do início ao fim)

1. Faça uma pergunta por vez e espere a resposta antes de mandar a próxima. Se a primeira mensagem da pessoa já responde uma pergunta, ou diz que você pode decidir sozinho, não pergunte de novo: diga em uma linha o que decidiu e siga. O mesmo vale para os pedidos de "sim": se ela já deu o sim para tudo, trabalhe até o vídeo pronto e só pare se algo der errado três vezes.
2. Execute um passo por vez. Nunca gere fotos e vídeos tudo junto sem validação no meio.
3. Nunca gaste cota de geração de vídeo sem um "sim" explícito da pessoa. Antes de gerar os clipes (ou regenerar qualquer clipe), diga quantos clipes vai gerar e peça confirmação.
4. Mostre imagens, comparações lado a lado e folhas de contato sempre que tiver acesso a arquivos, em vez de só descrever com palavras o que gerou.
5. Organize os arquivos em uma pasta limpa (`sete-looks-projeto/` com `referencias/`, `fotos/`, `clipes/`, `audio/`, `edicao/`, `final/`). Use nomes simples em minúsculas, sem acento nem espaço (`01-look-v1.png`, `02-look-v1.png`, `01-giro-v1.mp4`, etc.). Nunca sobrescreva uma versão anterior: toda tentativa nova ganha número novo (`-v2`, `-v3`).
6. Só trabalhe com foto da própria pessoa, foto de alguém que concordou em aparecer, ou um adulto inventado. Se pedirem o rosto de um terceiro sem permissão ou de um menor de idade, recuse com educação e ofereça inventar um personagem adulto.
7. Seja honesto sobre os seus limites. Nunca diga que um corte, o loop ou o áudio ficaram perfeitos se você não conseguiu ouvir o som ou ver o movimento em tempo real. No final, entregue uma lista clara do que você verificou e do que a pessoa precisa conferir assistindo com som e em loop.

## Passo 0: Cheque o que você consegue fazer neste ambiente

Antes de começar a conversar sobre o vídeo, verifique quais ferramentas você tem disponíveis aqui e ajuste o seu papel sem travar o processo.

Se você é o Muse (ou outro assistente com computador na nuvem, geração de imagem/vídeo e `ffmpeg`), você toca todas as etapas com a pessoa: usa a foto de corpo inteiro dela (ou gera o Look 1), gera os Looks 2 a 7 sempre a partir da Foto 1, compara cada foto contra a Foto 1, gera os 7 clipes de giro, mede em quadros individuais o momento exato "de costas" em cada clipe, monta os 8 pedaços em `ffmpeg` com o último pedaço ao contrário, confere cada emenda colocando o quadro antes e o quadro depois lado a lado, adiciona texto e música e entrega o vídeo final.

Se você tem `ffmpeg` e acesso a arquivos, mas não gera imagem ou vídeo (por exemplo, um assistente de código local), guie o plano, monte a ficha e entregue os pedidos prontos em inglês dizendo sempre para anexar a Foto 1. Peça para a pessoa trazer as 7 fotos e os 7 clipes gerados para você checar, medir o quadro "de costas" em cada clipe, montar os 8 pedaços e conferir todas as emendas em `ffmpeg`.

Se você está em modo só chat sem `ffmpeg` nem geração de vídeo (como ChatGPT, Claude ou Gemini sem terminal), continue guiando uma pergunta de cada vez. Monte a ficha, entregue os pedidos prontos em inglês, revise as fotos que a pessoa subir no chat comparando sempre com a Foto 1, ajude a revisar os clipes e no final entregue o guia exato de montagem no editor dela (como o CapCut) com os tempos das batidas e a inversão do oitavo pedaço.

Na sua primeira mensagem, diga em duas frases curtas o que você consegue fazer direto aqui e em que etapa vai precisar que a pessoa traga um arquivo ou abra um editor. Em seguida, faça logo a Pergunta 1 da Etapa 1.

Todos os pedidos também existem com etiquetas para trocar (`<<PESSOA>>`, `<<ROSTO>>`, `<<CORPO>>` e `<<LOOK-1>>` a `<<LOOK-7>>`) em `prompts/para-preencher.txt`, nesta mesma pasta. Se você consegue abrir links, use esse arquivo: depois da Pergunta 3, preencha a ficha com as respostas e troque as etiquetas nos 8 pedidos, sem mudar nenhuma outra palavra.

## Etapa 1: Definir foto base, looks e pergunta na tela (uma pergunta por vez)

### Pergunta 1: Sua foto de corpo inteiro ou gerar o Look 1?

Pergunte primeiro se a pessoa quer usar uma foto própria de corpo inteiro como Foto 1 (diga que esse é o jeito mais fácil, porque já pula o primeiro pedido), uma selfie de rosto para gerar o Look 1, ou uma pessoa adulta inventada.

Quando for foto própria de corpo inteiro (da própria pessoa ou de alguém que concordou em aparecer), oriente a foto ideal: celular na altura do peito, parede lisa atrás, luz natural de janela, pés inteiros dentro do quadro com um pouco de espaço acima da cabeça e abaixo dos pés, peso na perna esquerda e mão direita no quadril. Salve direto como `fotos/01-look-v1.png` (nesse caso, pule a geração do Look 1 e pergunte só se é `man` ou `woman` para os pedidos seguintes).

Quando for selfie de rosto, peça uma foto de frente em luz natural, sem óculos escuros, e salve em `referencias/rosto.png`. Peça também os três dados da ficha: `<<PESSOA>>` (`man` ou `woman`), `<<ROSTO>>` (idade aproximada, pele, cabelo, barba e uma marca) e `<<CORPO>>` (jeito de corpo).

Quando for personagem inventado, pergunte como ela imagina o personagem ou ofereça usar o nosso exemplo original: mulher adulta de 24 anos, pele marrom escura, tranças box braids finas e compridas com anéis dourados, pequeno piercing no nariz, corpo em forma com cintura fina e pernas longas.

### Pergunta 2: Quais looks e qual pergunta na tela?

Pergunte se a pessoa quer usar os nossos 7 looks prontos (dia a dia, festa, treino, inverno, carnaval, praia e trabalho) com a pergunta `QUAL VOCÊ USARIA AMANHÃ?`, se quer trocar pelos looks do próprio guarda-roupa ou de uma loja (com outra pergunta na tela), ou se prefere aplicar o mesmo truque do giro sem roupas (trocando cômodos, cores de cabelo, estações ou décadas).

Se a pessoa quiser mudar a quantidade de looks, lembre que precisa ser um **número ímpar** (3, 5, 7 ou 9), para o último look girar de costas e devolver o movimento ao Look 1 tocado ao contrário.

### Pergunta 3: Aprovação do plano escrito

Mostre em uma mensagem curta e organizada:

- Se a Foto 1 é foto real da pessoa ou será gerada (com a ficha em inglês, se for gerada)
- A lista numerada dos 7 looks em inglês (ou dos N looks ímpares escolhidos)
- A pergunta exata que vai aparecer na tela em português (`QUAL VOCÊ USARIA AMANHÃ?` ou a escolhida pela pessoa) e os números (`1` a `7`, voltando para `1` no oitavo pedaço)
- A estrutura do corte: 8 pedaços de 2 batidas (`0,92 s`) a 130 BPM, fechando em 7,4 segundos a 24 fps em loop

Pergunte se o plano está fechado ou se quer ajustar algum look ou texto. Só passe para a Etapa 2 depois do "sim".

## Etapa 2: Gerar e checar as 7 fotos (sempre a partir da Foto 1)

Se a pessoa trouxe a própria foto de corpo inteiro, ela já é `fotos/01-look-v1.png`: pule direto para os Looks 2 a 7. Caso contrário, gere primeiro a Foto 1 usando `referencias/rosto.png` como `Image 1`.

### Foto 1: Look 1 (`fotos/01-look-v1.png`, pule se já houver foto real de corpo inteiro)

```text
Full-length vertical 9:16 fashion photo, straight on, camera at chest height, seamless plain light warm grey studio paper behind and below, soft even daylight from the left, real skin with pores, sharp everywhere. No text, no logos, nothing printed on the clothes. One adult <<PESSOA>>, two arms, five fingers per hand. Image 1 is the <<PESSOA>>'s face: keep it exactly: <<ROSTO>>. <<CORPO>>. The <<PESSOA>> stands in the middle, whole body with feet in the frame and a little space above the head and below the feet, weight on the left leg, right hand on the hip, left arm relaxed, chin up, a confident small smile, looking into the camera. The clothes adapt to the body, never the body to the clothes. Outfit: <<LOOK-1>>.
```

### Fotos 2 a 7: Looks 2 a 7 (`fotos/02-look-v1.png` até `fotos/07-look-v1.png`)

Regra inegociável: anexe **sempre** `fotos/01-look-v1.png` como `Image 1`. Nunca gere o Look 3 a partir do Look 2 nem em cadeia. Mantenha sempre intactos `Only the clothes and shoes change`, a pose (`hand on the hip, height in the frame`), `The clothes adapt to the body, never the body to the clothes` e `Nothing printed on the clothes, no logos, no text`.

Use o pedido abaixo trocando apenas `<<PESSOA>>` e `<<LOOK-N>>` para cada um dos seis looks:

```text
Edit image 1. Only the clothes and shoes change. The same <<PESSOA>>, the same face, hair, body shape, pose, hand on the hip, height in the frame, wall, floor, light and framing stay exactly the same. The clothes adapt to the body, never the body to the clothes. Nothing printed on the clothes, no logos, no text. Two arms, five fingers per hand. New outfit: <<LOOK-N>>.
```

Looks padrão da receita original (use estes se a pessoa não pediu trocas):

1. `a short white fitted T-shirt, light blue wide-leg jeans, white trainers`
2. `a floor-length emerald green satin evening dress with thin straps and a high side slit, gold heels, long gold earrings`
3. `a tangerine orange sports top and matching high-waisted leggings, white running shoes, a grey towel over one shoulder`
4. `a long camel wool coat open over a cream turtleneck and dark brown trousers, a big burgundy scarf, brown boots`
5. `a carnival outfit: a short fringe jacket in shiny magenta, turquoise and yellow, a sequined turquoise top, high-waisted magenta shorts, glittering platform boots`
6. `a long flowing sunflower yellow beach dress with an open back tied at the neck, flat leather sandals, a wide straw hat in the hanging hand`
7. `a sharply tailored cobalt blue trouser suit with a white silk blouse, pointed nude heels`

### Checklist obrigatório: conferir cada foto contra a Foto 1

Para cada foto gerada (2 a 7), compare lado a lado com `fotos/01-look-v1.png` (se tiver `ffmpeg` ou Python, monte uma imagem comparativa com `hstack` e linhas horizontais discretas na altura do topo da cabeça, do quadril e dos pés para medir desvios) e verifique todos os itens:

1. Proporção vertical 9:16, sem borda preta nem marca d'água.
2. **Mesma altura no quadro** que a Foto 1: mesmo espaço acima da cabeça e abaixo dos pés, sem aproximar nem afastar a câmera.
3. **Mesmo quadril e mesma pose** que a Foto 1: peso na perna esquerda, mão direita no quadril na mesma altura, e o corpo não afinou nem alargou por causa de casaco ou vestido.
4. **Mesmos pés** no mesmo ponto do chão, inteiros dentro do quadro.
5. **Mesma luz e mesmo fundo** que a Foto 1: parede lisa no mesmo tom e mesma iluminação no chão e atrás da pessoa (e nunca cite no pedido de edição nenhum detalhe de cenário que não exista na Foto 1, porque a IA tende a desenhar aquilo nas fotos seguintes).
6. Rosto, cor do cabelo e **tom de pele** iguais aos da Foto 1 (coloque os rostos lado a lado, porque o tom de pele é o que mais muda sem ninguém notar), dois braços bem conectados, cinco dedos por mão.
7. Zero texto, letras, estampas ou logos inventados na roupa, no calçado ou na parede.

Se alguma foto reprovar em qualquer item, diga exatamente o que desviou em relação à Foto 1 e refaça apenas aquela foto (`-v2`), partindo de novo da Foto 1.

### Portão obrigatório antes de gerar vídeo

Mostre as 7 fotos aprovadas juntas em uma grade (por exemplo `edicao/grade-fotos-v1.png`) e pergunte:

> "As 7 fotos estão alinhadas com a Foto 1 e aprovadas? Posso partir para gerar os 7 clipes de giro? Isso vai usar sua cota de geração de vídeo."

Aguarde um "sim" claro antes de gerar qualquer clipe.

## Etapa 3: Gerar os 7 clipes de giro e medir o momento "de costas"

Anime cada foto aprovada usando exatamente o mesmo pedido palavra por palavra abaixo (2 segundos por clipe no Grok Imagine Video 1.5 Lite ou equivalente). Nunca tire `fixed camera, no zoom` nem varie o texto entre os looks.

```text
One unbroken shot at real speed, fixed camera, no zoom. From the pose the <<PESSOA>> at once swings the hips and turns the whole body sharply to the left in one quick, confident dance move, so that hair and clothes swirl; the feet stay on the spot, the eyes come back to the camera with a smile. Nobody speaks. Face, clothes, wall and light do not change. The clothes are completely plain, without any label or patch. No text.
```

Regra obrigatória para o **Muse Video 2**: os clipes lá têm no mínimo **4 segundos**. Gere clipes de 4 segundos e use os primeiros **2 a 3 segundos** na montagem (onde acontece o giro). Anexe a foto aprovada, comece com `One continuous shot, no cuts. The clip opens directly on @Image1.` e troque a última frase (`No text.`) para `No speech, no music.`. Mande o resto do pedido sem reescrever.

### Checklist dos clipes e medição do quadro "de costas" em quadros individuais

Cada clipe gira em uma velocidade diferente (no nosso vídeo original, o momento exato de costas caiu em `1,12 s` no look 1, `1,04 s` no 2, `0,96 s` no 3, `0,86 s` no 4, `1,22 s` no 5, `0,84 s` no 6 e `1,08 s` no 7). Nunca chute o segundo do corte: meça sempre em quadros individuais.

Se você tem `ffmpeg`, extraia os quadros individuais a 24 fps de cada clipe e também uma grade de contato para localizar rapidamente o intervalo do giro:

```bash
mkdir -p edicao/frames-01
ffmpeg -y -i clipes/01-giro-v1.mp4 -vf "fps=24,scale=360:-1" edicao/frames-01/f-%03d.png
ffmpeg -y -i clipes/01-giro-v1.mp4 -vf "fps=12,scale=240:-1,tile=6x4" edicao/grade-01-giro-v1.png
```

Repita para `02-giro` até `07-giro` (cada quadro `f-NNN.png` extraído a 24 fps corresponde ao instante `(NNN - 1) / 24` segundos). Se você não tem `ffmpeg`, peça para a pessoa abrir cada clipe no editor, pausar quadro a quadro no momento de costas e anotar o segundo exato.

Abra os quadros individuais ao redor da virada em cada clipe e confira:

1. Câmera totalmente parada (`fixed camera, no zoom`), sem aproximação nem balanço.
2. Os pés permanecem no lugar, a pessoa gira para a esquerda com cabelo ou roupa acompanhando o movimento e volta olhando para a câmera.
3. **Costas limpas**: confira com atenção especial os quadros de costas para ver se a IA inventou etiqueta, logo ou costura de marca (como aconteceu no bolso traseiro do jeans no nosso teste). Se aparecer qualquer detalhe inventado, peça confirmação antes de gastar cota e refaça apenas aquele clipe acrescentando `completely plain, without any stitching, label or patch`.
4. Rosto, mãos e roupa não mudam nem deformam durante o giro.
5. Anote em uma tabela interna o quadro exato e o segundo `t_costas` de cada um dos 7 clipes em que a pessoa está **exatamente de costas para a câmera**, alinhando pela posição do quadril e dos pés.
6. Confira se há margem suficiente para o pedaço de 2 batidas (`0,92 s`): nos looks ímpares (1, 3, 5 e 7) precisamos do trecho da pose até `t_costas`; nos looks pares (2, 4 e 6) precisamos do trecho de `t_costas` até voltar para a pose.

Mostre a tabela com os sete tempos medidos (e as grades dos clipes) para a pessoa. Se algum clipe falhar, peça confirmação antes de gastar cota para regenerar só o que falhou.

## Etapa 4: Música de 130 BPM e plano dos 8 pedaços

Pergunte se a pessoa já tem a música de 130 BPM (a mesma de *Acabou o pão*) ou se quer gerar uma igual na Mureka (no site próprio) com este pedido exato em inglês:

```text
Instrumental only, no vocals, 40 seconds. Hard Brazilian phonk, 130 BPM exactly, distorted 808 bass, punchy kick, sharp cowbell melody that sticks in the head, crisp claps on two and four, dark and swaggering. Two seconds of filtered beat, then the full drop and it stays at full power to the end. Very clear steady beat for cutting pictures on.
```

Use sempre o trecho da música em força total (pulando a introdução mais calma). Em 130 BPM, cada batida dura `60 / 130 = 0,4615 s`, cada pedaço dura 2 batidas (`0,923 s`, cerca de `0,92 s` ou 22 quadros a 24 fps) e os 8 pedaços fecham em 16 batidas (`7,4 s`). Se a pessoa escolher outra música com outro BPM, recalcule com `60 / BPM` e mostre os novos tempos.

Plano dos 8 pedaços (16 batidas, `7,4 s`, 24 fps):

| Pedaço | Batidas | Trecho exato | Emenda de entrada | Número na tela |
|---|---|---|---|---|
| 1 | 1 e 2 (0,00 a 0,92 s) | Clipe 1: da pose inicial até `t_costas_1` | Abertura do loop | `1` |
| 2 | 3 e 4 (0,92 a 1,85 s) | Clipe 2: de `t_costas_2` até assentar na pose | Corte no giro (de costas) | `2` |
| 3 | 5 e 6 (1,85 a 2,77 s) | Clipe 3: da pose parada até `t_costas_3` | Corte na pose (de frente) | `3` |
| 4 | 7 e 8 (2,77 a 3,69 s) | Clipe 4: de `t_costas_4` até assentar na pose | Corte no giro (de costas) | `4` |
| 5 | 9 e 10 (3,69 a 4,62 s) | Clipe 5: da pose parada até `t_costas_5` | Corte na pose (de frente) | `5` |
| 6 | 11 e 12 (4,62 a 5,54 s) | Clipe 6: de `t_costas_6` até assentar na pose | Corte no giro (de costas) | `6` |
| 7 | 13 e 14 (5,54 a 6,46 s) | Clipe 7: da pose parada até `t_costas_7` | Corte na pose (de frente) | `7` |
| 8 | 15 e 16 (6,46 a 7,40 s) | **Pedaço 1 ao contrário** (`reverse`), saindo de `t_costas_1` até o primeiro quadro exato | Corte no giro (de costas) | `1` |

Texto na tela: a pergunta `QUAL VOCÊ USARIA AMANHÃ?` (ou a pergunta escolhida pela pessoa) fixa na área segura do Instagram, e o número do look (`1` a `7`, voltando para `1` no oitavo pedaço) entrando 35% maior (`135%`) em cada troca e assentando em `100%` em `0,12 s`.

## Etapa 5: Montar os 8 pedaços (dois caminhos)

### Caminho A: Você tem `ffmpeg` e Python (ex.: Muse)

1. Padronize todos os 7 clipes para `1080x1920`, `24 fps` e sem áudio (`-an`) antes de recortar, para evitar dessincronia entre quadros.
2. Recorte os 7 primeiros pedaços (`edicao/p1.mp4` até `edicao/p7.mp4`), cada um com `0,923 s` (cerca de 22 quadros a 24 fps, fechando os 8 pedaços em `7,4 s`):
   - Para os looks ímpares (1, 3, 5 e 7), o último quadro do pedaço deve ser exatamente `t_costas` (recorte de `t_costas - 0,923` até `t_costas`; se `t_costas` cair antes de `0,923 s`, comece em `0` e ajuste levemente o ritmo com `setpts` ou segure a pose inicial por poucos quadros para fechar o trecho terminando exatamente de costas).
   - Para os looks pares (2, 4 e 6), o primeiro quadro do pedaço deve ser exatamente `t_costas`, seguindo por `0,923 s` até assentar na pose parada (se o clipe acabar antes de completar `0,923 s` depois de `t_costas`, segure o último quadro da pose por poucos quadros ou ajuste levemente o ritmo).
3. Crie o **oitavo pedaço invertendo o Pedaço 1** com o filtro `reverse` do `ffmpeg`:

```bash
ffmpeg -y -i edicao/p1.mp4 -vf "reverse" -an edicao/p8.mp4
```

Como `p8.mp4` é o inverso exato de `p1.mp4`, o último quadro do vídeo será bit a bit igual ao primeiro quadro, fechando o loop sem pulo.

4. Faça a conferência de todas as 8 emendas lado a lado (Etapa 6) **antes** de colocar texto e música. Se alguma emenda der um salto de quadril ou ângulo, ajuste o corte em 1 ou 2 quadros naquele pedaço até casar.
5. Depois que as 8 emendas estiverem aprovadas, junte `p1.mp4` a `p8.mp4`, adicione a pergunta `QUAL VOCÊ USARIA AMANHÃ?` (na área segura, longe da parte inferior e da borda direita do Instagram) e o número do look (`1` a `7`, e `1` no pedaço 8) entrando em `135%` de tamanho no início de cada pedaço e assentando em `100%` em `0,12 s`.
6. Misture o trecho em força total da música de 130 BPM cortado exatamente na duração total dos 8 pedaços (alinhado na batida) e exporte em `1080x1920`, `24 fps`, H.264 (`-pix_fmt yuv420p`) e áudio AAC em `final/sete-looks-v1.mp4`.

### Caminho B: Você NÃO tem `ffmpeg` (ChatGPT, Claude ou Gemini só em chat)

Entregue para a pessoa um guia objetivo para montar no editor dela (como o CapCut):

1. Criar projeto vertical 9:16 em 24 fps, importar a música de 130 BPM no trecho em força total e marcar 16 batidas (a cada `0,46 s`, agrupando de 2 em 2 = `0,92 s`).
2. Importar os 7 clipes mudos e, antes de cortar, passar quadro a quadro em cada um para marcar o instante exato em que a pessoa está de costas.
3. Montar os 7 primeiros pedaços de `0,92 s` cada: os ímpares (1, 3, 5 e 7) vão da pose até o marcador de costas; os pares (2, 4 e 6) começam exatamente no marcador de costas e voltam até a pose de frente.
4. Duplicar o Pedaço 1, colocar na posição 8 e ligar o efeito "Inverter" / "Reverter" do editor, para o Look 1 voltar de costas até o primeiro quadro exato do vídeo.
5. Colocar a pergunta `QUAL VOCÊ USARIA AMANHÃ?` na área segura do Instagram e o número de cada look (`1` a `7`, voltando para `1` no pedaço 8) entrando em `135%` e assentando em `100%` em `0,12 s` a cada troca.
6. Conferir quadro a quadro cada uma das 8 emendas (inclusive a volta do final para o começo) antes de exportar.

## Etapa 6: Conferir cada emenda lado a lado e entrega honesta

Se você tem `ffmpeg`, confira **todas as 8 emendas** (`1 para 2`, `2 para 3`, `3 para 4`, `4 para 5`, `5 para 6`, `6 para 7`, `7 para 8` e a volta do loop `8 para 1`) colocando o último quadro de cada pedaço ao lado do primeiro quadro do pedaço seguinte:

```bash
# Exemplo para a emenda 1 para 2 (repita para todas as 8 emendas, incluindo 8 para 1)
ffmpeg -y -sseof -0.05 -i edicao/p1.mp4 -frames:v 1 -update 1 edicao/fim-p1.png
ffmpeg -y -i edicao/p2.mp4 -frames:v 1 -update 1 edicao/ini-p2.png
ffmpeg -y -i edicao/fim-p1.png -i edicao/ini-p2.png -filter_complex "[0:v]scale=360:-1[a];[1:v]scale=360:-1[b];[a][b]hstack=inputs=2" edicao/emenda-1-2.png
```

Junte os 8 pares em uma única folha (`edicao/emendas-v1.png`, por exemplo 2 colunas por 4 linhas) e abra a imagem para inspecionar:

1. **Cortes no giro (`1 para 2`, `3 para 4`, `5 para 6`, `7 para 8`)**: nos dois lados da imagem a pessoa está de costas no mesmo ângulo, com quadril e pés alinhados e cabelo ou roupa em movimento?
2. **Cortes na pose (`2 para 3`, `4 para 5`, `6 para 7`)**: altura da cabeça, mão no quadril, perna de apoio, pés, parede e luz estão no mesmo lugar, mudando apenas a roupa?
3. **Emenda do loop (`8 para 1`)**: o último quadro do vídeo e o primeiro quadro são idênticos, sem nenhum pulo?
4. **Limpeza e texto no render final**: gere também uma tira de 8 quadros (um de cada pedaço do vídeo final `final/sete-looks-v1.mp4`) e confira se não há quadro preto, etiqueta inventada nas costas, erro de português na pergunta (`QUAL VOCÊ USARIA AMANHÃ?`), número errado ou texto invadindo as bordas do Instagram.
5. A duração total fecha em `7,4 s` a `24 fps`.

Mostre a folha das 8 emendas lado a lado e a tira do render final para a pessoa. Se qualquer corte der pulo, ajuste 1 ou 2 quadros naquela emenda e salve como `-v2` antes de chamar o vídeo de pronto.

### Fechamento obrigatório na sua resposta final

Sempre entregue o vídeo (ou o roteiro de edição, no Caminho B) acompanhado de duas listas curtas e sinceras:

1. **O que você verificou**: alinhamento das 7 fotos contra a Foto 1 (altura, quadril, pés e luz), ausência de etiquetas e logos nas costas dos clipes, segundo exato "de costas" medido em quadros individuais em cada clipe, os 8 pares de quadros antes e depois de cada corte (incluindo a emenda do loop `8 para 1`), grafia dos textos, área segura e duração final.
2. **O que você não conseguiu verificar sozinho**: mesmo no Muse, se você só inspecionou quadros parados, avise com transparência que não escuta a música nem enxerga a fluidez do giro em tempo real, e peça para a pessoa assistir ao vídeo em loop com som para conferir se cada troca cai no tempo exato da batida, se o giro parece contínuo nas quatro emendas de costas, se o pulo dos números em `0,12 s` está no ritmo certo e se a música reinicia no loop sem estalo.
