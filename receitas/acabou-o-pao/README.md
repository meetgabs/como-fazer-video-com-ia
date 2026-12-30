# Acabou o pão

No fim desta página você tem um vídeo vertical de 14,75 segundos: você indo comprar pão, de chinelo e meia, como se fosse um desfile.

<img src="img/previa.gif" alt="Prévia animada do vídeo Acabou o pão" width="240">

Primeira vez no GitHub? Você só precisa de um gesto: toda caixinha cinza tem um botão pequeno de copiar no canto. Tocou nele, copiou o texto inteiro.

Se quiser que uma IA vá montando tudo com você, copie e cole esta frase no Muse (ou no ChatGPT, Claude ou Gemini):

```text
Abra https://github.com/meetgabs/como-fazer-video-com-ia/blob/main/receitas/acabou-o-pao/MUSE.md e siga as instruções de lá comigo, uma pergunta de cada vez.
```

Mesmo usando a IA, leia até o fim: há **12 truques** escondidos atrás de perguntas pelo caminho. Tente adivinhar antes de abrir, porque eles servem para o seu próximo vídeo também.

O guia tem três níveis: primeiro só com o seu rosto, depois trocando roupa e missão, e por fim criando uma história nova no mesmo esqueleto.

## O que juntar e onde fazer

![O que você vai juntar: uma foto sua, os pedidos prontos, a música e um editor de vídeo](img/ingredientes.jpg)

Você só precisa de uma foto do seu rosto, um gerador de imagem, um gerador de vídeo, um gerador de música e um editor que remova fundo (como o CapCut). Se quiser ver os 8 pedidos exatamente como a gente usou no vídeo original, eles ficam em [prompts/os-nossos.txt](prompts/os-nossos.txt).

| O que | Onde | Bom saber |
|---|---|---|
| 4 fotos | Seedream 5.5 | Foi o que usamos neste vídeo. |
| 4 clipes (a partir de foto) | Grok Imagine Video 1.5 Lite | Foi o que usamos neste vídeo. |
| Música (130 BPM) | Mureka (no site próprio) | Foi o que usamos neste vídeo. |
| Outra opção de clipe | Seedance 2.0 Mini, no Dreamina (do CapCut) | Ainda não testamos esta receita nele. |
| Outra opção de clipe | Omni Flash 1.2 ou Veo 3.1 Lite, no Google Flow | Também não testamos. |
| Outra opção de clipe | Muse Video 2, dentro do Muse | Também não testamos. Faz clipes de 4 a 30 segundos. |

## Nível 1: o nosso filme, com o seu rosto

### Passo 1. Foto e ficha

![Foto de referência boa na luz do dia ao lado de duas fotos ruins, uma com luz colorida e outra com óculos escuros](img/foto-boa.jpg)

Neste passo você sai com a foto certa e os 8 pedidos já preenchidos com o seu rosto.

Uma selfie na luz do dia, de frente e sem óculos escuros, já basta. Use apenas foto sua, de quem concordou em aparecer ou de um adulto inventado. Foto e ficha precisam concordar: sem barba na foto, sem barba na ficha.

![Nossa foto com as etiquetas apontando exatamente para o que cada uma muda na cena](img/onde-troca.jpg)

O jeito mais fácil é abrir [prompts/para-preencher.txt](prompts/para-preencher.txt), copiar tudo no botão do alto da tela e colar em qualquer conversa com IA (Muse, ChatGPT, Claude ou Gemini). Antes de enviar, troque os três `ESCREVA AQUI` pelos seus dados, em português mesmo. A IA devolve os 8 pedidos prontos, em inglês.

| Etiqueta | O que escrever | Nosso exemplo |
|---|---|---|
| `<<PESSOA>>` | `man` ou `woman` | `man` |
| `<<ROSTO>>` | pele, idade, cabelo, barba e uma marca | `tanned, 47, short salt-and-pepper hair and beard, laugh lines` |
| `<<CORPO>>` | seu jeito de corpo | `Fit, broad shoulders` |

