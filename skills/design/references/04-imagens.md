# Fase 4. Imagens

Foto decide se um site de negócio local é acreditado. A tipografia e a cor podem estar perfeitas
e um aperto de mão de banco de imagem desfaz tudo.

A fase 3 já colocou todo slot na página, dimensionado e nomeado. Esta fase preenche. Dois
caminhos: fotos reais do cliente, ou imagens geradas seguindo a lei abaixo.

## A ordem

1. **Uma foto real deste negócio.** O trabalho dele, as pessoas dele, o carro dele, a sala dele.
2. **Uma imagem gerada, com prompt caprichado, do resultado e não do prestador.** O carro pronto,
   a sala vazia, o imóvel vendido, a superfície. Nunca um cliente falso, nunca uma equipe falsa.
3. **Nada.** Tipografia sobre um bloco de cor, um número grande, uma citação em corpo alto.
   Honesto e rápido.
4. **Banco de imagem.** Por último. Normalmente nunca.

A maioria dos sites feitos por IA roda essa ordem ao contrário. É por isso que parecem todos
iguais.

## Conseguindo fotos reais

O cliente já tem mais do que ele acha. Peça nesta ordem:

- A galeria do celular dele, dos últimos três serviços.
- As fotos do perfil no Google Meu Negócio.
- O Instagram ou o Facebook.
- As fotos do fabricante, se ele instala um produto de marca.

Depois entregue uma lista de fotos. Específica, de cinco a doze imagens, tiradas no celular. A
maioria dos clientes faz no mesmo dia se a lista for concreta.

Modelo de lista de fotos para um negócio de serviço local:

```
1. O carro ou a van com a logo, parado num serviço real. Deitado.
2. O dono, na rua, com a roupa de trabalho, olhando para a câmera. Da cintura para cima.
3. Três serviços prontos, aberto. Fique no mesmo lugar para o antes e o depois.
4. Um close do detalhe do qual você tem orgulho.
5. A equipe, se tiver. Na rua, não em fila.
6. A oficina, a loja ou a sala, com as luzes acesas.

Tirado no celular, de dia, sem filtro, deitado a não ser onde estiver escrito.
Mande os originais, não a versão comprimida que sai do WhatsApp.
```

Para clínica, salão ou restaurante, troque a van pela sala, e acrescente a fachada vista da
calçada, para o comprador reconhecer o lugar quando chegar.

**Aviso brasileiro sobre a compressão do WhatsApp.** Foto mandada como imagem no WhatsApp chega
comprimida e sem serventia para um hero. Peça para o cliente mandar como documento, ou por
Drive, ou por AirDrop. Se o único arquivo que existe é o comprimido, use ele numa galeria pequena
e nunca no hero, e diga isso na entrega.

## Antes e depois

A imagem mais persuasiva do serviço local, e a mais fácil de estragar.

- Mesmo assunto. O mesmo carro, o mesmo telhado, o mesmo jardim.
- Mesmo ângulo. Fique no mesmo lugar. Marque com fita se os serviços forem em dias diferentes.
- Mesma luz. As duas fotos no mesmo horário, ou as duas dentro sob a mesma luz.
- Sem filtro em nenhuma das duas. Um depois tratado ao lado de um antes cru se lê como mentira.
- Rotule. "Antes" e "Depois" em `--muted`, pequeno, sem virar selo.

Se o cliente só tem o depois, use só o depois. Um antes fabricado é fraude e o comprador desses
nichos percebe. Um antes ou depois gerado é a mesma fraude com passos a mais. Par de antes e
depois é sempre foto real. Nesta não existe exceção.

**No Brasil, tem uma trava a mais.** Odontologia, medicina e estética têm regra de conselho sobre
publicidade de antes e depois, e em vários casos ela simplesmente proíbe. Não é uma questão de
gosto e não é sua decisão nem a do cliente: antes de montar galeria de antes e depois nesses
nichos, leia a coluna `Cuidado` do nicho em `nichos.csv`, peça ao cliente a confirmação por
escrito da norma vigente do conselho dele, e registre em `cliente.md`. Havendo dúvida, a galeria
fica de fora e a prova vira depoimento em texto e foto da sala. Uma página que rende processo
para o cliente não é uma página boa.

