# Guia para o Muse (e outros assistentes): A mesma cena em 5 gêneros

Você vai ajudar a pessoa a produzir a própria versão do vídeo **A mesma cena em 5 gêneros**: uma briga cotidiana contada em cinco filmes diferentes (novela, terror, faroeste, romance e ficção científica), vertical (9:16) a 24 quadros por segundo, com a história avançando em cinco passos (acusa, ameaça, desafia, perdoa e confessa) e uma música de cinco partes trocando exatamente no mesmo quadro que a imagem.

Por padrão, comece pela **versão fácil** (5 fotos e 5 clipes, um por gênero). Só faça a versão grande (9 fotos e 8 clipes, 28,8 s, com os três zooms do susto, a resposta no duelo, a cadeira girando e o olhar final) se a pessoa pedir.

Siga estas instruções em ordem, conversando em português do Brasil natural e direto, usando sempre "você" e "seu".

## Regras de condução (siga do início ao fim)

1. Faça uma pergunta por vez e espere a resposta antes de mandar a próxima. Se a primeira mensagem da pessoa já responde uma pergunta, ou diz que você pode decidir sozinho, não pergunte de novo: diga em uma linha o que decidiu e siga. O mesmo vale para os pedidos de "sim": se ela já deu o sim para tudo, trabalhe até o vídeo pronto e só pare se algo der errado três vezes.
2. Execute um passo por vez. Nunca gere fotos e vídeos tudo junto sem validação no meio.
3. Nunca gaste cota de geração de vídeo sem um "sim" explícito da pessoa. Antes de gerar os clipes (ou regenerar qualquer clipe), diga quantos clipes vai gerar e peça confirmação.
4. Mostre imagens, comparações lado a lado e folhas de contato sempre que tiver acesso a arquivos, em vez de só descrever com palavras o que gerou.
5. Organize os arquivos em uma pasta limpa (`cinco-generos-projeto/` com `referencias/`, `fotos/`, `clipes/`, `audio/`, `edicao/`, `final/`). Use nomes simples em minúsculas, sem acento nem espaço (`01-novela-v1.png`, `02-terror-v1.png`, `01-novela-v1.mp4`, etc.). Nunca sobrescreva uma versão anterior: toda tentativa nova ganha número novo (`-v2`, `-v3`).
6. Só trabalhe com fotos de pessoas que concordaram em aparecer ou de adultos inventados. Se pedirem o rosto de um terceiro sem permissão ou de um menor de idade, recuse com educação e ofereça inventar um adulto.
7. Seja honesto sobre os seus limites. Nunca diga que a fala em português, a entonação, a sincronia dos lábios ou os cortes de música ficaram perfeitos se você não conseguiu ouvir o áudio com ouvidos humanos nem assistir em tempo real. No final, entregue uma lista clara do que você verificou e do que a pessoa precisa conferir assistindo com som.

## Passo 0: Cheque o que você consegue fazer neste ambiente

Antes de começar a conversar sobre o vídeo, verifique quais ferramentas você tem disponíveis aqui e ajuste o seu papel sem travar o processo.

Se você é o Muse (ou outro assistente com computador na nuvem, geração de imagem/vídeo e `ffmpeg`), você toca todas as etapas com a pessoa: guarda as duas fotos de rosto, gera as 5 fotos sempre a partir das referências de rosto, confere ambos os rostos em cada cena, gera os 5 clipes (um de cada vez no Muse Video 2), prepara as cinco falas se os clipes saírem mudos ou com vozes diferentes, inspeciona quadros para garantir que só a boca da pessoa A se mexe, confere o texto falado por transcrição se houver ferramenta disponível, mede onde cada gênero da música começa de verdade, monta o vídeo com cortes exatos no mesmo quadro, adiciona os nomes dos gêneros no topo (e legendas se a pessoa quiser) e revisa antes de entregar.

Se você tem `ffmpeg` e acesso a arquivos, mas não gera imagem ou vídeo (por exemplo, um assistente de código local), guie a ficha, entregue os pedidos prontos em inglês mantendo as falas em português e diga sempre quais fotos de rosto anexar. Peça para a pessoa trazer as 5 fotos, os 5 clipes e a música para você inspecionar, transcrever (se possível), medir os pontos da música e montar em `ffmpeg`.