No Nível 1, as sete etiquetas opcionais (`<<ROUPA>>`, `<<CAPA>>`, `<<SACOLA>>`, `<<REFLEXO>>`, `<<LUGAR>>`, `<<PREMIO>>` e `<<PLATEIA>>`) já vêm preenchidas com a nossa versão do pão dentro do arquivo. O segundo jeito, se você preferir fazer sem chat de IA, é copiar cada caixinha cinza abaixo para o bloco de notas e usar buscar e substituir nas etiquetas.

<details>
<summary><b>Truque 1.</b> Tenho dez fotos boas. Por que não mandar todas?</summary>

Cada uma tem outra luz, outro ângulo, outro dia. A IA mistura tudo e o rosto sai mole.

Uma selfie boa já funciona. Quer o rosto mais firme quando a cabeça vira? Faça como nós: três fotos na mesma luz e com a mesma camiseta (de frente, meio de lado e de perfil), coladas lado a lado numa imagem só. A IA vê uma pessoa por três lados, e não três pessoas.

</details>

### Passo 2. As quatro fotos

![Um pedido separado em blocos coloridos: tipo de filme, luz, quem aparece e onde está](img/ordem-do-pedido.jpg)

Aqui você gera as 4 cenas paradas com o seu rosto, prontas para virar vídeo.

Anexe sua foto do rosto no gerador de imagem, cole o pedido pronto da Foto 1 e repita nas outras três usando sempre a mesma foto. Os pedidos ficam em inglês porque as IAs seguem melhor câmera e luz em inglês; na tela do vídeo vai tudo em português.

> [!WARNING]
> Não mexa na primeira frase das fotos, em `No text, no letters, no logos anywhere` nem em `two arms, five fingers per hand`.

<details>
<summary><b>Truque 2.</b> Por que começar pelo tipo de filme e descrever a luz assim?</summary>

As primeiras palavras pesam mais. Por isso abrimos com `Frame of a high-end street fashion film` e descrevemos luz que a IA sabe desenhar (`hard early morning sun, crisp shadows`), em vez de palavras vazias como "bonito" ou "cinematográfico", mais `real skin with pores` para a pele não virar plástico.

</details>

#### Foto 1: o portão

<img src="img/01-portao.jpg" alt="Homem de camisa vermelha aberta saindo de um portão azul com sacola de pano e parede amarela atrás" width="240">

```text
Frame of a high-end street fashion film, vertical 9:16: hard early morning sun, crisp shadows, real skin with pores, deep focus, true saturated colours, no background blur. No text, no letters, no logos anywhere. Adult <<PESSOA>>, two arms, five fingers per hand. Image 1 is the <<PESSOA>>'s face: keep it exactly: <<ROSTO>>. Outfit in every picture: <<ROUPA>>. <<CORPO>>. Low camera at knee height looking up: the <<PESSOA>> steps out of a rusty blue garden gate of a small Brazilian house onto the pavement, full body, one foot forward, <<CAPA>> blowing back in the wind like a cape, chin up, <<SACOLA>> in one hand. A plain wide pale yellow wall behind the <<PESSOA>>.
```

#### Foto 2: o rosto

<img src="img/02-rosto.jpg" alt="Close sério do rosto com uma bandeja de pães dourados refletida nas duas lentes dos óculos" width="240">

```text
Frame of a high-end street fashion film, vertical 9:16: hard early morning sun, crisp shadows, real skin with pores, deep focus, true saturated colours, no background blur. No text, no letters, no logos anywhere. Adult <<PESSOA>>, two arms, five fingers per hand. Image 1 is the <<PESSOA>>'s face: keep it exactly: <<ROSTO>>. Outfit in every picture: <<ROUPA>>. <<CORPO>>. Tight close shot of the <<PESSOA>>'s face and collar, straight on, dead serious; in both lenses of the sunglasses <<REFLEXO>> is reflected. Plain pale blue wall behind the <<PESSOA>>.
```

#### Foto 3: a padaria

<img src="img/03-padaria.jpg" alt="Saco de pão segurado contra o peito diante do balcão, com dois padeiros admirados atrás" width="240">

