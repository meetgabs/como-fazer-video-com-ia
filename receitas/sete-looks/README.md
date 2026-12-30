# Sete looks, um giro

No fim desta página você tem um vídeo vertical de 7,4 segundos em loop infinito: você girando no mesmo lugar e trocando de roupa sete vezes, sem ninguém perceber onde o vídeo termina.

<img src="img/previa.gif" alt="Prévia animada do vídeo Sete looks, um giro" width="240">

Primeira vez no GitHub? Você só precisa de um gesto: toda caixinha cinza tem um botão pequeno de copiar no canto. Tocou nele, copiou o texto inteiro.

Se quiser que uma IA vá montando tudo com você, copie e cole esta frase no Muse (ou no ChatGPT, Claude ou Gemini):

```text
Abra https://github.com/meetgabs/como-fazer-video-com-ia/blob/main/receitas/sete-looks/MUSE.md e siga as instruções de lá comigo, uma pergunta de cada vez.
```

Mesmo usando a IA, leia até o fim: há **12 truques** escondidos atrás de perguntas pelo caminho. Tente adivinhar antes de abrir, porque eles servem para o seu próximo vídeo também.

O guia tem três níveis. O primeiro coloca os nossos sete looks em você, e o jeito mais fácil de começar é usando uma foto sua de corpo inteiro, que já pula o primeiro pedido. No segundo você veste roupas do seu guarda-roupa ou de uma loja com a sua própria pergunta na tela. No terceiro você leva o mesmo truque do giro para longe das roupas: cômodos, cores de cabelo, estações ou décadas.

## O que juntar e onde fazer

![O que você vai juntar: uma foto sua de corpo inteiro, os pedidos prontos, a música e um editor de vídeo](img/ingredientes.jpg)

Você só precisa de uma foto sua de corpo inteiro (ou de uma selfie do seu rosto, se quiser gerar o primeiro look do zero), um gerador de imagem que edite fotos, um gerador de vídeo a partir de foto, uma música de 130 BPM e um editor de vídeo comum (como o CapCut). Se quiser ver os pedidos exatamente como a gente usou no vídeo original, eles ficam em [prompts/os-nossos.txt](prompts/os-nossos.txt).

| O que | Onde | Bom saber |
|---|---|---|
| 7 fotos (ou 6, usando sua foto no look 1) | Seedream 5.5 | Foi o que usamos neste vídeo. |
| 7 clipes de 2 segundos (a partir de foto) | Grok Imagine Video 1.5 Lite | Foi o que usamos neste vídeo. |
| Música (130 BPM) | Mureka (no site próprio) | Foi o que usamos neste vídeo. É a mesma música de *Acabou o pão*. |
| Outra opção de clipe | Seedance 2.0 Mini, no Dreamina (do CapCut) | Ainda não testamos esta receita nele. |
| Outra opção de clipe | Omni Flash 1.2 ou Veo 3.1 Lite, no Google Flow | Ainda não testamos esta receita neles. |
| Outra opção de clipe | Muse Video 2, dentro do Muse | Ainda não testamos. Faz clipes de pelo menos 4 segundos, então você gera 4 e usa os primeiros 2 a 3 segundos. |

## Nível 1: os nossos looks, em você

### Passo 1. Sua foto e a ficha

![Foto certa de corpo inteiro diante de uma parede lisa com luz de janela ao lado de fotos erradas com pés cortados ou fundo bagunçado](img/sua-foto.jpg)

Neste passo você sai com a sua foto base e com os pedidos prontos para vestir os sete looks.

O caminho mais curto é começar com uma foto sua de corpo inteiro já pronta. Encoste o celular na altura do peito, fique diante de uma parede lisa com luz natural de janela e confira se os pés aparecem inteiros no quadro, com um pouco de ar acima da cabeça e abaixo dos pés. Apoie o peso na perna esquerda, coloque a mão direita no quadril e deixe o braço esquerdo solto. Essa foto já vira o seu Look 1, e você pula o primeiro pedido inteiro. Use apenas foto sua, de quem concordou em aparecer ou de um adulto inventado.

<details>
<summary><b>Truque 1.</b> Por que uma foto sua de corpo inteiro é o jeito mais fácil de começar?</summary>

Quando a sua foto entra direto como Foto 1, a IA não precisa adivinhar o seu rosto nem o seu corpo do zero. Ela só troca a roupa por cima de você, mantendo sua altura, seus ombros e seu enquadramento reais desde o primeiro quadro.