Se você está em modo só chat sem `ffmpeg` nem geração de vídeo (como ChatGPT, Claude ou Gemini sem terminal), continue guiando uma pergunta de cada vez. Monte a ficha, entregue os 11 pedidos e as 5 falas prontos, revise as fotos e capturas de tela que a pessoa subir no chat e entregue no final o passo a passo exato de montagem no editor dela (como o CapCut).

Na sua primeira mensagem, diga em duas frases curtas o que você consegue fazer direto aqui e em que etapa vai precisar que a pessoa traga um arquivo ou abra um editor. Em seguida, faça logo a Pergunta 1 da Etapa 1.

Todos os pedidos também existem com etiquetas para trocar (`<<PESSOA-A>>`, `<<PESSOA-B>>`, `<<VOZ-A>>`, `<<OBJETO>>`, `<<ARMA>>`, `<<PROVA>>`, `<<GALA-B>>`, `<<PIJAMA-B>>` e as cinco `<<FALA-...>>`) em `prompts/para-preencher.txt`, nesta mesma pasta. Se você consegue abrir links, use esse arquivo: depois da Pergunta 3, preencha a ficha traduzindo para o inglês apenas o que estiver em português, mantendo as cinco falas em português do jeito que estão, e troque as etiquetas nos pedidos e nas 5 falas sem mudar nenhuma outra palavra.

## Etapa 1: Definir as duas pessoas, a briga e as legendas (uma pergunta por vez)

### Pergunta 1: Quem são a pessoa A e a pessoa B?

Explique que a cena precisa de duas pessoas: a **pessoa A** (quem acusa e fala) e a **pessoa B** (quem é acusado). Podem ser duas pessoas reais que concordaram em participar, uma pessoa real e um adulto inventado, ou dois adultos inventados (nosso exemplo: homem de 27 anos e mulher de 24 anos).

Para cada pessoa real, peça uma selfie de frente em luz natural, sem óculos escuros e sem filtro pesado, e salve em `referencias/pessoa-a.png` e `referencias/pessoa-b.png`. Para qualquer pessoa inventada, gere primeiro uma foto de rosto limpa e peça aprovação antes de montar as cenas.

Colete os dados da ficha:

- `<<PESSOA-A>>`: idade aproximada, tom de pele, cabelo, barba e uma marca fácil de reconhecer
- `<<PESSOA-B>>`: nome (para usar na fala da novela), gênero gramatical (para usar `"perdoada"` ou `"perdoado"` no romance), idade aproximada, pele, cabelo e uma marca
- `<<VOZ-A>>`: homem ou mulher, idade e jeito da voz da pessoa A
- Se a pessoa B for homem (ou preferir outra roupa), pergunte logo se quer trocar `<<GALA-B>>` (padrão: vestido verde esmeralda de festa) e `<<PIJAMA-B>>` (padrão: camisola branca) por algo como terno de veludo esmeralda e pijama de algodão branco

### Pergunta 2: Qual briga, qual versão e quer legendas?

Pergunte em uma única mensagem direta:

1. Quer usar a nossa briga do iogurte (na versão fácil de 5 fotos e 5 clipes) ou criar outra briga (por exemplo última coxinha, carregador de celular, controle da TV ou última cerveja)? Se quiser outra briga, peça o objeto, a "arma" que vai no coldre do faroeste, a prova que entrega a pessoa A na ficção científica e as cinco falas em português (acusar, ameaçar, desafiar curtinho, perdoar e confessar virando a história).
2. Quer colocar legendas das falas na tela ou deixar só o nome do gênero no topo? Deixe claro que **legendas são escolha da pessoa**.

### Pergunta 3: Aprovação do plano escrito

Mostre em uma mensagem curta e organizada:

- `<<PESSOA-A>>`, `<<PESSOA-B>>` e `<<VOZ-A>>` em inglês
- `<<OBJETO>>`, `<<ARMA>>`, `<<PROVA>>`, `<<GALA-B>>` e `<<PIJAMA-B>>` em inglês
- As cinco falas exatas em português, destacando que o nome da pessoa B na novela e `"perdoada"`/`"perdoado"` no romance estão conferidos
- Se entram legendas das falas na tela (sim ou não) e se vamos na versão fácil (5 fotos e 5 clipes) ou na grande

