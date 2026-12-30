# A mesma cena em 5 gêneros

No fim desta página você tem uma briga minúscula contada em cinco filmes diferentes: novela, terror, faroeste, romance e ficção científica, com a mesma frase abrindo cada cena e uma virada no final.

<img src="img/previa.gif" alt="Prévia animada do vídeo A mesma cena em 5 gêneros" width="240">

Primeira vez no GitHub? Você só precisa de um gesto: toda caixinha cinza tem um botão pequeno de copiar no canto. Tocou nele, copiou o texto inteiro.

Se quiser que uma IA vá montando tudo com você, copie e cole esta frase no Muse (ou no ChatGPT, Claude ou Gemini):

```text
Abra https://github.com/meetgabs/como-fazer-video-com-ia/blob/main/receitas/cinco-generos/MUSE.md e siga as instruções de lá comigo, uma pergunta de cada vez.
```

Mesmo usando a IA, leia até o fim: há **13 truques** escondidos atrás de perguntas pelo caminho. Tente adivinhar antes de abrir, porque eles servem para o seu próximo vídeo também.

O nosso vídeo completo tem 28,8 segundos a 24 quadros por segundo, feito com 9 fotos e 8 clipes. Para você não travar no começo, o guia tem três níveis: no primeiro você faz a **versão fácil** (5 fotos e 5 clipes, um por gênero) usando a nossa briga do iogurte com os rostos de duas pessoas; no segundo você inventa a sua própria briga com outro objeto e outras falas; no terceiro você destrava as cenas extras da versão grande ou troca os cinco gêneros por outros.

## O que juntar e onde fazer

![O que você vai juntar: duas fotos de rosto, os pedidos prontos, a música em cinco partes e um editor de vídeo](img/ingredientes.jpg)

Você precisa de **duas pessoas** (duas fotos de rosto, ou uma pessoa real e um adulto inventado), um gerador de imagem que aceite duas fotos de referência, um gerador de vídeo a partir de foto, as cinco falas gravadas (com uma voz de IA ou a sua, no celular), um gerador de música e um editor de vídeo comum (como o CapCut). Use apenas fotos suas ou de quem concordou em aparecer. Se quiser ver a versão fácil já preenchida com a nossa história do iogurte (não são os pedidos literais do vídeo grande), ela fica em [prompts/os-nossos.txt](prompts/os-nossos.txt).

| O que | Onde | Bom saber |
|---|---|---|
| 5 fotos (versão fácil; 9 na grande) | Seedream 5.5 | Foi o que usamos neste vídeo. |
| 5 clipes (versão fácil; 8 na grande) | Grok Imagine Video 1.5 Lite | Foi o que usamos neste vídeo. Os nossos clipes saíram mudos, com a boca mexendo certinho na fala. |
| As falas | ElevenLabs | Foi o que usamos neste vídeo. A sua voz gravada no celular também serve. |
| Música em 5 partes (50 segundos) | Mureka (no site próprio) | Foi o que usamos neste vídeo. |
| Outra opção de clipe | Seedance 2.0 Mini, no Dreamina (do CapCut) | Ainda não testamos esta receita nele. |
| Outra opção de clipe | Omni Flash 1.2 ou Veo 3.1 Lite, no Google Flow | Ainda não testamos esta receita neles. |
| Outra opção de clipe | Muse Video 2, dentro do Muse | Ainda não testamos. Faz clipes de pelo menos 4 segundos; gere um de cada vez. |

## Nível 1: a versão fácil, com os seus dois rostos

### Passo 1. As duas fotos de rosto e a ficha

![Duas fotos de rosto boas, de frente e com luz natural, ao lado de uma foto escura e de uma foto de lado](img/duas-fotos.jpg)

Neste passo você escolhe quem acusa (pessoa A) e quem é acusado (pessoa B), separa uma foto limpa de cada rosto e preenche a ficha dos 11 pedidos.

Uma selfie de frente na luz do dia, sem filtro pesado e sem óculos escuros, já resolve para cada pessoa. Se só uma pessoa quiser aparecer, tudo bem: você pode ser a pessoa A e inventar um adulto para ser a pessoa B (ou o contrário). Nunca use a foto de alguém sem permissão.