</details>

Se você preferir gerar o Look 1 a partir de uma selfie do rosto (ou criar uma pessoa adulta inventada), também funciona muito bem.

![Foto de corpo inteiro com as etiquetas apontando exatamente para o que cada uma muda na cena](img/onde-troca.jpg)

Abra [prompts/para-preencher.txt](prompts/para-preencher.txt), copie tudo no botão do alto da tela e cole em qualquer conversa com IA (Muse, ChatGPT, Claude ou Gemini). Antes de enviar, troque os três `ESCREVA AQUI` pelos seus dados, em português mesmo. A IA devolve os 8 pedidos prontos, em inglês.

| Etiqueta | O que escrever | Nosso exemplo |
|---|---|---|
| `<<PESSOA>>` | `man` ou `woman` | `woman` |
| `<<ROSTO>>` | idade, pele, cabelo, barba e uma marca | `24, deep brown skin, long thin box braids with gold cuffs, tiny nose stud` |
| `<<CORPO>>` | seu jeito de corpo | `Fit, small waist, long legs` |

No Nível 1, os sete looks (`<<LOOK-1>>` a `<<LOOK-7>>`) já vêm preenchidos dentro do arquivo com o nosso guarda-roupa: dia a dia, festa, treino, inverno, carnaval, praia e trabalho. Se você usou a sua própria foto de corpo inteiro como Foto 1, nem precisa preencher `<<ROSTO>>` nem `<<CORPO>>`: basta trocar `<<PESSOA>>` nos pedidos das roupas e do giro, ou copiar direto as caixinhas abaixo para o bloco de notas e usar buscar e substituir.

### Passo 2. As sete fotos

![Comparação mostrando o jeito certo, editando sempre a partir da Foto 1, e o jeito errado, editando em cadeia uma foto depois da outra](img/sempre-da-primeira.jpg)

Aqui você sai com as 7 fotos paradas na mesma pose, na mesma luz e na mesma altura dentro do quadro, mudando apenas a roupa e os sapatos.

> [!WARNING]
> Não mexa na frase da pose, em `Only the clothes and shoes change`, em `The clothes adapt to the body, never the body to the clothes` nem em `Nothing printed on the clothes, no logos, no text`.

#### Foto 1: o primeiro look (pule se usar sua própria foto de corpo inteiro)

Se você não tirou a foto de corpo inteiro, anexe sua foto do rosto como primeira imagem e cole o pedido abaixo no gerador de imagem.

```text
Full-length vertical 9:16 fashion photo, straight on, camera at chest height, seamless plain light warm grey studio paper behind and below, soft even daylight from the left, real skin with pores, sharp everywhere. No text, no logos, nothing printed on the clothes. One adult <<PESSOA>>, two arms, five fingers per hand. Image 1 is the <<PESSOA>>'s face: keep it exactly: <<ROSTO>>. <<CORPO>>. The <<PESSOA>> stands in the middle, whole body with feet in the frame and a little space above the head and below the feet, weight on the left leg, right hand on the hip, left arm relaxed, chin up, a confident small smile, looking into the camera. The clothes adapt to the body, never the body to the clothes. Outfit: <<LOOK-1>>.
```

#### Fotos 2 a 7: as seis trocas de roupa (anexe sempre a Foto 1)

Agora anexe a **Foto 1 aprovada** (sua foto de corpo inteiro ou a imagem gerada acima) e cole o pedido do Look 2 abaixo.

```text
Edit image 1. Only the clothes and shoes change. The same <<PESSOA>>, the same face, hair, body shape, pose, hand on the hip, height in the frame, wall, floor, light and framing stay exactly the same. The clothes adapt to the body, never the body to the clothes. Nothing printed on the clothes, no logos, no text. Two arms, five fingers per hand. New outfit: <<LOOK-2>>.
```

Os outros cinco pedidos (`<<LOOK-3>>` até `<<LOOK-7>>`) são palavra por palavra iguais a esse, mudando apenas o número do look no final. Os seis já vêm prontos e separados dentro de [prompts/para-preencher.txt](prompts/para-preencher.txt), então você não precisa editar nada na mão. Para cada novo look, volte e anexe sempre a Foto 1.

**Palpite:** se o Look 2 ficou incrível, não é mais rápido gerar o Look 3 a partir dele?

