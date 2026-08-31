# imagens.md

Copie este arquivo para a raiz do projeto como `imagens.md`. O build escreve ele durante a fase 3,
no mesmo momento em que coloca os slots na marcação. Ele é a ordem de serviço de fotos do operador.

Uma linha por slot. Nunca um slot na página que esteja faltando aqui, e nunca uma linha aqui sem
slot na página.

## O cabeçalho que o operador lê

Mantenha este bloco no topo de todo `imagens.md` gerado, preenchido para o projeto.

```
Site: Estética Acme, Curitiba
Estilo: Brilho de Oficina   Paleta: P03   Slots: 11   Preenchidos: 0

COMO PREENCHER UM SLOT
1. Copie o prompt do slot.
2. Cole no fal.ai, no Higgsfield ou no ChatGPT. Qualquer um dos três. Mesmo prompt, sem reescrever.
3. Gere no tamanho em pixels da linha, ou maior. Nunca faça upscale de uma pequena.
4. Salve o arquivo em imagens/ com o Nome de arquivo exato abaixo. Não renomeie.
5. Recarregue a página. O placeholder sumiu e nada se mexeu.

Linhas marcadas FOTO DO CLIENTE não são geradas. Peça ao cliente. Um antes e depois gerado é
fraude, e um rosto gerado é uma mentira que o cliente vai ter que defender.

Os prompts estão em inglês de propósito: os modelos de imagem rendem mais assim. O texto do site
continua em português.

A caixa 5 fica ABERTA até Preenchidos igualar Slots.
```

Três ferramentas, um prompt. fal.ai, Higgsfield e ChatGPT são intercambiáveis aqui. Use a que o
operador já paga. Não escreva parâmetro específico de ferramenta dentro de um prompt, porque isso
quebra as outras duas.

## A tabela de resumo

```markdown
| # | Arquivo | Pixels | Proporção | Onde aparece | Origem | Status |
|---|---|---|---|---|---|---|
| 01 | 01-hero-suv-preta-depois.webp | 1920x1080 | 16 / 9 | Hero, sangria total | gerar | vazio |
| 01m | 01-hero-suv-preta-depois-mobile.webp | 828x1104 | 3 / 4 | Hero abaixo de 640px | gerar | vazio |
| 02 | 02-box-interno.webp | 1200x900 | 4 / 3 | Como funciona, passo 1 | gerar | vazio |
| 03 | 03-retrato-dono.webp | 1000x1250 | 4 / 5 | Seção do dono | FOTO DO CLIENTE | vazio |
| 04 | 04-antes-sedan-prata.webp | 1200x900 | 4 / 3 | O trabalho, par 1 esquerda | FOTO DO CLIENTE | vazio |
| 05 | 05-depois-sedan-prata.webp | 1200x900 | 4 / 3 | O trabalho, par 1 direita | FOTO DO CLIENTE | vazio |
| 10 | 10-open-graph.webp | 1200x630 | 40 / 21 | Prévia do link no WhatsApp | gerar | vazio |
| 11 | 11-favicon.png | 512x512 | 1 / 1 | Aba do navegador | LOGO DO CLIENTE | vazio |
```

Status é `vazio` ou `preenchido`. Nada além disso. Nada de "em andamento", nada de "pendente",
porque os dois querem dizer vazio e se leem como pronto.

## O bloco por slot

A tabela é o mapa. Depois cada slot ganha o próprio bloco, porque um prompt dentro de célula de
tabela quebra em algo que ninguém consegue copiar. Bloco de código para o prompt, para copiar em
um clique.

### Exemplo pronto, preenchido

Abaixo é exatamente o que o build deve escrever. Este é o padrão de quão específico cada campo tem
que ser.

---

**01. Hero**

Arquivo `imagens/01-hero-suv-preta-depois.webp` e `imagens/01-hero-suv-preta-depois-mobile.webp`
Tamanho 1920x1080 desktop, 828x1104 celular
Proporção 16 / 9 desktop, 3 / 4 abaixo de 640px
Onde Hero, sangria total, atrás do título e do botão de WhatsApp
Alt `SUV preta estacionada na frente do box depois da estética completa, a pintura refletindo o céu`
Origem gerar
Status vazio

```
A freshly detailed black SUV parked inside a dark concrete garage bay, one hard overhead
light directly above the roof, the hood and doors holding a clean unbroken reflection of the
light strip, water beads still sitting on the rear quarter panel, damp floor under the
tires, wheels clean and dry, evening light in the open bay door behind it. Shot on a phone,
single light source, deep shadows, slight grain. No people in the frame, no signage or
lettering.
```

Para o corte de celular, rode o mesmo prompt acrescentando: `Vertical frame, the car filling the
lower two thirds.` Não corte o arquivo de desktop. Um hero deitado cortado no celular é uma faixa
de céu.

---

**02. O box**

Arquivo `imagens/02-box-interno.webp`
Tamanho 1200x900
Proporção 4 / 3
Onde Como funciona, passo um, coluna da esquerda
Alt `O box da estética com o portão aberto e as luzes acesas, o piso livre e pronto`
Origem gerar
Status vazio

```
An empty detailing bay with the roller door open to the street, polished concrete floor
still damp in one corner, a rolling tool cart parked against the wall, coiled hoses on a
wall hook, one work light overhead and daylight coming in through the open door. Shot on a
phone from just inside the door, slight grain. No people in the frame, no signage or
lettering.
```