![Foto da cena de novela com as etiquetas apontando para a pessoa A, a pessoa B, o objeto e a roupa de festa](img/onde-troca.jpg)

Abra [prompts/para-preencher.txt](prompts/para-preencher.txt), copie tudo no botão do alto da tela e cole em qualquer conversa com IA (Muse, ChatGPT, Claude ou Gemini). Antes de enviar, troque os três `ESCREVA AQUI` pelos seus dados, em português mesmo. A IA devolve os 11 pedidos e as 5 falas prontos, mantendo as cinco falas em português e traduzindo o resto para o inglês.

| Etiqueta | O que escrever | Nosso exemplo |
|---|---|---|
| `<<PESSOA-A>>` | quem acusa: idade, pele, cabelo, barba e uma marca | `a grown man of 27, very dark skin, short black twists falling on the forehead, thin moustache, tiny beard on the chin, small mole on the left temple` |
| `<<PESSOA-B>>` | quem é acusado: idade, pele, cabelo e uma marca | `a grown woman of 24, deep brown skin, tiny nose stud, full lips, long thin black box braids with small gold cuffs` |
| `<<VOZ-A>>` | homem ou mulher, idade e jeito da voz | `a young Brazilian man, 27, deep, warm, clear` |

> [!WARNING]
> Antes de gerar os clipes, olhe duas palavras que quase todo mundo esquece de trocar na ficha: o nome `"Beatriz"` em `<<FALA-NOVELA>>` (troque pelo nome da sua pessoa B) e `"perdoada"` em `<<FALA-ROMANCE>>` (se a pessoa B for homem, mude para `"perdoado"`). Se a pessoa B for homem e você não quiser vestido de festa nem camisola, troque também `<<GALA-B>>` e `<<PIJAMA-B>>`.

<details>
<summary><b>Truque 1.</b> Por que chamar de "person A" e "person B" em vez de escrever "ele" e "ela"?</summary>

Quando ligamos `person A` à `Image 1` e `person B` à `Image 2`, ninguém precisa sair caçando `he`, `she`, `his` e `her` pelos onze pedidos. Funciona para qualquer dupla (dois homens, duas mulheres, mulher acusando homem), e a IA sabe exatamente quem faz cada gesto.

</details>

<details>
<summary><b>Truque 2.</b> Posso usar a foto da novela como base para gerar a cena do terror?</summary>

Nunca. As fotos originais dos rostos entram de novo em cada uma das cinco cenas (as duas juntas na novela, no terror e no romance; só o rosto da pessoa A no faroeste e na ficção científica). Se você gerar uma cena a partir da anterior, o rosto muda junto com a roupa.

</details>

### Passo 2. As cinco fotos: uma história que anda e cinco gêneros em um segundo

![As cinco fotos lado a lado mostrando a história andando: acusa na novela, ameaça no terror, desafia no faroeste, perdoa no romance e confessa na ficção científica](img/a-historia-anda.jpg)

Aqui mora o coração desta receita. O vídeo funciona por dois motivos ao mesmo tempo: a história anda de verdade de uma cena para a outra, e cada gênero precisa ser reconhecido em menos de um segundo.

Repare que não é a mesma piada repetida cinco vezes. A frase começa sempre igual (`"Quem comeu meu iogurte..."`), mas cada gênero empurra a história um passo adiante até a virada final:

| Gênero | O que a história faz | Fala da versão fácil | Quem entra nas fotos |
|---|---|---|---|
| Novela | Acusa | `Quem comeu meu iogurte? Foi você, Beatriz!` | Pessoa A (`Image 1`) e Pessoa B (`Image 2`) |
| Terror | Ameaça | `Quem comeu meu iogurte? Eu contei as colheres.` | Pessoa A (`Image 1`) e Pessoa B (`Image 2`) |
| Faroeste | Desafia | `Quem comeu meu iogurte?` | Só Pessoa A (`Image 1`) |
| Romance | Perdoa | `Quem comeu meu iogurte já tá perdoada.` | Pessoa A (`Image 1`) e Pessoa B (`Image 2`) |
| Ficção científica | Confessa | `Quem comeu meu iogurte fui eu. E o seu também.` | Só Pessoa A (`Image 1`) |