A única exceção geral é a demonstração especulativa, com instrução explícita do operador,
conforme a lei do SKILL.md. Monte o par a partir de um quadro só: gere o depois, depois mande
pelo endpoint de edição com um prompt que acrescente o desgaste, "adicione marcas circulares
finas e um brilho opaco na pintura, mesmo carro, mesmo ângulo, mesma iluminação, todo o resto
inalterado". As duas metades passam a ser o mesmo carro, que é toda a credibilidade de um par.
Marque as duas linhas como trocar-antes-de-publicar. Elas nunca vão para um site no ar.

## O manifesto

O build escreve `imagens.md` na raiz do projeto. Uma linha por slot: o nome do arquivo, o tamanho
em pixels, a proporção, onde aparece, o texto alternativo e o prompt exato.

Formato e exemplo pronto em `templates/imagens.md`. O trabalho inteiro do operador é: abrir o
arquivo, copiar um prompt, gerar, salvar o arquivo com o nome indicado em `imagens/`, recarregar.

**fal.ai, Higgsfield e ChatGPT são intercambiáveis para isso.** Mesmo prompt, nos três, sem
reescrever. Escreva o prompt de um jeito que funcione em qualquer um deles, o que quer dizer
linguagem simples e nenhum parâmetro específico de ferramenta.

**Escreva os prompts em inglês.** Os modelos de imagem entendem português, mas rendem menos e
erram mais em cena e enquadramento. O texto do site é em português; o prompt de imagem é em
inglês. As linhas de descrição, o texto alternativo e as instruções ao cliente ficam em
português, porque quem lê aquilo é gente.

O motor padrão é o Nano Banana Pro pela API de fila do fal.ai, resolução 2K, com as palavras "4K
detail" dentro do fim do prompt em vez de aumentar a saída. O mesmo modelo é o Gemini 3 Pro Image,
então uma chave da API do Gemini roda o mesmo motor quando o saldo do fal travar.

Os masters nunca são sobrescritos. Toda take aceita salva em `imagens/masters/` com sufixo de
versão, `01-hero-v1.png`, `01-hero-v2.png`, e o arquivo que vai ao ar é uma cópia da versão
escolhida. A take que o operador acaba querendo normalmente é uma que uma take posterior
substituiu. Se um master se perder, o painel do fal guarda toda requisição e a saída dela na CDN
em Recent History, e dá para puxar de volta de lá.

## A lei do hero

**O hero mostra o resultado que o comprador leva. Nunca o prestador trabalhando.**

Isto é lei, não preferência. É a mesma lei do "venda o resultado, nunca a ferramenta", aplicada a
imagem, e é o único ajuste que separa um build encomendado de um template.

| Nicho | O hero mostra | Nunca |
|---|---|---|
| Estética automotiva | O carro pronto, brilhando | Alguém polindo uma lateral |
| Corretor de imóveis | O imóvel que vendeu | O corretor de braços cruzados |
| Academia | A sala com alunos no meio da série | Um professor posando com prancheta |
| Telhados | O telhado pronto na casa pronta | Uma equipe na escada |
| Odontologia | A sala de atendimento, calma e limpa | Um modelo de jaleco sorrindo |
| Restaurante | O prato na mesa real | Um chef encarando uma panela |
| Paisagismo | O jardim, pronto, visto da rua | Alguém segurando um aparador |

O comprador não está procurando um trabalhador. Ele está procurando o estado em que o carro, a
casa, o corpo ou o jardim dele vai estar na sexta. Mostre a sexta.

O único lugar onde o prestador cabe é uma seção de retrato, uma vez, e esse retrato é foto real
de pessoa real. Nunca gerada. Veja os dois modos de falhar mais abaixo.

### O hero é um quadro só, e ele é gerável

Segunda metade da mesma lei, e a metade que passa batido.

O slot do hero é uma imagem única de resultado pronto com um prompt de verdade no `imagens.md`.
Ele nunca é um par antes e depois, nunca um comparador deslizante, nunca dois arquivos. Antes e
depois é prova. Prova mora na galeria, e pela regra acima é sempre foto real do cliente. Então um
hero montado como par é um hero que o operador não consegue preencher sozinho, e a primeira coisa
que qualquer pessoa vê é uma caixa hachurada.