<details>
<summary><b>Truque 2.</b> Por que editar sempre a partir da Foto 1, e nunca da foto anterior?</summary>

Uma edição em cima de outra edição vai deformando o rosto, a altura e a luz aos poucos. Quando chega no quinto ou sexto look, já parece outra pessoa em outro estúdio. Voltando sempre para a Foto 1, os sete looks nascem exatamente da mesma base.

</details>

<details>
<summary><b>Truque 3.</b> Por que pedir que a roupa se adapte ao corpo, e nunca o contrário?</summary>

Sem `The clothes adapt to the body, never the body to the clothes`, um casaco longo ou um vestido justo pode mudar a sua cintura, alongar as pernas ou alterar a sua altura na foto. Quando o corpo encolhe ou cresce de uma cena para outra, o corte dá um pulo na hora.

</details>

<details>
<summary><b>Truque 4.</b> Por que manter a pose, a parede lisa e a mesma luz em todas as fotos?</summary>

A pose e o cenário fazem parte do truque. Nos cortes em que a pessoa está de frente (do look 2 para o 3, do 4 para o 5 e do 6 para o 7), a mão no quadril, o peso na mesma perna, a altura da cabeça e os pés precisam cair no mesmo ponto da tela. E com parede lisa e a mesma luz, nada atrás de você pula entre um look e outro, deixando só a roupa trocar.

</details>

![Os sete looks originais lado a lado: dia a dia, festa, treino, inverno, carnaval, praia e trabalho](img/os-7-looks.jpg)

Coloque as sete fotos lado a lado antes de ir para o vídeo. Confira se a sua altura no quadro, a mão no quadril, os pés no chão e a luz na parede ficaram iguais em todas, com cinco dedos por mão e nada escrito nas roupas. Se um look saiu mais perto ou mais longe da câmera, refaça só aquela foto.

![Teste feito com um homem adulto inventado de cabelo curto usando os mesmos pedidos](img/outra-pessoa.jpg)

Testamos a mesma receita com outra pessoa, um homem adulto inventado de cabelo curto, trocando só a ficha. E esse teste rendeu a melhor lição desta receita.

<details>
<summary><b>Truque 5.</b> Palpite: por que a IA inventou uma mancha de luz no chão nas fotos 2 e 3 do teste acima?</summary>

Porque o nosso pedido antigo dizia para manter a "mancha de luz" no chão. A primeira foto do homem não tinha mancha nenhuma, mas só de o pedido citar essas palavras a IA desenhou uma mancha nas fotos 2 e 3. Tiramos essas duas palavras e deixamos só `wall, floor, light and framing`. A lição vale para qualquer pedido de edição: nunca mencione algo que não existe na foto original.

</details>

### Passo 3. Os sete clipes

![Um clipe de giro aberto em seis quadros seguidos, com o momento exato de costas destacado](img/o-giro.jpg)

Neste passo cada uma das 7 fotos vira um clipe mudo de 2 segundos com o mesmo giro rápido para a esquerda. São 14 segundos gerados no total para usar 7,4 segundos no filme pronto.

Anexe cada foto aprovada no gerador de vídeo, ajuste a duração para 2 segundos e cole exatamente o mesmo pedido abaixo em todas as sete.

> [!TIP]
> Se for gerar no Muse Video 2, o clipe tem no mínimo 4 segundos: gere 4 segundos e use os primeiros 2 a 3 segundos na montagem. Comece o pedido com `One continuous shot, no cuts. The clip opens directly on @Image1.` e troque a última frase (`No text.`) para `No speech, no music.`.

```text
One unbroken shot at real speed, fixed camera, no zoom. From the pose the <<PESSOA>> at once swings the hips and turns the whole body sharply to the left in one quick, confident dance move, so that hair and clothes swirl; the feet stay on the spot, the eyes come back to the camera with a smile. Nobody speaks. Face, clothes, wall and light do not change. The clothes are completely plain, without any label or patch. No text.
```

<details>
<summary><b>Truque 6.</b> Posso mudar umas palavrinhas do pedido de giro entre um look e outro?</summary>

Não mude uma palavra. Outro texto produz outro ritmo ou outro jeito de virar, e depois os clipes não casam. Também nunca tire `fixed camera, no zoom`: se a câmera aproximar ou balançar, nenhum par de clipes encaixa na montagem.

</details>