![As mesmas duas pessoas transformadas nos cinco gêneros, destacando luz, lugar e roupa em cada cena](img/luz-lugar-roupa.jpg)

**Palpite:** o que faz o seu olho reconhecer um gênero de cinema em um segundo: a roupa, o lugar ou a luz?

<details>
<summary><b>Truque 3.</b> Por que os pedidos descrevem primeiro a luz, depois o lugar e só então a roupa?</summary>

O que entrega um gênero no primeiro quadro é a luz: lustres dourados na novela, uma única vela no escuro azul-esverdeado do terror, sol branco duro de meio-dia no faroeste, rua molhada com luz quente à noite no romance e painéis brancos com brilho ciano na ficção científica. Depois entra o lugar, e só por último a roupa. O pedido respeita exatamente essa ordem.

</details>

| Gênero | Luz | Lugar | Roupa |
|---|---|---|---|
| Novela | Lustres dourados fortes, cores quentes | Hall de mansão com escada de mármore, cortinas douradas e flores | Paletó vinho de veludo na pessoa A e roupa de festa (`<<GALA-B>>`) na pessoa B |
| Terror | Quase preto, noite azul-esverdeada, só uma vela acesa | Corredor estreito de madeira velha com papel de parede descascando | Terno preto antigo na pessoa A e roupa de dormir (`<<PIJAMA-B>>`) na pessoa B |
| Faroeste | Sol branco duro de meio-dia, poeira ocre e calor no ar | Rua de terra vazia entre casas de madeira sem placas | Chapéu de couro gasto, poncho ferrugem e coldre no quadril |
| Romance | Chuva noturna com luz quente de poste e pisca-pisca dourado | Rua estreita de paralelepípedo molhado sob guarda-chuva transparente | Casaco camelo na pessoa A e casaco vermelho macio na pessoa B |
| Ficção científica | Painéis limpos brancos e ciano sem símbolos | Ponte de nave espacial com janelão redondo mostrando um planeta com anéis | Uniforme espacial branco e grafite sem brasão |

> [!WARNING]
> Não mexa na primeira frase das fotos (`Vertical 9:16 frame from a real motion picture... No text, no letters, no logos, no labels, no watermark, no border.`). Ela segura a cara de filme real, o fundo nítido e a ausência de texto.

#### Foto da novela (as outras quatro já estão prontas no arquivo)

Anexe a foto do rosto da pessoa A como `Image 1` e a foto do rosto da pessoa B como `Image 2`, e cole o pedido abaixo:

```text
Vertical 9:16 frame from a real motion picture shot on location, natural skin with pores, deep focus, the set stays readable, no background blur. No text, no letters, no logos, no labels, no watermark, no border. Image 1 is person A: keep exactly the face: <<PESSOA-A>>. Image 2 is person B: keep exactly the face: <<PESSOA-B>>. Brazilian prime-time soap opera look, bright golden light from chandeliers, rich warm colour. Grand hall of a mansion with a curved marble staircase, gold curtains and flowers. In front, seen from the chest up and large, person A in a burgundy velvet dinner jacket with black satin lapels and an open white shirt holds up <<OBJETO>> at cheek height in one hand, tilted so that we see it is empty, and glares at person B, furious, wounded, nostrils wide, mouth open to accuse. On the right and just as close, person B in <<GALA-B>> leans away, one hand flat on the chest, chin up, eyes wide, scandalised. Hands with five separate fingers, every arm joined naturally to its own shoulder. Exactly two people.
```

Os outros quatro pedidos de foto (`FOTO TERROR`, `FOTO FAROESTE`, `FOTO ROMANCE` e `FOTO FICÇÃO CIENTÍFICA`) já estão todos escritos e prontos em [prompts/para-preencher.txt](prompts/para-preencher.txt), seguindo exatamente a mesma estrutura. Lembre apenas da ordem dos anexos: na novela, no terror e no romance vão as duas fotos de rosto (pessoa A primeiro, pessoa B depois); no faroeste e na ficção científica entra só a foto da pessoa A.

![O potinho branco de iogurte aparecendo em todas as cenas e virando uma colher de sopa dentro do coldre no faroeste](img/o-objeto.jpg)

<details>
<summary><b>Truque 4.</b> Por que o mesmo potinho branco volta cena depois de cena, sempre sem rótulo?</summary>