```text
Frame of a high-end street fashion film, vertical 9:16: hard early morning sun, crisp shadows, real skin with pores, deep focus, true saturated colours, no background blur. No text, no letters, no logos anywhere. Adult <<PESSOA>>, two arms, five fingers per hand. Image 1 is the <<PESSOA>>'s face: keep it exactly: <<ROSTO>>. Outfit in every picture: <<ROUPA>>. <<CORPO>>. Inside <<LUGAR>>: the <<PESSOA>> stands with the back to the counter, waist up, turning to the camera over one shoulder, holding <<PREMIO>> against the chest like a trophy. Behind the counter <<PLATEIA>> stare at the <<PESSOA>> in awe.
```

**Palpite:** `no background blur` pede fundo sem desfoque. É só estilo?

<details>
<summary><b>Truque 3.</b> Para que serve o fundo nítido e a parede lisa?</summary>

Borda nítida recorta muito melhor no editor, e fundo nítido aguenta o zoom nos padeiros. A parede lisa atrás ainda vira uma prateleira vazia para a palavra gigante.

</details>

#### Foto 4: a rua

<img src="img/04-rua.jpg" alt="Caminhando no meio da rua de casas coloridas, mão nos óculos, saco de pão no braço e pombas levantando voo" width="240">

```text
Frame of a high-end street fashion film, vertical 9:16: hard early morning sun, crisp shadows, real skin with pores, deep focus, true saturated colours, no background blur. No text, no letters, no logos anywhere. Adult <<PESSOA>>, two arms, five fingers per hand. Image 1 is the <<PESSOA>>'s face: keep it exactly: <<ROSTO>>. Outfit in every picture: <<ROUPA>>. <<CORPO>>. Seen from the front, full body, wide lens: the <<PESSOA>> walks towards the camera down the middle of a sunny empty Brazilian side street, <<PREMIO>> under one arm, one hand adjusting the sunglasses, a flock of pigeons bursting up around the <<PESSOA>>, coloured houses left and right.
```

<details>
<summary><b>Truque 4.</b> Saiu um sexto dedo na foto. O vídeo conserta?</summary>

Não, ele vai junto, porque o clipe começa da foto. Refaça a foto, que sai bem mais barato.

</details>

![As mesmas 4 fotos feitas com os mesmos pedidos trocando só as três etiquetas obrigatórias para outra pessoa](img/outra-pessoa.jpg)

As fotos de baixo saíram de uma única selfie, trocando só `<<PESSOA>>`, `<<ROSTO>>` e `<<CORPO>>`.

Agora olhe de novo a terceira dela: a IA inventou cartazes com letras na parede, mesmo com o pedido proibindo texto. Essa a gente refaria. Só avance quando as 4 fotos tiverem o mesmo rosto, cinco dedos por mão e nenhuma letra.

### Passo 3. Os quatro clipes

![Uma foto parada ao lado do clipe em movimento que ela vira](img/foto-vira-clipe.jpg)

Neste passo cada foto vira um clipe mudo de 4 ou 5 segundos (17 segundos gerados para usar menos de 15 no corte).

Anexe cada foto aprovada no gerador de vídeo, cole o pedido dela e ajuste a duração indicada no título. Confira se o rosto e a roupa ficam iguais do começo ao fim.

> [!TIP]
> Se for gerar no Muse Video 2, troque a última frase de cada clipe de `No music, no text on the picture.` para `No speech, no music.`, porque a Meta avisa que citar algo indesejado pode fazer isso aparecer.

#### Clipe 1: o portão (4 s)

```text
One unbroken shot, low camera gliding backwards in front of the <<PESSOA>>, who is already walking with heavy confident steps, <<CAPA>> billows like a cape, <<SACOLA>> swings, the chin turns slowly to the camera. High-end street fashion film, slow motion, full of swagger, dead serious. The <<PESSOA>>'s face, sunglasses and clothes do not change. No music, no text on the picture.
```

<details>
<summary><b>Truque 5.</b> Por que "já está andando" e não "começa a andar"?</summary>

Clipe que nasce de foto tende a segurar a pose no início. Com `is already walking`, já entra movimento na primeira batida.

</details>

#### Clipe 2: o rosto (4 s)