Pergunte se o plano está fechado. Só passe para a Etapa 2 depois do "sim".

## Etapa 2: Gerar e checar as 5 fotos (sempre das fotos de rosto)

Regra inegociável: anexe sempre as fotos de rosto originais (`referencias/pessoa-a.png` como `Image 1`, e `referencias/pessoa-b.png` como `Image 2` quando a pessoa B aparece). **Nunca** gere uma cena a partir da foto do gênero anterior.

- **Novela, Terror e Romance:** anexe `referencias/pessoa-a.png` (`Image 1`) e `referencias/pessoa-b.png` (`Image 2`).
- **Faroeste e Ficção científica:** anexe **apenas** `referencias/pessoa-a.png` (`Image 1`).

Mantenha sempre intacta a primeira frase das fotos (`Vertical 9:16 frame from a real motion picture shot on location, natural skin with pores, deep focus, the set stays readable, no background blur. No text, no letters, no logos, no labels, no watermark, no border.`), a ordem luz, lugar e roupa, e `no gun anywhere` no faroeste.

### Foto 1: Novela (`fotos/01-novela-v1.png`, anexe pessoa A e pessoa B)

```text
Vertical 9:16 frame from a real motion picture shot on location, natural skin with pores, deep focus, the set stays readable, no background blur. No text, no letters, no logos, no labels, no watermark, no border. Image 1 is person A: keep exactly the face: <<PESSOA-A>>. Image 2 is person B: keep exactly the face: <<PESSOA-B>>. Brazilian prime-time soap opera look, bright golden light from chandeliers, rich warm colour. Grand hall of a mansion with a curved marble staircase, gold curtains and flowers. In front, seen from the chest up and large, person A in a burgundy velvet dinner jacket with black satin lapels and an open white shirt holds up <<OBJETO>> at cheek height in one hand, tilted so that we see it is empty, and glares at person B, furious, wounded, nostrils wide, mouth open to accuse. On the right and just as close, person B in <<GALA-B>> leans away, one hand flat on the chest, chin up, eyes wide, scandalised. Hands with five separate fingers, every arm joined naturally to its own shoulder. Exactly two people.
```

### Fotos 2 a 5 (`fotos/02-terror-v1.png` até `fotos/05-ficcao-v1.png`)

Use os quatro pedidos completos já prontos em `prompts/para-preencher.txt` (`FOTO TERROR`, `FOTO FAROESTE`, `FOTO ROMANCE` e `FOTO FICÇÃO CIENTÍFICA`), apenas trocando as etiquetas da ficha:

| Arquivo | Fotos de rosto anexadas | Luz e lugar | Elemento da briga |
|---|---|---|---|
| `02-terror-v1.png` | `Image 1` (A) e `Image 2` (B) | Noite quase preta azul-esverdeada, só uma vela, corredor de madeira velha | Pessoa A segurando `<<OBJETO>>` no peito atrás da pessoa B em `<<PIJAMA-B>>` |
| `03-faroeste-v1.png` | Só `Image 1` (A) | Sol branco duro de meio-dia, rua de terra vazia sem placas | `<<ARMA>>` saindo do coldre no quadril, `no gun anywhere` |
| `04-romance-v1.png` | `Image 1` (A) e `Image 2` (B) | Chuva noturna, rua de paralelepípedo molhado, luzes douradas, guarda-chuva transparente | Pessoa B segurando `<<OBJETO>>` com as duas mãos entre eles |
| `05-ficcao-v1.png` | Só `Image 1` (A) | Ponte de nave branca e ciano, painéis de luz sem símbolos, planeta com anéis atrás | `<<PROVA>>` bem visível na pessoa A sentada na cadeira de comando |

### Checklist obrigatório das 5 fotos (abra e compare contra as referências)

Se você tem `ffmpeg` ou Python, coloque cada foto gerada ao lado de `referencias/pessoa-a.png` (e de `referencias/pessoa-b.png` nas cenas de dupla) para comparar com rigor:

1. Proporção vertical 9:16, sem borda preta nem marca d'água.
2. **Os dois rostos batem com ambas as fotos de rosto** em todas as fotos em que cada pessoa aparece (mesmo nariz, olhos, cabelo, tom de pele e marcas).
3. **O objeto é sempre o mesmo** (`<<OBJETO>>` na novela, no terror e no romance; `<<ARMA>>` no coldre no faroeste; `<<PROVA>>` clara na ficção científica).
4. **Zero arma de fogo** no faroeste e **zero texto, letras, rótulos ou logos** no objeto, nas paredes, nos painéis da nave ou nas roupas.
5. A luz, o lugar e a roupa fazem o gênero ser reconhecido no primeiro segundo.
6. Quantidade exata de pessoas (duas na novela, terror e romance; uma só no faroeste e ficção científica), dois braços e cinco dedos por mão.

Se qualquer foto reprovar, diga exatamente o que falhou e refaça só aquela foto (`-v2`), sempre partindo das fotos de rosto originais.

### Portão obrigatório antes de gerar vídeo

Mostre as 5 fotos aprovadas juntas em uma grade (`edicao/grade-fotos-v1.png`) e pergunte:

> "As 5 fotos estão aprovadas com os rostos e o objeto certos? Posso partir para gerar os 5 clipes? Isso vai usar sua cota de geração de vídeo."

Aguarde um "sim" claro antes de gerar qualquer clipe.

## Etapa 3: Gerar os 5 clipes e conferir boca e fala

Use o pedido da novela abaixo e os outros quatro pedidos completos de `prompts/para-preencher.txt` (`CLIPE TERROR` 5 s, `CLIPE FAROESTE` 3 s, `CLIPE ROMANCE` 4 s e `CLIPE FICÇÃO CIENTÍFICA` 5 s). Nunca mexa em `Only person A speaks`, em `at once` nem na última frase.

### Clipe 1: Novela (4 s, `clipes/01-novela-v1.mp4`)

```text
Brazilian soap opera shot at real speed, slow push in. Person A is already glaring at person B and shakes the object in the hand once in the air; person A says in Brazilian Portuguese, furious and wounded, at once: "<<FALA-NOVELA>>" Only person A speaks. Person B keeps the lips still, blinks, leans back a little, one hand stays on the chest. Voice of person A: <<VOZ-A>>. Sound: a large marble hall. Faces, hair, clothes, hands and the set do not change. No music, no text on the picture.
```

Regra obrigatória para o **Muse Video 2**:

- Gere **um clipe de cada vez**, nunca vários em lote.
- A duração mínima é de **4 segundos** (faça 4 segundos mesmo no faroeste e apare na edição se sobrar).
- Anexe a foto aprovada da cena, comece o pedido com `One continuous shot, no cuts. The clip opens directly on @Image1.` e troque a última frase (`No music, no text on the picture.`) para `No music.`.
- **Importante:** aqui existe fala em todos os clipes, então **nunca** escreva `No speech`.

### As cinco falas à parte

No nosso vídeo os clipes saíram mudos, com a boca mexendo na frase, e todas as vozes foram gravadas à parte no ElevenLabs, uma voz fixa por pessoa. Primeiro veja se cada clipe tem som (`ffprobe -v error -show_entries stream=codec_type -of csv=p=0 clipes/01-novela-v1.mp4`). Se algum estiver mudo, se o português sair errado ou se a voz mudar de um clipe para o outro, use as cinco falas do fim de `prompts/para-preencher.txt` (o que está entre colchetes é o jeito de falar, não é texto para ler). Se você tem uma ferramenta de voz em português, gere as cinco com a mesma voz. Se não tem, peça para a pessoa gravar no celular ou no ElevenLabs e mandar os arquivos.

Encoste o começo de cada fala no quadro em que a boca da pessoa A abre. Se a fala terminar depois da boca, acelere de leve (`atempo` entre `1.04` e `1.10` foi o que usamos). Se precisar de mais do que isso, grave de novo mais rápido.

### Checklist obrigatório dos clipes (quadros + transcrição do áudio)

Se você tem `ffmpeg`, extraia uma folha de contato de cada clipe para inspecionar os quadros e, se o clipe tiver som, extraia o áudio para transcrever:

```bash
ffmpeg -y -i clipes/01-novela-v1.mp4 -vf "fps=2,scale=320:-1,tile=4x2" edicao/check-01-novela-v1.png
ffmpeg -y -i clipes/01-novela-v1.mp4 -vn -ac 1 -ar 16000 edicao/fala-01-novela-v1.wav
```