---

**03. Retrato do dono**

Arquivo `imagens/03-retrato-dono.webp`
Tamanho 1000x1250
Proporção 4 / 5
Onde Seção do dono, coluna da direita, ao lado dos anos e das avaliações
Alt `Marco, o dono, em pé na entrada do box com a roupa de trabalho`
Origem FOTO DO CLIENTE. Não gerar.
Status vazio

```
Não é prompt. Peça esta foto ao cliente:
Fique na entrada do box, com a roupa de trabalho, da cintura para cima, o celular na altura do
peito, com a luz do dia atrás de quem está fotografando. Uma tomada, sem filtro, manda o original.
Manda como documento no WhatsApp, senão chega comprimido e não serve.
Um rosto gerado numa seção de dono é a forma mais rápida de perder o contrato.
```

---

**04 e 05. Antes e depois, par um**

Arquivo `imagens/04-antes-sedan-prata.webp`, `imagens/05-depois-sedan-prata.webp`
Tamanho 1200x900 cada
Proporção 4 / 3
Onde O trabalho, primeiro par, esquerda e direita
Alt `Sedan prata antes do polimento, com marcas circulares visíveis no capô` e
`O mesmo sedan prata depois do polimento, o capô refletindo a luz do teto sem falha`
Origem FOTO DO CLIENTE. Não gerar.
Status vazio

```
Não é prompt. Mesmo carro, mesmo ponto do piso, mesma luz, nas duas fotos.
Marque o chão com fita se as duas fotos forem em dias diferentes.
Se só existe o depois, use só o depois e apague o slot do antes.
Em odontologia, medicina e estética, confira a regra do conselho antes de montar o par.
```

---

**10. Open Graph**

Arquivo `imagens/10-open-graph.webp`
Tamanho 1200x630
Proporção 40 / 21
Onde Prévia do link quando a página é colada num WhatsApp
Alt Não usado. Coloque a mesma descrição na meta tag.
Origem gerar
Status vazio

```
A freshly detailed black SUV shot from the front three quarter angle inside a dark bay, one
hard overhead light, wide empty space on the left half of the frame for text. Shot on a
phone, deep shadows, slight grain. No people in the frame, no signage or lettering.
```

Deixe a metade esquerda quieta. O nome do negócio e a cidade entram como texto de verdade por
cima, no build, nunca gerados dentro da imagem.

---

**11. Favicon**

Arquivo `imagens/11-favicon.png` mais `favicon.ico` em 32x32
Tamanho fonte em 512x512
Proporção 1 / 1
Onde Aba do navegador
Alt Não usado.
Origem LOGO DO CLIENTE. Não gerar.
Status vazio

```
Não é prompt. Pegue a marca do cliente no cliente.md.
Se não existir marca, componha a primeira letra na fonte display sobre a cor do accent e diga isso
na entrega. Uma logo gerada é problema de marca registrada, não escolha de design.
```

---

## Regras para escrever este arquivo

1. **Todo slot da página tem uma linha.** Percorra a marcação e conte os elementos `figure.slot`.
   As contagens têm que bater.
2. **O prompt está pronto, não é modelo.** Nada de `[nicho]`, nada de `[cor]`, nada de lacuna. O
   operador cola como está. Um prompt com lacuna é uma tarefa, não uma ordem de serviço.
3. **Os prompts vêm da receita de `04-imagens.md`.** Resultado da linha do nicho, forma da prova
   da linha do nicho, visual da linha do estilo. De 30 a 100 palavras, assunto primeiro, estados
   positivos, grade de câmera de celular, a cauda negativa para pessoas e letreiros. Em inglês.
4. **O prompt do hero mostra o resultado que o comprador leva.** Nunca o prestador trabalhando.
   Essa lei está em `04-imagens.md` e é conferida aqui.
5. **O slot 01 é um arquivo só e a Origem dele é `gerar`.** O hero é um quadro pronto único com um
   prompt de verdade, nunca um par de antes e depois, porque um par é FOTO DO CLIENTE por lei e
   deixaria o operador sem conseguir preencher a primeira coisa que qualquer pessoa vê. Conte a
   coluna Origem antes de entregar o arquivo: se toda linha diz FOTO DO CLIENTE, a página é caixa
   vazia no dia em que ela é mandada para um prospecto. O hero mais uma imagem de seção são
   `gerar`, sempre.
6. **Marque com clareza os slots de foto real.** Pares de antes e depois, rostos, logos, e
   qualquer foto que afirme ser o trabalho real deste negócio. Esses dizem FOTO DO CLIENTE e
   carregam a instrução da foto em vez de um prompt.
7. **O texto alternativo bate com a marcação exatamente.** A mesma frase nos dois lugares, escrita
   para a foto real, em português.
8. **Atualize Preenchidos conforme os arquivos chegam.** O número do topo é o que a avaliação das
   nove caixas lê.

## O que este arquivo não é

Não é um painel de referências. Não é uma lista de ideias. Não é "a gente poderia colocar fotos
aqui". É uma lista de arquivos que ainda não existem, cada um com a instrução exata que o cria, no
tamanho exato que a página já está segurando aberto.