```text
One unbroken shot, very slow push in: the <<PESSOA>> pulls the sunglasses down the nose with one finger, looks straight into the camera over the rim, raises one eyebrow, pushes them back up. High-end street fashion film, slow motion, full of swagger, dead serious. The <<PESSOA>>'s face, sunglasses and clothes do not change. No music, no text on the picture.
```

#### Clipe 3: a padaria (4 s)

```text
One unbroken shot, the camera circles slowly half around the <<PESSOA>>, who turns head and shoulders to the camera and lifts <<PREMIO>> a little like a trophy; behind the counter <<PLATEIA>> stare, one drops the jaw, one slowly claps. High-end street fashion film, slow motion, full of swagger, dead serious. The <<PESSOA>>'s face, sunglasses and clothes do not change. No music, no text on the picture.
```

#### Clipe 4: a rua (5 s)

```text
One unbroken shot, the camera glides backwards in front of the <<PESSOA>>, who is already walking towards us, pigeons burst up and fly past the camera on both sides, <<CAPA>> waves, the hand comes down from the sunglasses, the eyes never leave the camera. High-end street fashion film, slow motion, full of swagger, dead serious. The <<PESSOA>>'s face, sunglasses and clothes do not change. No music, no text on the picture.
```

<details>
<summary><b>Truque 6.</b> E se eu pedir 10 segundos, para sobrar?</summary>

Quanto mais longo o clipe, mais o rosto pode mudar, e cada cena fica só 2 a 3 segundos na tela. A penúltima frase também trava o que não pode mudar até o fim.

</details>

### Passo 4. A música

Neste passo você sai com a faixa de 130 BPM que guia todos os cortes.