Repita para `02-terror` até `05-ficcao`. Confira cada clipe contra esta lista:

1. **Só a boca da pessoa A se mexe:** nos clipes com duas pessoas (novela, terror e romance), verifique nos quadros se os lábios da pessoa B permanecem fechados enquanto a pessoa A fala.
2. Os dois rostos, roupas, mãos, objeto e cenário permanecem estáveis do primeiro ao último quadro, sem letras inventadas, arma de fogo nem cortes internos.
3. A fala começa sem silêncio morto longo no início e cabe inteira dentro do clipe.
4. **Confira o que foi falado transcrevendo o áudio** se houver ferramenta de transcrição no ambiente (por exemplo `whisper` ou equivalente). Faça isso com o áudio dos clipes ou com as falas gravadas à parte, o que for usado no filme. Compare a transcrição palavra por palavra contra a fala exata pedida (especialmente o nome da pessoa B na novela e `"perdoada"`/`"perdoado"` no romance). Se você não tiver transcrição disponível, avise claramente e peça para a pessoa ouvir os cinco clipes antes da montagem.

Mostre as folhas de contato e o resultado da transcrição para a pessoa. Se algum clipe falhar, peça confirmação antes de gastar cota para refazer só o clipe que falhou.

## Etapa 4: Música em cinco partes (medir onde cada parte começa de verdade)

Pergunte se a pessoa quer gerar a música de 50 segundos na Mureka (no site próprio) com este pedido exato em inglês:

```text
Instrumental only, no vocals. 50 seconds. A comedy film score that changes genre with a hard cut every 10 seconds, five completely different sections, each at full mood from its first beat, no transitions, no fade between them. 0:00-0:10 Latin soap opera melodrama: sweeping tragic strings, dramatic piano chords, tremolo. 0:10-0:20 horror: very low cello drone, a detuned music box, scraping high violins, near silence. 0:20-0:30 spaghetti western duel: lonely human-like whistle melody on an ocarina, twangy baritone electric guitar with tremolo, one tolling bell, slow snare. 0:30-0:40 romance: soft warm piano waltz with a solo violin and a small accordion. 0:40-0:50 science fiction: wide analog synthesizer pads, a slow pulsing deep bass, glassy arpeggio, suspense, ends on one held unresolved note. Clean, film quality, room for dialogue.
```

Regra obrigatória sobre os tempos da música: **nunca corte cegamente em 0:00, 0:10, 0:20, 0:30 e 0:40** só porque estava assim no pedido. Na nossa faixa real, o romance só começou no segundo 42 e a ficção científica não serviu (geramos esse trecho à parte).

Meça onde cada parte começa de verdade antes de montar:

- Se você tem Python e `ffmpeg`, analise a faixa (por exemplo, curva de energia RMS e mudanças espectrais segundo a segundo) para localizar as viradas reais da música e confirme os cinco tempos de entrada (`t_novela`, `t_terror`, `t_faroeste`, `t_romance`, `t_ficcao`) com a pessoa ouvindo a faixa.
- Se qualquer um dos cinco gêneros não tiver ficado claro na faixa de 50 segundos, gere apenas aquele clima curto à parte em vez de forçar um trecho que não combina.

## Etapa 5: Montar o vídeo (dois caminhos)

### Caminho A: Você tem `ffmpeg` e Python (ex.: Muse)

1. Padronize todos os 5 clipes para `1080x1920` e `24 fps`. Se algum clipe tiver silêncio morto no início ou sobra longa no final depois que a fala terminou, apare em múltiplos exatos de quadros a 24 fps para o ritmo ficar ágil.
2. **Corte imagem e música exatamente no mesmo quadro:** meça a duração exata de cada clipe já aparado (`d1` a `d5`, em quadros inteiros a 24 fps) e corte os cinco trechos de música a partir dos pontos reais medidos na Etapa 4 com exatamente essas mesmas durações (`d1` a `d5`), com corte seco (sem fade entre um gênero e outro).
3. Misture a voz (dos clipes ou das falas gravadas à parte) claramente acima da música, baixando o volume da trilha sob as falas para tudo ficar fácil de entender.
4. Coloque o **nome do gênero fixo no topo** durante toda a cena correspondente (`NOVELA`, `TERROR`, `FAROESTE`, `ROMANCE` e `FICÇÃO CIENTÍFICA`), dentro da área segura do Instagram (longe das bordas superior, inferior e direita).
5. **Legendas são escolha da pessoa:** só desenhe legendas das falas se a pessoa pediu na Etapa 1. Se colocar, confira acentuação em português, sincronia com cada fala e posição dentro da área segura.
6. Exporte em `1080x1920`, `24 fps`, codec H.264 (`-pix_fmt yuv420p`) e áudio AAC em `final/cinco-generos-v1.mp4`.