O objeto repetido é o fio que amarra cinco mundos completamente diferentes: o olho bate no potinho vazio e já sabe que ainda é a mesma briga. Onde o potinho não aparece, entra um parente dele: a colher no coldre do faroeste e o bigode de iogurte na nave. E pedimos `plain white, without any label or print` porque, sem esse aviso, a IA inventa uma marca cheia de letras tortas na embalagem.

</details>

<details>
<summary><b>Truque 5.</b> Por que escrever "no gun anywhere" no faroeste se o pedido já manda pôr uma colher no coldre?</summary>

No faroeste, o objeto da briga vira arma: uma colher de sopa brilhando no coldre. Só que a palavra faroeste puxa revólver automaticamente na cabeça da IA. Sem `no gun anywhere`, ela pode enfiar uma arma de fogo junto da colher ou na mão livre.

</details>

![Teste feito com outras duas pessoas trocadas e outra briga, a última coxinha que sumiu](img/outra-briga.jpg)

Testamos a receita com outras duas pessoas em papéis trocados (ela acusando ele pelo sumiço da última coxinha), e o teste rendeu uma risada boa e duas etiquetas novas na ficha.

<details>
<summary><b>Truque 6.</b> Palpite: por que o homem acusado aparece de vestido verde de festa na foto acima?</summary>

Porque no teste da coxinha a pessoa B era um homem e as etiquetas `<<GALA-B>>` e `<<PIJAMA-B>>` ainda não existiam no arquivo, então ele herdou o vestido verde esmeralda de festa. Ficou tão engraçado que deixamos na foto. Agora essas duas etiquetas estão na ficha: se preferir outra roupa para a pessoa B, troque por algo como `an emerald velvet suit` na novela e `white cotton pyjamas` no terror.

</details>

Antes de ir para o vídeo, confira as 5 fotos lado a lado: os dois rostos batem com as fotos de referência, o objeto é o mesmo nas cenas em que aparece, não há arma de fogo no faroeste, não apareceu nenhuma letra inventada e cada mão tem cinco dedos.

### Passo 3. Os cinco clipes

Neste passo cada foto vira um clipe curto em que a pessoa A fala a frase daquela cena, em português. Talvez o seu gerador entregue o som da fala, talvez só a boca mexendo, como aconteceu com a gente. As duas coisas servem. As durações: novela (4 s), terror (5 s), faroeste (3 s), romance (4 s) e ficção científica (5 s).

Anexe a foto aprovada da cena, ajuste a duração indicada no título e cole o pedido do gênero.

> [!TIP]
> Se for gerar no Muse Video 2, faça **um clipe de cada vez**, com duração mínima de **4 segundos** (mesmo no faroeste, que você pode encurtar depois no corte). Comece o pedido com `One continuous shot, no cuts. The clip opens directly on @Image1.` e troque a última frase (`No music, no text on the picture.`) para `No music.`. Aqui existe fala, então nunca coloque `No speech`.

#### Clipe da novela (4 segundos; os outros quatro já estão prontos no arquivo)

```text
Brazilian soap opera shot at real speed, slow push in. Person A is already glaring at person B and shakes the object in the hand once in the air; person A says in Brazilian Portuguese, furious and wounded, at once: "<<FALA-NOVELA>>" Only person A speaks. Person B keeps the lips still, blinks, leans back a little, one hand stays on the chest. Voice of person A: <<VOZ-A>>. Sound: a large marble hall. Faces, hair, clothes, hands and the set do not change. No music, no text on the picture.
```

Os outros quatro pedidos de clipe (`CLIPE TERROR`, `CLIPE FAROESTE`, `CLIPE ROMANCE` e `CLIPE FICÇÃO CIENTÍFICA`) já estão todos prontos em [prompts/para-preencher.txt](prompts/para-preencher.txt).

> [!WARNING]
> Não mexa em `Only person A speaks` nem na última frase dos clipes. Eles seguram a boca da pessoa B fechada e evitam que o gerador coloque música ou texto por conta própria.

<details>
<summary><b>Truque 7.</b> Por que avisar que só a pessoa A fala e a pessoa B mantém os lábios fechados?</summary>