O caminho mais curto é usar a nossa: [baixe a música aqui](https://github.com/meetgabs/como-fazer-video-com-ia/raw/main/receitas/acabou-o-pao/musica-130bpm.mp3). Ela foi feita com IA, é livre para o seu vídeo e já começa na batida certa.

Quer fazer a sua? Este foi o nosso pedido, pedaço por pedaço:

![O pedido da música dividido em seis pedaços: sem voz e duração, estilo, velocidade, instrumentos, como começa e para que serve](img/pedido-da-musica.jpg)

Abra o site da Mureka, troque o que quiser e gere a música. Na nossa, a força total só chegou lá pela batida 45, então pulamos as 44 primeiras.

```text
Instrumental only, no vocals, 40 seconds. Hard Brazilian phonk, 130 BPM exactly, distorted 808 bass, punchy kick, sharp cowbell melody that sticks in the head, crisp claps on two and four, dark and swaggering. Two seconds of filtered beat, then the full drop and it stays at full power to the end. Very clear steady beat for cutting pictures on.
```

<details>
<summary><b>Truque 7.</b> Por que a música vem antes dos cortes?</summary>

Ela marca onde cortar. Divida 60 pelo BPM (`60 ÷ 130 = 0,46 s` por batida), e cada corte cai num múltiplo disso. Outra música usa a mesma conta.

</details>

### Passo 5. A montagem

![Linha do tempo com as 32 batidas mostrando cada cena do filme em sequência](img/linha-do-tempo.jpg)

Aqui os 4 clipes viram o vídeo pronto de 14,75 segundos (24 quadros por segundo), parecendo 8 cenas.

Coloque a música no editor (a nossa já começa no ponto; se fez a sua, comece onde ela fica forte), corte os clipes seguindo a tabela e adicione os textos e os sons. Nas duas linhas finais, coloque o seu aviso dizendo que foi feito com IA e o seu convite.

| Batidas (tempo) | De onde vem a imagem | O que entra na tela |
|---|---|---|
| 1 a 4 (0 a 1,8 s) | Clipe do rosto | `ACABOU`, depois `O PÃO.` na frente |
| 5 a 8 (1,8 a 3,7 s) | Clipe do portão | Atrás, uma por batida: `ELE`, `FOI`, `BUSCAR`, `PÃO` |
| 9 e 10 (3,7 a 4,6 s) | Três faixas recortadas dos clipes | Chinelo, óculos e tronco chegando pelas laterais, ficando juntos |
| 11 e 12 (4,6 a 5,5 s) | Portão congelado e recortado | Figurinha com `MEIA BRANCA +200`, `CHINELO +300`, `CORAGEM +1000` |
| 13 a 16 (5,5 a 7,4 s) | Clipe da padaria | Atrás, sete linhas de `QUENTINHO` |
| 17 e 18 (7,4 a 8,3 s) | Zoom nos padeiros (mesmo clipe) | `ATÉ O PADEIRO BATEU PALMA` |
| 19 a 24 (8,3 a 11,1 s) | Clipe da rua | Atrás: `MISSÃO` (2 batidas) e `CUMPRIDA` (4 batidas, vermelha nas 2 últimas) |
| 25 a 32 (11,1 a 14,75 s) | Segunda metade do clipe do rosto em meia velocidade | Bolha `"amor... e o LEITE?"`, seu aviso de que é IA e seu convite |

#### Palavra atrás da pessoa

![Três camadas empilhadas: clipe original embaixo, palavra no meio e pessoa recortada sem fundo por cima](img/camadas.jpg)

Empilhe três camadas no mesmo ponto do tempo: o clipe normal embaixo, a palavra no meio e uma cópia do mesmo clipe sem fundo por cima.

**Palpite:** `ACABOU` tem contorno preto e `FOI` não tem. Por quê?

<details>
<summary><b>Truque 8.</b> Quando a palavra leva contorno?</summary>

Na frente do rosto, sempre, para dar leitura. Atrás da pessoa, nunca, porque contorno atrás entrega o truque das camadas.

</details>

#### Soco na batida

![Palavra entrando 28% maior e assentando em 100% em 0,13 segundo](img/soco.jpg)

Cada palavra gigante entra 28% maior e assenta no tamanho certo em `0,13 s` (um quarto de batida). Mais devagar que isso fica com cara de apresentação de slide.

#### Figurinha e faixas

![Pessoa congelada e recortada com borda branca cercada pelas três etiquetas de pontuação](img/figurinha.jpg)

Nas batidas 9 e 10, as três faixas entram uma após a outra pelas laterais e ficam juntas na tela. Nas 11 e 12, congele o clipe do portão, recorte você com uma borda branca e suba as três etiquetas.

#### Sombras da rua, sons e silêncio

Na rua, as sombras coloridas são três cópias da sua silhueta recortada (amarela, vermelha e azul), cada uma mais para o lado, trocando de lado a cada batida. Nos sons, ponha uma pancada em `ACABOU` e `O PÃO.`, um pop em cada faixa e etiqueta, um som de vento logo antes das trocas de cena e uma notificação de celular na última mensagem.

> [!IMPORTANT]
> Na batida 25 a música para de uma vez, sem diminuir o volume aos poucos. A graça do final está nesse silêncio.

### Passo 6. A folha de quadros

![Folha com 18 quadros parados do vídeo pronto, um para cada momento](img/folha.jpg)

Este passo encontra erros de margem e tamanho antes de você exportar o vídeo final.

Tire 18 prints (um de cada momento) e olhe tudo junto na tela. Confira se nada ficou embaixo nem na borda direita, onde o Instagram coloca legenda e botões.

![Antes e depois dos dois erros que a folha pegou: etiqueta sobre o rosto e cortada na borda, e PÃO pequeno demais](img/erros.jpg)

<details>
<summary><b>Truque 9.</b> Palpite: que dois erros a nossa folha pegou?</summary>

Uma etiqueta da figurinha em cima do rosto com outra cortada na borda, e um `PÃO` pequeno demais para ler em uma batida só.

</details>

**Nível 1 fechado?**

- [ ] Mesmo rosto nas 4 cenas
- [ ] Cinco dedos por mão
- [ ] Música para seca na batida 25
- [ ] Final avisa que foi feito com IA
- [ ] 18 quadros conferidos fora das bordas do Instagram

## Nível 2: sua roupa, sua missão

Aqui você troca a roupa, o lugar e o objeto pela sua própria missão, mantendo as mesmas 32 batidas.

Abra de novo [prompts/para-preencher.txt](prompts/para-preencher.txt) e preencha também as sete etiquetas opcionais lá no topo (mantenha óculos escuros na roupa, porque a Foto 2 e o Clipe 2 dependem deles). Na tela do editor, troque as palavras, as etiquetas e a mensagem final.

| Etiqueta | O que muda nos pedidos |
|---|---|
| `<<ROUPA>>` | roupa completa (igual nas 4 fotos) |
| `<<CAPA>>` | peça que esvoaça na Foto 1 e nos Clipes 1 e 4 |
| `<<SACOLA>>` | objeto vazio na saída (Foto 1 e Clipe 1) |
| `<<REFLEXO>>` | o que aparece nas lentes dos óculos (Foto 2) |
| `<<LUGAR>>` | lugar da vitória (Foto 3) |
| `<<PREMIO>>` | objeto cheio (Fotos 3 e 4, Clipe 3) |
| `<<PLATEIA>>` | quem fica admirado atrás (Foto 3 e Clipe 3) |

Quer o seu corpo também nas cenas de corpo inteiro? Anexe uma foto de corpo inteiro depois da foto do rosto e cole esta frase logo antes de `Outfit`:

```text
Image 2 is the person's body: keep the build and proportions.
```

<details>
<summary><b>Truque 10.</b> Como a IA sabe qual foto é o rosto?</summary>

Pelo número, que é a ordem em que você anexa. Se inverter, ela puxa o detalhe errado da foto errada. Diga o que é cada foto e evite passar de quatro, porque mais que isso piora.

</details>

<details>
<summary><b>Truque 11.</b> Sem padaria, preciso de alguém reagindo no fundo?</summary>

Precisa. Plantamos os padeiros na Foto 3 para depois dar zoom neles e tirar duas cenas de uma foto só.

</details>

**Nível 2 fechado?**

- [ ] `<<ROUPA>>` igual nas 4 fotos
- [ ] Objeto e lugar trocados nas etiquetas e na tela
- [ ] Alguém reagindo no fundo da Foto 3

## Nível 3: sua ideia no nosso esqueleto

Com os mesmos 4 papéis e as mesmas 32 batidas, você monta qualquer história do zero.

| Papel | O que entra na cena |
|---|---|
| Foto 1, saída | Corpo inteiro saindo de casa, parede lisa atrás |
| Foto 2, rosto | Close sério com `<<REFLEXO>>` nas lentes |
| Foto 3, vitória | `<<PREMIO>>` no peito e `<<PLATEIA>>` admirada atrás |
| Foto 4, volta | Andando de frente no meio da rua |
| Batida 25 | Mensagem no silêncio que estraga a vitória |

Mantenha a abertura e o fechamento dos moldes abaixo e troque o miolo pela sua cena, usando as etiquetas da sua ficha.

Molde da foto:

```text
Frame of a high-end street fashion film, vertical 9:16: hard early morning sun, crisp shadows, real skin with pores, deep focus, true saturated colours, no background blur. No text, no letters, no logos anywhere. Adult <<PESSOA>>, two arms, five fingers per hand. Image 1 is the <<PESSOA>>'s face: keep it exactly: <<ROSTO>>. Outfit in every picture: <<ROUPA>>. <<CORPO>>. (onde está a câmera, o que faz com <<SACOLA>> ou <<PREMIO>>, e o que aparece atrás).
```

Molde do clipe:

```text
One unbroken shot, (um movimento de câmera): the <<PESSOA>> is already (uma ação). High-end street fashion film, slow motion, full of swagger, dead serious. The <<PESSOA>>'s face, sunglasses and clothes do not change. No music, no text on the picture.
```

**Palpite:** dá para pedir duas ações legais no mesmo clipe de 4 segundos?

<details>
<summary><b>Truque 12.</b> Por que pedir uma ação e um movimento de câmera só?</summary>

Com duas ações em 4 segundos, as duas saem pela metade. Também proibimos texto na foto porque a IA escreve errado e inventa marcas; as palavras sempre entram no editor.

</details>

**Nível 3 fechado?**

- [ ] Primeira frase das fotos e última dos clipes intactas
- [ ] Uma ação e um movimento de câmera por clipe
- [ ] Mensagem final caindo no silêncio

---

O original foi feito com IA pelo time do Gabs, usando um adulto inventado. Fez o seu? Marque [@meet.gabs](https://www.instagram.com/meet.gabs/).