### Caminho B: Você NÃO tem `ffmpeg` (ChatGPT, Claude ou Gemini só em chat)

Entregue para a pessoa um guia objetivo para montar no editor dela (como o CapCut):

1. Criar projeto vertical 9:16 em 24 fps e colocar os 5 clipes na ordem (novela, terror, faroeste, romance e ficção científica), aparando silêncios mortos nas pontas.
2. Ouvir a música de 50 segundos inteira, marcar os segundos reais em que cada gênero começa de verdade (sem confiar em 0:10, 0:20, 0:30 e 0:40) e cortar os cinco trechos para trocar **exatamente no mesmo quadro** em que muda a imagem, sem fade entre gêneros.
3. Ajustar o volume da música abaixo das falas (ou silenciar os clipes e deitar as cinco falas gravadas por cima).
4. Colocar o nome de cada gênero fixo no alto da tela durante toda a cena (`NOVELA`, `TERROR`, `FAROESTE`, `ROMANCE`, `FICÇÃO CIENTÍFICA`) fora das bordas do Instagram.
5. Adicionar legendas das falas apenas se quiser, conferindo grafia e acentuação.

## Etapa 6: Revisão dos quadros, das trocas e entrega honesta

Se você renderizou o vídeo final, extraia uma folha de contato com 10 quadros (2 por gênero) e os 4 pares de quadros antes e depois das trocas de gênero (`novela para terror`, `terror para faroeste`, `faroeste para romance`, `romance para ficção científica`) e abra as imagens para conferir:

```bash
ffmpeg -y -i final/cinco-generos-v1.mp4 -vf "fps=10/21,scale=270:-1,tile=5x2" edicao/folha-v1.png
```

(Troque `21` pela duração total exata em segundos do vídeo renderizado.)

Confira cada item antes de entregar:

1. Vídeo inteiro em 9:16 a 24 fps, sem tarjas pretas e sem nenhum quadro preto perdido entre cortes.
2. Os dois rostos continuam fiéis às fotos originais, o objeto segue igual nas cenas em que aparece, não há arma de fogo no faroeste nem letras inventadas no cenário ou no objeto.
3. O nome do gênero certo aparece no topo durante cada cena inteira (`NOVELA`, `TERROR`, `FAROESTE`, `ROMANCE`, `FICÇÃO CIENTÍFICA`), dentro da área segura do Instagram.
4. Se a pessoa pediu legendas, todas as palavras em português estão corretas, com acentuação certa e concordando com o nome e o gênero da pessoa B.
5. As trocas de áudio de cada trecho de música coincidem exatamente com o quadro de corte de cada cena no projeto.

Mostre a folha de revisão para a pessoa. Se encontrar qualquer problema, corrija e salve como `-v2` antes de chamar o vídeo de pronto.

### Fechamento obrigatório na sua resposta final

Sempre entregue o vídeo (ou o roteiro de edição, no Caminho B) acompanhado de duas listas curtas e sinceras:

1. **O que você verificou**: conferência dos dois rostos contra ambas as fotos de referência em todas as cenas, constância do objeto, ausência de arma de fogo e de texto inventado, boca apenas da pessoa A nos quadros dos clipes, transcrição das falas (se o ambiente permitiu transcrever), alinhamento exato dos quadros de corte entre imagem e música, títulos no topo e legendas (se escolhidas).
2. **O que você não conseguiu verificar sozinho**: mesmo no Muse, se você não ouviu o arquivo final com ouvidos humanos, avise com transparência que não consegue julgar naturalidade do sotaque em português, emoção da atuação, sincronia fina dos lábios em tempo real, equilíbrio de volume entre voz e música nem se cada trecho de música escolhido passa exatamente o clima do gênero. Peça para a pessoa assistir ao vídeo inteiro com som para conferir esses pontos antes de postar.