Quando há duas pessoas no quadro e uma fala no pedido, o gerador de vídeo costuma mexer as duas bocas ao mesmo tempo. Com `Only person A speaks. Person B keeps the lips closed`, só quem acusa abre a boca e a pessoa B reage apenas com olhos e expressão.

</details>

<details>
<summary><b>Truque 8.</b> Como a mesma frase soa como cinco filmes diferentes?</summary>

Porque cada pedido diz exatamente como a fala é dita: `furious and wounded` na novela, `whispering, menacing` no terror, `low, gravelly, slow` no faroeste, `tender, almost whispering` no romance e `solemn, ashamed` na ficção científica. Mesma frase, cinco atores dentro de uma pessoa só.

</details>

<details>
<summary><b>Truque 9.</b> Por que colocar "at once" logo antes da fala?</summary>

Sem `at once`, o clipe pode segurar um ou dois segundos de silêncio antes de a pessoa abrir a boca. Em um clipe de 3 ou 4 segundos, esse começo morto corta a fala pela metade. Com `at once`, a fala entra na hora.

</details>

### Passo 4. O som: a mesma voz e a música em cinco partes

Depois de garantir que cada gênero aparece em um segundo na imagem, o som fecha a outra metade da mágica. São duas peças: a voz da pessoa A e uma trilha que vira de gênero junto com a imagem.

#### A mesma voz nas cinco cenas

**Palpite:** no nosso vídeo, quantas das falas saíram da IA de vídeo?

<details>
<summary><b>Truque 10.</b> Como a voz fica igualzinha nos cinco gêneros?</summary>

Nenhuma fala saiu de lá. Os clipes vieram mudos, com a boca mexendo no ritmo da frase, e nós gravamos as vozes à parte no ElevenLabs, com uma voz fixa para cada pessoa. Por isso ele soa como o mesmo homem da novela até a nave. Mesmo que o seu gerador entregue a fala pronta, compare os cinco clipes: se a voz mudar de um para o outro, grave à parte também.

</details>

As cinco falas já estão no fim de [prompts/para-preencher.txt](prompts/para-preencher.txt), cada uma com o jeito de falar entre colchetes. É assim:

```text
[furious, wounded, theatrical] <<FALA-NOVELA>>
[whispering, menacing, slow] <<FALA-TERROR>>
[low, gravelly, slow, threatening] <<FALA-FAROESTE>>
[tender, in love, almost whispering] <<FALA-ROMANCE>>
[solemn, guilty, confessing] <<FALA-FICCAO>>
```

No ElevenLabs, escolha uma voz, use a mesma nas cinco falas e cole uma linha de cada vez. O que está entre colchetes é a direção do ator, a voz não lê isso em voz alta. Se preferir a sua voz, grave no celular num quarto silencioso, exagerando o jeito de cada gênero: sem exagero, a novela não parece novela.

Depois coloque cada fala por cima do clipe dela e encoste o começo da voz no instante em que a boca abre. As nossas precisaram de um empurrãozinho: aceleramos cada uma entre 4% e 10% para acabar junto com a boca. No editor, é o controle de velocidade do áudio.

#### A música em cinco partes

Abra o site da Mureka e cole o pedido abaixo para gerar uma faixa de 50 segundos com os cinco climas (10 segundos cada, sem transição suave entre eles):

```text
Instrumental only, no vocals. 50 seconds. A comedy film score that changes genre with a hard cut every 10 seconds, five completely different sections, each at full mood from its first beat, no transitions, no fade between them. 0:00-0:10 Latin soap opera melodrama: sweeping tragic strings, dramatic piano chords, tremolo. 0:10-0:20 horror: very low cello drone, a detuned music box, scraping high violins, near silence. 0:20-0:30 spaghetti western duel: lonely human-like whistle melody on an ocarina, twangy baritone electric guitar with tremolo, one tolling bell, slow snare. 0:30-0:40 romance: soft warm piano waltz with a solo violin and a small accordion. 0:40-0:50 science fiction: wide analog synthesizer pads, a slow pulsing deep bass, glassy arpeggio, suspense, ends on one held unresolved note. Clean, film quality, room for dialogue.
```

**Palpite:** o pedido marcou 0:00, 0:10, 0:20, 0:30 e 0:40. Posso ir direto nesses segundos e cortar a música?