Isso importa por causa de quando a página é usada. O build normalmente acontece antes de o cliente
ter dito sim. O operador manda um site especulativo para ganhar o trabalho. Naquele dia ele não
tem nenhuma foto daquele negócio, porque ainda não é cliente dele. Se todo slot da página diz
FOTO DO CLIENTE, ele manda uma página de caixas vazias para a pessoa que está tentando fechar.

**O piso: o hero mais pelo menos uma imagem de seção são `gerar`, sempre.** Rode a contagem antes
de fechar a fase 4. Leia a coluna Origem do `imagens.md`, e se o slot 01 disser FOTO DO CLIENTE,
o build está errado e o hero é refeito como um quadro pronto único. Preencher o resto com o
celular do cliente é normal e bom. Não preencher nada não é.

## A receita de prompt

Monte todo prompt a partir de três entradas, nesta ordem:

1. **O resultado**, da coluna `Compra Este Resultado` da linha do nicho. Este é o assunto.
2. **A forma da prova**, da coluna `Prova A Coletar` da linha do nicho. É o que a imagem tem que
   provar.
3. **O visual**, da coluna `Direção De Imagem` da linha do estilo. É a luz, o cenário e a textura.

Essa terceira é o motivo de duas esteticistas automotivas receberem fotos diferentes. Puxe a
frase direto da linha em vez de escrever um prompt genérico.

| A linha do estilo diz | A cláusula que ela vira |
|---|---|
| Brilho de Oficina: garagem escura, uma fonte de luz dura, reflexos na pintura | "inside a dark concrete bay, one hard overhead light, an unbroken reflection along the hood" |
| Sala de Ferro: suor, magnésio, alunos reais no meio da série, feito de baixo | "chalk dust on black rubber floor, shot from floor height near the rack" |
| Balcão: fotos reais do imóvel e um retrato forte | "shot from the sidewalk at mid morning, the whole front of the house in frame" |
| Clínica Calma: fotos reais da sala em luz natural | "daylight from one window on the right, everything clean and put away" |

### As regras

- **30 a 100 palavras.** Abaixo de 30 o modelo inventa a metade que falta. Acima de 100 ele começa
  a derrubar cláusulas.
- **O assunto na frente.** As primeiras seis palavras nomeiam a coisa. "A freshly detailed black
  SUV parked inside..." e não "A photograph in a moody style depicting...".
- **Só estados presentes e positivos.** Diga o que está lá, não o que tirar. "Wheels clean and
  dry" ganha de "no dirt on the wheels". A única exceção são os dois modos de falhar abaixo, onde
  uma cauda negativa curta é permitida e necessária.
- **No máximo uma imagem de referência. Nunca uma colagem.** Jogar quatro fotos numa grade te dá
  a média de quatro fotos.
- **Grade natural de câmera de celular.** Luz do dia real ou uma fonte de luz nomeada, um pouco de
  grão. Escreva como se o cliente tivesse fotografado no celular dele, porque é nisso que o
  comprador acredita.
- **Nunca escreva:** "flat colour range", "auto HDR", "colour graded". Cada uma dessas puxa a
  saída para o visual plástico de banco de imagem que este plugin inteiro existe para evitar. Pule
  "cinematic", "8k" e "hyperrealistic" pelo mesmo motivo.
- **Cuidado com o cenário brasileiro.** Um modelo treinado em foto americana entrega subúrbio
  americano por padrão: casa de madeira, gramado na frente, caixa de correio na calçada. Se o
  comprador é de São Paulo ou de Belo Horizonte, aquilo se lê como estrangeiro na hora. Nomeie o
  contexto no prompt: "a Brazilian city street", "a tiled front wall with a metal gate", "a small
  concrete driveway behind a sliding gate", "tropical plants". Confira a saída contra uma foto
  real do bairro do cliente antes de aceitar.

### Os dois modos de falhar

Imagem de IA falha em duas coisas, repetidamente: pessoas, e texto que precisa ser legível. Os
dois são evitáveis na hora do planejamento, que é justamente o ponto.

**Pessoas.** Mãos, dentes, olhos e a quinta pessoa no fundo. E todo humano gerado que deveria ser
deste negócio também é uma mentira que o cliente vai ter que defender. Então não precise deles. A
sala vazia na abertura, o carro pronto sem ninguém, o prato montado, o jardim pronto visto da rua.
Cada uma dessas vende mais que uma pessoa falsa de qualquer jeito. Quando um rosto for realmente
necessário, ele é foto real do dono real, da lista de fotos, ou o slot vira tipografia.