<details>
<summary><b>Truque 7.</b> Dois segundos não é curto demais? Por que não pedir cinco?</summary>

Dois segundos bastam para um giro completo e firme. Gerando 14 segundos ao todo para aproveitar 7,4 segundos, você gasta menos cota e evita que o gerador invente movimentos extras depois que o giro já terminou.

</details>

**Palpite:** cabelo comprido e vestido solto escondem bem a troca no meio do giro. Quem tem cabelo curto perde o efeito?

<details>
<summary><b>Truque 8.</b> Como esconder o corte no giro se o meu cabelo é curto?</summary>

Mesmo com cabelo curto, o próprio giro de costas já basta para esconder a troca, como vimos no teste com o homem. Peças com movimento ajudam ainda mais a fazer papel de cortina, como a jaqueta verde e a toalha no ombro dele, ou um casaco aberto, um cachecol e uma camisa aberta.

</details>

![Comparação do erro real no bolso traseiro do jeans: à esquerda uma etiqueta de marca inventada pela IA e à direita o bolso limpo depois de refazer](img/erro-do-bolso.jpg)

<details>
<summary><b>Truque 9.</b> Palpite: a foto do jeans estava impecável. Por que tivemos que refazer o clipe dele?</summary>

Porque a foto só mostra a frente. Quando a personagem virou de costas no giro, a IA inventou uma etiqueta de marca no bolso traseiro da calça. Refizemos o clipe do look 1 pedindo o bolso totalmente liso (`completely plain, without any stitching, label or patch`), e já deixamos o aviso contra etiquetas dentro do pedido pronto acima.

</details>

### Passo 4. A música

Neste passo você prepara a faixa de 130 BPM que dita o tamanho exato de cada pedaço do vídeo.

Usamos a mesma música de *Acabou o pão*, feita no site da Mureka com o pedido abaixo. Se você já tem essa faixa salva ou prefere outra música de 130 BPM, pode usar direto. Só não comece do segundo zero: pule a entrada mais calma e corte direto no trecho em que a música está em força total.

```text
Instrumental only, no vocals, 40 seconds. Hard Brazilian phonk, 130 BPM exactly, distorted 808 bass, punchy kick, sharp cowbell melody that sticks in the head, crisp claps on two and four, dark and swaggering. Two seconds of filtered beat, then the full drop and it stays at full power to the end. Very clear steady beat for cutting pictures on.
```

<details>
<summary><b>Truque 10.</b> Por que a música entra antes de cortar os clipes?</summary>

Porque o andamento da música define quanto dura cada pedaço. Divida 60 pelo BPM (`60 ÷ 130 = 0,46 s` por batida). Cada pedaço dura 2 batidas (`0,92 s`), então os 8 pedaços fecham certinho em 16 batidas (`7,4 s`). Se escolher outra música, faça a mesma conta com o BPM dela.

</details>

### Passo 5. A montagem: o corte do giro

![Linha do tempo com os 8 pedaços de duas batidas cada, indo do look 1 ao look 7 e fechando com o look 1 ao contrário](img/linha-do-tempo.jpg)

Aqui está o coração desta receita. Com os 7 clipes mudos e a música em 130 BPM, você monta um vídeo vertical de 7,4 segundos a 24 quadros por segundo, dividido em 8 pedaços de 2 batidas (`0,92 s`) cada. Todo o segredo está em três movimentos feitos nessa ordem: primeiro achar o quadro de costas em cada clipe, depois alternar os dois tipos de corte nos 8 pedaços, e por último rodar o oitavo pedaço ao contrário.

#### 1. Primeiro, ache o momento "de costas" em cada clipe

Antes de fazer qualquer corte, abra os 7 clipes um por um no editor e corra quadro a quadro até o instante exato em que a pessoa está de costas para a câmera, com o cabelo ou a roupa voando. Coloque um marcador nesse ponto em cada clipe.

**Palpite:** se todos os 7 clipes usaram o mesmo pedido, posso cortar todos exatamente em `1,00 s`?

<details>
<summary><b>Truque 11.</b> Por que não dá para cortar todos os clipes no mesmo segundo?</summary>

Porque cada clipe gira numa velocidade um pouco diferente. No nosso vídeo original, o momento exato de costas aconteceu em `1,12 s` no look 1, `1,04 s` no look 2, `0,96 s` no look 3, `0,86 s` no look 4, `1,22 s` no look 5, `0,84 s` no look 6 (praia) e `1,08 s` no look 7 (terno). Alinhe sempre pela posição do quadril e dos pés no quadro de costas, nunca pelo relógio.