<details>
<summary><b>Truque 11.</b> Por que você precisa ouvir a música inteira antes de cortar?</summary>

Porque a IA de música raramente obedece aos segundos pedidos. Na nossa faixa, o romance só começou de verdade no segundo 42, e a parte de ficção científica não serviu, então geramos esse clima separado. Ouça a faixa do começo ao fim, anote o segundo exato em que cada gênero entra de verdade e corte lá.

</details>

### Passo 5. A montagem

![Linha do tempo com as quatro camadas sincronizadas: os cinco clipes de imagem, a voz, os cinco trechos de música trocando no mesmo quadro e o nome do gênero no topo](img/linha-do-tempo.jpg)

Aqui os cinco clipes, a voz, os cinco trechos de música e os títulos viram o filme pronto. No nosso vídeo grande (28,8 s a 24 fps), a divisão ficou em 5 s de novela, 4,5 s de terror, 4,4 s de faroeste, 3,9 s de romance e cerca de 10 s de ficção científica. Na versão fácil de 5 clipes, você usa o tempo de cada clipe já limpo (tirando qualquer silêncio morto nas pontas), fechando por volta de 21 segundos.

Coloque os cinco clipes em sequência no editor, encaixe o trecho de música de cada gênero logo embaixo de cada cena (com volume mais baixo que a voz, para a fala sair limpa) e escreva o nome do gênero fixo no alto da tela: `NOVELA`, `TERROR`, `FAROESTE`, `ROMANCE` e `FICÇÃO CIENTÍFICA`. Legendas das falas ficam a seu critério; se colocar, mantenha tudo fora das bordas onde o Instagram coloca legenda e botões.

> [!IMPORTANT]
> Imagem e música precisam mudar **exatamente no mesmo quadro**, sem fade suave entre um gênero e outro. É esse corte seco duplo que faz a graça bater.

<details>
<summary><b>Truque 12.</b> Por que deixar o nome do gênero parado no topo durante toda a cena?</summary>

Porque quem chega no meio do vídeo no feed entende a piada no primeiro segundo, sem precisar esperar o vídeo recomeçar. E trocar imagem e música exatamente no mesmo quadro avisa o cérebro na hora que começou outro filme.

</details>

**Nível 1 fechado?**

- [ ] Os dois rostos batem com as fotos originais em todas as cenas
- [ ] Mesmo objeto, sem rótulo, nas cenas em que aparece, e nenhuma arma de fogo no faroeste
- [ ] Só a boca da pessoa A mexe; nome da pessoa B e `"perdoada"`/`"perdoado"` conferidos
- [ ] Música medida de ouvido onde cada gênero começa de verdade, cortando no mesmo quadro que a imagem
- [ ] Nome do gênero visível no topo de cada cena fora das bordas do Instagram

## Nível 2: a sua própria briga

Agora você mantém os cinco gêneros e a virada do final, mas troca o iogurte por uma briga que tem a sua cara.

Abra de novo [prompts/para-preencher.txt](prompts/para-preencher.txt) e troque as etiquetas opcionais: `<<OBJETO>>`, `<<ARMA>>`, `<<PROVA>>`, as roupas da pessoa B se quiser (`<<GALA-B>>` e `<<PIJAMA-B>>`) e as cinco falas em português (`<<FALA-NOVELA>>` até `<<FALA-FICCAO>>`).

Não precisa inventar tudo do zero. Aqui vão quatro ideias prontas para adaptar:

| Briga | `<<OBJETO>>` (vazio ou sumido) | `<<ARMA>>` (no coldre do faroeste) | `<<PROVA>>` (na ficção científica) |
|---|---|---|---|
| Última coxinha | Pratinho branco liso com farelos de coxinha | Um pegador de salgado grande e brilhante (é o da foto do nosso teste) | Farelo dourado no canto da boca e meia coxinha na mão |
| Carregador de celular | Celular com tela apagada sem bateria | Um cabo branco enrolado com a ponta saindo | Cabo saindo do bolso e o celular aceso na mão |
| Controle da TV | Duas pilhas soltas na mão | O controle remoto comprido com a ponta saindo | O controle remoto escondido no colo debaixo da mão |
| Última cerveja | Lata lisa sem rótulo nem letras, vazia | Um abridor de garrafa de metal brilhante | Espuma branca no lábio superior e a lata gelada na mão |