**Texto.** Placa, logo, placa de carro, quadro de preços, telefone na van. Texto gerado derrete.
Planeje o quadro para nenhum texto precisar ser legível: vire a placa para longe da câmera, corte
acima do letreiro, fotografe a van pelo lado das rodas, estacione o carro com a placa fora do
quadro. Depois feche o prompt com uma cláusula curta nomeando o que está ausente.

Feche todo prompt com a mesma cauda: `No people in the frame, no signage or lettering.` Tire a
primeira metade quando houver uma pessoa em quadro de propósito.

### Quatro prompts reais

Copie o formato destes. Eles são o padrão.

**Estética automotiva, hero, Brilho de Oficina.** O resultado do nicho é pintura que ainda parece
molhada dois anos depois. A prova é antes e depois do mesmo carro.

```
A freshly detailed black SUV parked inside a dark concrete garage bay, one hard overhead
light directly above the roof, the hood and doors holding a clean unbroken reflection of the
light strip, water beads still sitting on the rear quarter panel, damp floor under the
tires, wheels clean and dry, evening light in the open bay door behind it. Shot on a phone,
single light source, deep shadows, slight grain. No people in the frame, no signage or
lettering.
```

**Corretor de imóveis, hero, Balcão.** O resultado do nicho é a venda por um número. A prova são
vendas recentes com preço e tempo de anúncio. A placa fica virada para nada precisar ser legível.

```
A two storey house on a quiet Brazilian residential street at mid morning, a tiled front
wall with a sliding metal gate, small paved driveway, potted tropical plants by the entrance,
lights on inside, a small yard sign at the edge of the wall angled away from the camera,
parked cars further down the block. Shot on a phone from the sidewalk, flat overcast
daylight, slight grain. No people in the frame, no readable lettering.
```

**Academia, foto da sala, Sala de Ferro.** Os alunos e os resultados deles são fotos reais. O que
se gera é a sala, vazia, na abertura.

```
An empty warehouse gym floor early in the morning, four squat racks in a row with loaded
barbells resting on the pins, chalk dust across the black rubber floor, kettlebells lined up
along the wall by size, a wall clock high on the brick, daylight coming through one high
window on the left. Shot on a phone from the doorway, one window as the light source, slight
grain. No people in the frame, no lettering on the walls.
```

**Odontologia, foto da sala, Clínica Calma.** O comprador com medo quer ver a sala em que vai
sentar. O retrato do profissional ao lado é foto real, sempre.

```
A small dental treatment room with the chair reclined and empty, daylight from a window on
the right falling across the headrest, instrument tray closed and clean, a green plant on
the low cabinet, pale wood floor, blinds half open. Shot on a phone from the doorway at
chest height, natural daylight only, slight grain. No people in the frame, no brand names on
the equipment.
```

### Confira a saída antes de colocar

- Conte os dedos, conte as pernas da cadeira, conte as rodas.
- Leia toda superfície que possa ter texto. Qualquer letreiro embolado mata a imagem, por melhor
  que esteja o resto.
- Confira os reflexos. Um reflexo que mostra algo que não está na sala é a denúncia.
- Confira contra o `Nunca Venda Isto` do nicho. Um prompt consegue voltar a vender a ferramenta
  sem você perceber.
- Emblema de marca real conta como logo gerada. Um símbolo no centro da roda ou o nome do modelo
  na traseira mata a take. Gere de novo com "wheel centres plain, no badges, emblems or model
  lettering anywhere on the car" no prompt.
- A cláusula de câmera de celular às vezes queima uma data laranja no canto. Se aparecer,
  acrescente "no timestamp, no date stamp, no on-image text" e gere de novo.
- Confira se a cena parece brasileira. Caixa de correio na calçada, gramado sem muro e placa de
  rua americana denunciam a imagem para qualquer comprador daqui.

No máximo duas regerações. Se a terceira ainda tem texto derretido, mude o enquadramento em vez
das palavras.

## O vídeo do hero