</details>

#### 2. Os dois cortes que enganam o olho

![Os dois tipos de corte lado a lado: em cima a troca no meio do giro com a pessoa de costas, embaixo a troca na pose parada de frente](img/os-dois-cortes.jpg)

O vídeo alterna o tempo inteiro entre dois tipos de emenda:

- **Corte no giro** (1 para 2, 3 para 4, 5 para 6 e 7 para 1): acontece exatamente no marcador "de costas", quando o movimento está no auge e o cabelo ou a roupa voa. O detalhe decisivo é que o próximo clipe **não entra do início**: ele entra exatamente no próprio marcador "de costas" dele, completando a volta de frente para a câmera.
- **Corte na pose** (2 para 3, 4 para 5 e 6 para 7): os dois clipes estão parados de frente na mesma pose, com a mão no quadril, o peso na mesma perna e a mesma altura no quadro. Como o corpo e o fundo não se mexem, o olho vê apenas a roupa trocar num instante.

#### 3. Os 8 pedaços na linha do tempo

Coloque a música no trecho em força total (16 batidas), marque os blocos de 2 batidas (`0,92 s`) e encaixe os 8 pedaços seguindo a tabela abaixo:

| Pedaço | Batidas (tempo) | Qual clipe entra e qual trecho usar | Onde acontece a troca | Número na tela |
|---|---|---|---|---|
| 1 | 1 e 2 (0,00 a 0,92 s) | Look 1 girando da pose até ficar de costas | Abertura na pose parada | `1` |
| 2 | 3 e 4 (0,92 a 1,85 s) | Look 2 saindo de costas até voltar para a pose | Corte no giro (de costas) | `2` |
| 3 | 5 e 6 (1,85 a 2,77 s) | Look 3 girando da pose até ficar de costas | Corte na pose (de frente) | `3` |
| 4 | 7 e 8 (2,77 a 3,69 s) | Look 4 saindo de costas até voltar para a pose | Corte no giro (de costas) | `4` |
| 5 | 9 e 10 (3,69 a 4,62 s) | Look 5 girando da pose até ficar de costas | Corte na pose (de frente) | `5` |
| 6 | 11 e 12 (4,62 a 5,54 s) | Look 6 saindo de costas até voltar para a pose | Corte no giro (de costas) | `6` |
| 7 | 13 e 14 (5,54 a 6,46 s) | Look 7 girando da pose até ficar de costas | Corte na pose (de frente) | `7` |
| 8 | 15 e 16 (6,46 a 7,40 s) | **Look 1 ao contrário**, voltando de costas até o primeiro quadro | Corte no giro (de costas) | `1` |

#### 4. O oitavo pedaço ao contrário (o loop invisível)

Em vez de usar o final normal do Clipe 1 para encerrar o vídeo, duplique o **Pedaço 1** (o trecho que vai do primeiro quadro até o momento de costas), jogue essa cópia na oitava posição e ative o efeito de inverter (tocar ao contrário) do editor.

Assim, o Look 7 gira até ficar de costas, passa o bastão para o Look 1 de costas, e o Look 1 desenrola o giro ao contrário até pousar exatamente no primeiro quadro do vídeo. Quando o vídeo recomeça em loop no Instagram, o último quadro e o primeiro são a mesma imagem, sem nenhum pulo.

#### 5. A pergunta e o número pulando na tela

Escreva `QUAL VOCÊ USARIA AMANHÃ?` numa área segura da tela, longe da legenda embaixo e dos botões na borda direita do Instagram. Em cada troca de roupa, coloque o número do look (`1` a `7`, voltando para `1` no oitavo pedaço) entrando 35% maior (`135%`) e assentando no tamanho normal (`100%`) em `0,12 s`.

<details>
<summary><b>Truque 12.</b> Por que fazer o número do look pular a cada troca?</summary>

Esse pulo rápido cumpre dois papéis de uma vez: avisa o olho no instante exato em que entrou uma roupa nova e entrega um número fácil para as pessoas escolherem nos comentários ao responder `QUAL VOCÊ USARIA AMANHÃ?`.

</details>