Na hora de escrever as suas cinco falas, preserve o papel de cada uma para a história continuar andando:

1. **Novela (acusa):** joga a culpa na cara da pessoa B, chamando pelo nome.
2. **Terror (ameaça):** mostra que você estava vigiando ou contando.
3. **Faroeste (desafia):** bem curtinha, seca, só a pergunta seca no meio do silêncio.
4. **Romance (perdoa):** perdoa com doçura quem fez aquilo.
5. **Ficção científica (confessa):** vira a história inteira do avesso, revelando que quem acusava desde o começo foi quem fez.

**Nível 2 fechado?**

- [ ] Objeto, arma no coldre e prova final trocados e sem marcas nem letras
- [ ] As cinco falas em português cumprem os cinco papéis (acusa, ameaça, desafia, perdoa, confessa)
- [ ] A última fala vira a história mostrando que a pessoa A era a culpada

## Nível 3: a versão grande ou outros gêneros

Depois que você pegou o jeito na versão fácil, existem dois jeitos de crescer a receita.

### Caminho 1: a versão grande (9 fotos e 8 clipes, 28,8 segundos)

![Uma única foto de rosto assustado usada três vezes seguidas, cada vez com um zoom mais fechado](img/zoom-do-susto.jpg)

O nosso vídeo completo acrescenta quatro batidas extras em cima da mesma história:

1. **Rosto assustado três vezes na novela:** uma foto da pessoa B em choque, cortada três vezes seguidas, cada vez mais próxima do rosto.
2. **Resposta no duelo do faroeste:** um clipe da pessoa B encarando de volta e dizendo `"Saca a colher."`
3. **A revelação na nave com cadeira girando:** a pessoa B avisando `"Comandante, o DNA na colher é seu."`, e a cadeira da pessoa A virando devagar para a câmera até mostrar o bigode de iogurte.
4. **O olhar final:** um último corte curto na pessoa B de colher em punho, pronta para o duelo.

<details>
<summary><b>Truque 13.</b> Preciso gerar um clipe de vídeo para fazer os três zooms do susto na novela?</summary>

Não precisa. É uma foto só da pessoa B assustada, colocada três vezes seguidas na linha do tempo, fechando o zoom em cada corte e colocando uma pancada sonora em cada um. Zero cota de vídeo gasta e cara pura de novela.

</details>

### Caminho 2: outros gêneros no mesmo esqueleto

Você também pode trocar qualquer um dos cinco gêneros por outro universo que todo mundo reconheça na hora, como reality show, desenho de super-herói antigo, documentário de natureza ou telejornal. A regra de ouro nunca muda: **primeiro a luz, depois o lugar, depois a roupa**, sempre mantendo intactas a primeira frase das fotos, `Only person A speaks` e a última frase dos clipes.

| Gênero novo | Luz primeiro | Depois o lugar | Por último a roupa |
|---|---|---|---|
| Reality show | Luz dura e plana de câmera de confinamento | Confessionário colorido com sofá pequeno atrás | Roupa casual do dia a dia e microfone de lapela sem logo |
| Desenho de super-herói antigo | Cores chapadas fortes, sombras nítidas de quadrinho retrô | Topo de prédio sob céu dramático sem textos | Capa colorida e traje clássico sem símbolo no peito |
| Documentário de natureza | Luz suave de fim de tarde filtrada por folhas | Meio de mato alto com binóculo na mão | Colete cáqui de expedição e chapéu de lona |
| Telejornal | Luz branca brilhante e uniforme de estúdio de TV | Bancada lisa de estúdio com tela azul neutra sem letras atrás | Blazer estruturado e camisa social |

**Nível 3 fechado?**

- [ ] Se fez a versão grande: três zooms de uma foto só na novela, resposta no faroeste, cadeira virando e olhar final
- [ ] Se trocou gêneros: cada pedido descreve primeiro a luz, depois o lugar e por último a roupa
- [ ] Primeira frase das fotos, `Only person A speaks` e última frase dos clipes intactas

---

O original foi feito com IA pelo time do Gabs, usando dois adultos inventados. Fez o seu? Marque [@meet.gabs](https://www.instagram.com/meet.gabs/).