Quando o hero virar vídeo, anime o quadro de hero escolhido em vez de gerar uma cena nova.
Imagem para vídeo com o Seedance no fal, a partir do master final do hero:

```
Slow gentle camera push in toward the subject, ambient motion only, steam or dust drifting,
reflections shimmering subtly, everything else almost still, no cuts, no camera shake,
smooth cinematic slow zoom, seamless loop.
```

- 5 segundos em 720p bastam por baixo de um véu. Não pague por mais.
- Um loop com aproximação salta quando reinicia. Renderize para a frente mais invertido e junte
  com ffmpeg, para o loop respirar para dentro e para fora sem corte.
- Comprima em h264, crf 25, faststart, sem áudio. Alvo abaixo de 2MB.
- O vídeo é mudo, faz loop, toca inline e fica sobre a imagem de poster. No celular fica a foto.
  Marcação em `03-build.md`.

## Técnico

| Slot | Tamanho | Proporção | Formato | Peso |
|---|---|---|---|---|
| Hero, desktop | 1920x1080 | 16 / 9 | AVIF com reserva em WebP | Abaixo de 200KB |
| Hero, celular | 828x1104 | 3 / 4 | AVIF com reserva em WebP | Abaixo de 150KB |
| Item de galeria | 1200x900 | 4 / 3 | WebP | Abaixo de 120KB |
| Antes ou depois | 1200x900 | 4 / 3 | WebP | Abaixo de 120KB |
| Miniatura de card | 800x600 | 4 / 3 | WebP | Abaixo de 80KB |
| Retrato | 1000x1250 | 4 / 5 | WebP | Abaixo de 120KB |
| Open Graph | 1200x630 | 40 / 21 | JPEG ou PNG | Abaixo de 300KB |
| Favicon | fonte 512x512, mais um ico 32x32 | 1 / 1 | PNG e ICO | Abaixo de 20KB |

A coluna de proporção é o que vai em `--slot-ratio`. Defina uma vez na fase 3 e o arquivo real
entra sem mexer em nada.

Regras:

- Ponha `width` e `height` explícitos em toda imagem para nada pular enquanto carrega.
- `loading="lazy"` em tudo abaixo da dobra. Nunca no hero.
- `object-fit: cover` com um `object-position` escolhido. Rosto não fica na borda do corte.
- Sirva um corte separado de celular para o hero. Cortar um hero deitado para celular te dá uma
  faixa de céu.
- Gere no tamanho listado ou maior, e comprima para baixo. Nunca faça upscale de uma pequena.

## Texto alternativo

Escrito para uma pessoa usando leitor de tela, e por tabela ajuda na busca. Em português, como o
resto da página.

```
NÃO   alt="imagem1"
NÃO   alt="telhadista em curitiba telhado empresa de telhado melhor telhadista"
NÃO   alt="imagem placeholder do hero"
SIM   alt="Telhado de telha cerâmica pronto em um sobrado no Cabral, Curitiba"
```

O texto alternativo entra na hora do build, descrevendo a foto que vai existir, e nunca menciona o
placeholder. É a mesma frase que está no `imagens.md`, então escreva uma vez e copie nos dois.

Imagem de fundo decorativa leva `alt=""`. Nunca deixe o atributo de fora.

## O portão

A caixa 5 fecha quando existe um arquivo real em cada slot. Não quando os slots estão colocados,
não quando os prompts estão escritos, não quando fica bom na call de demonstração.

Então a entrega fala assim, em voz alta, toda vez:

```
ABERTA 5 Imagens: 11 slots, 0 preenchidos. Prompts estão no imagens.md.
Os slots 04 a 09 são os pares de antes e depois e precisam das fotos do cliente, não de geradas.
```

Isso é um build pronto com uma caixa aberta, que é honesto e traz as fotos de volta em um dia.
"Imagens prontas" com uma caixa hachurada no hero não é, e o cliente descobre na call.

A regra antiga aqui dizia nunca publicar um placeholder. A regra nova é mais dura, não mais
frouxa: publique o slot, dimensionado e com prompt, e mantenha a caixa 5 aberta até os arquivos
reais chegarem. Uma caixa cinza escrito "imagem em breve" e nada mais continua proibida. Um slot
medido carregando o próprio prompt é uma ordem de serviço.

Próximo: `05-polimento.md`.