Antes de exportar, passe pelos 8 pontos de emenda quadro a quadro (incluindo a volta do último quadro para o primeiro) para conferir se quadril, pés e fundo ficam firmes em cada corte.

**Nível 1 fechado?**

- [ ] Todas as fotos novas editadas sempre a partir da Foto 1, com mesma altura, quadril, pés e luz
- [ ] Nenhuma letra, logo ou etiqueta inventada na frente ou nas costas
- [ ] Momento "de costas" marcado em cada um dos 7 clipes antes de cortar
- [ ] Oitavo pedaço é o Clipe 1 ao contrário, fechando o loop sem pulo
- [ ] Pergunta e números legíveis fora das bordas do Instagram

## Nível 2: seus looks, sua pergunta

Aqui você troca o nosso guarda-roupa pelas roupas que realmente quer mostrar, mantendo o mesmo giro e os mesmos 8 pedaços.

Abra de novo [prompts/para-preencher.txt](prompts/para-preencher.txt) e substitua `<<LOOK-1>>` a `<<LOOK-7>>` por peças reais do seu guarda-roupa ou looks de uma loja que você está pensando em comprar (descrevendo cor, tecido, comprimento e calçado). Troque também a pergunta na tela por uma que combine com a sua escolha, como uma dúvida de mala de viagem, festa ou trabalho.

Você também pode mudar a música (calculando o tempo de 2 batidas com `60 ÷ BPM × 2`) e até mudar quantos looks entram no vídeo. Só cuide de manter um **número ímpar** de looks (3, 5, 7 ou 9): assim o último look sempre termina de costas e devolve o giro certinho para o Look 1 ao contrário.

Em todas as trocas, mantenha intactas as frases que travam a mágica: a frase da pose, `Only the clothes and shoes change`, `The clothes adapt to the body, never the body to the clothes` e `fixed camera, no zoom`.

**Nível 2 fechado?**

- [ ] Looks descritos a partir do seu guarda-roupa ou de uma loja, todos editados da Foto 1
- [ ] Número ímpar de looks para fechar o loop no Look 1
- [ ] Pergunta na tela trocada para a sua dúvida
- [ ] Frases obrigatórias da pose, da adaptação da roupa e da câmera fixa intactas

## Nível 3: o mesmo truque, sem roupa nenhuma

Quando você enxerga o esqueleto da receita, percebe que ele não precisa ser sobre roupas. O mesmo giro invisível funciona para trocar de cômodo a cada volta, testar cores de cabelo diferentes, atravessar as estações do ano ou viajar por décadas.

O esqueleto tem apenas três regras fixas:

| Peça do esqueleto | O que nunca muda |
|---|---|
| Mesma pose | Todas as imagens nascem da Foto 1, com mesma altura, mesmo quadril, mesmos pés e mesmo enquadramento |
| Mesmo giro | Todas as fotos recebem o mesmo pedido de giro palavra por palavra, com `fixed camera, no zoom` |
| Corte de costas | A troca no giro cai sempre no quadro exato de costas, e o último pedaço é o Clipe 1 ao contrário |

No pedido de edição das fotos 2 em diante, troque apenas o que deve mudar (por exemplo, `Only the hair colour changes` ou `Only the room behind the person changes`, mantendo o resto travado):

```text
Edit image 1. Only (o que muda) changes. The same <<PESSOA>>, the same face, body shape, pose, hand on the hip, height in the frame and framing stay exactly the same. No logos, no text. Two arms, five fingers per hand. New version: (sua variação).
```

E no giro, mantenha o molde fechado e troque apenas o que gira junto, se fizer sentido:

```text
One unbroken shot at real speed, fixed camera, no zoom. From the pose the <<PESSOA>> at once swings the hips and turns the whole body sharply to the left in one quick, confident dance move, so that hair and clothes swirl; the feet stay on the spot, the eyes come back to the camera with a smile. Nobody speaks. Face, pose and light do not change. No text.
```

**Nível 3 fechado?**

- [ ] Mesma pose, mesma altura e mesmo enquadramento em todas as imagens
- [ ] Mesmo pedido de giro palavra por palavra, com `fixed camera, no zoom`
- [ ] Corte no giro no quadro exato de costas e Clipe 1 ao contrário no final

---

O original foi feito com IA pelo time do Gabs, usando uma pessoa adulta inventada. Fez o seu? Marque [@meet.gabs](https://www.instagram.com/meet.gabs/).
