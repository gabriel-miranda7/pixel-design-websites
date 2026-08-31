# Fase 3. Build

Tokens primeiro, seções em segundo, texto por último. Nessa ordem, porque texto escrito antes de
o layout existir sempre sai comprido demais.

## Passo 1. Tokens

Escreva o sistema de design inteiro como variáveis antes de escrever uma única seção. Copie os
hex da linha da paleta e os valores de fonte da linha do par. Não digite de memória.

```css
@import url('<Import do Google Fonts, de fontes.csv>');

:root {
  /* Cor: cinco valores, de paletas.csv. Sem sexto. */
  --surface:  #F4F1EC;
  --raised:   #E5E0D6;
  --ink:      #14161A;
  --muted:    #5E6269;
  --accent:   #F2A20C;
  --on-accent:#14161A;

  /* Tipografia: de fontes.csv */
  --font-display: 'Archivo Black', 'Arial Black', sans-serif;
  --font-body:    'Archivo', system-ui, sans-serif;

  /* Espaço: uma escala, nada de valor arbitrário */
  --s1: 0.25rem; --s2: 0.5rem;  --s3: 0.75rem; --s4: 1rem;
  --s5: 1.5rem;  --s6: 2rem;    --s7: 3rem;    --s8: 4rem;
  --s9: 6rem;    --s10: 8rem;

  /* Forma: da linha do estilo */
  --radius: 0px;
  --line: 1px solid color-mix(in srgb, var(--ink) 12%, transparent);

  /* Movimento: da linha do estilo */
  --t-fast: 150ms;
  --t-slow: 250ms;
  --ease: cubic-bezier(0.2, 0, 0, 1);
}

@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
  }
}
```

Regras de token:

- Toda cor do build referencia uma variável. Um hex cru dentro de um componente é bug.
- O respiro de seção é `var(--s9)` no desktop e `var(--s7)` no celular. Escolha uma vez, use em
  todo lugar.
- Sombras são opcionais e normalmente erradas. Se usar uma, use uma: `0 1px 2px rgba(0,0,0,.06)`.
  Sombra colorida em camadas é marca registrada de IA.
- Borda ganha de sombra para separar coisas numa superfície clara.
- **Ponha `lang="pt-BR"` no `<html>` e confira as acentuadas na fonte escolhida.** Escreva
  `Ação, coração, você, José` num h1 e num parágrafo antes de seguir. Se algum caractere pular
  para outra fonte, o par não tem latin-ext e sai.

## Passo 2. Seções

Pegue a string `Ordem Das Seções` da linha do estilo em `estilos.csv` e construa nessa ordem.
Não reordene porque uma seção parece mais interessante. A ordem foi definida pelo que o comprador
daquele nicho precisa ver e quando.

Regras de seção que valem em todo estilo:

- Uma ideia por seção. Se uma seção tem dois títulos, são duas seções.
- Toda seção que faz uma afirmação é seguida por algo que a prova.
- A ação de dinheiro aparece no hero, no meio e no fim. Três vezes, mesmo texto, mesma cor.
- Largura máxima de leitura é 68 caracteres. Sangria total é para imagem, não para parágrafo.
- Nada entre o hero e o primeiro elemento de prova. Prova vem em segundo, sempre.

Especificações padrão de componente:

| Componente | Especificação |
|---|---|
| Botão primário | Fundo `--accent`, texto `--on-accent`, 52px de altura, 24px de respiro lateral, `--radius`, peso 600, hover escurece 8 por cento em `--t-fast` |
| Botão secundário | Transparente, borda de 1px em `--ink`, texto `--ink`, mesma altura |
| Card | Fundo `--raised`, borda `--line`, respiro `--s5`, `--radius`. Sem sombra, a não ser que o estilo peça |
| Campo | 52px de altura, borda de 1px em `--muted`, texto de no mínimo 16px para o iOS não dar zoom, anel de foco visível em `--accent` |
| Link | `--accent`, sublinhado no hover, nunca uma cor que não seja o accent |
| Faixa de prova | Faixa `--raised`, uma linha, no máximo quatro itens, rótulos em `--muted` e valores em `--ink` |

Só um botão primário por altura de tela. É isso que faz ele ser primário. Uma barra fixa no
celular conta como botão em toda tela, então o CTA do cabeçalho sai quando a barra entra.

### Onde o accent pode aparecer

O accent é a coisa mais escassa do build. Duas casas decorativas, e esse é o orçamento inteiro:
a ação de dinheiro, e um elemento de apoio que você diz em voz alta na entrega. Todo o resto usa
`--ink` ou `--muted`.

Estados funcionais não gastam o orçamento, porque o comprador lê como retorno e não como
decoração: anel de foco, cor de erro, link dentro de um parágrafo. Esses são de graça. Estrela de
avaliação, marcador de lista, selo, tag, borda de card, asterisco de campo obrigatório e régua de
seção não são. Esses são os dez lugarezinhos por onde o accent vaza e o motivo de uma página
acabar com cara de tema pronto.

Antes de sair deste passo, liste todo seletor que toca `var(--accent)`. Se mais de dois forem
decorativos, corte para dois.

## Passo 3. Slots de imagem

Regra dura. Todo slot de imagem entra na marcação enquanto você constrói as seções, não depois.
Uma página que sai sem slot de imagem não é uma página esperando fotos, é uma página que esqueceu
das fotos. Um site de estética automotiva sem um carro nele se lê como template.

O slot é um elemento de verdade desde o primeiro build. Ele segura o tamanho exato que a foto real
vai ocupar, carrega o texto alternativo que a foto vai precisar, e aponta para o caminho onde a
foto vai morar. Quando o operador solta o arquivo lá, nada na página se mexe e nenhuma marcação é
editada.

### A marcação

Este é o padrão. Copie. Não invente um segundo padrão.

```html
<figure class="slot" style="--slot-ratio: 16 / 9; --slot-focus: 50% 45%">
  <img src="imagens/01-hero-suv-preta-depois.webp"
       alt="SUV preta estacionada na frente do box depois da estética completa, a pintura refletindo o céu"
       width="1920" height="1080" decoding="async" fetchpriority="high"
       onerror="this.remove()">
  <figcaption>Slot de foto 01. Salvar como imagens/01-hero-suv-preta-depois.webp, 1920x1080.
    Prompt 01 no imagens.md.</figcaption>
</figure>
```

```css
.slot {
  position: relative;
  margin: 0;
  box-sizing: border-box;      /* a borda do placeholder não pode crescer a caixa */
  aspect-ratio: var(--slot-ratio);
  background: var(--raised);
  border-radius: var(--radius);
  overflow: hidden;
}

/* O placeholder é pintado pela própria figure, no primeiro quadro, sempre.
   Ele nunca espera uma requisição falhar. */
.slot::before {
  content: "";
  position: absolute;
  inset: 0;
  z-index: 0;
  background: repeating-linear-gradient(135deg,
    transparent 0 20px,
    color-mix(in srgb, var(--ink) 5%, transparent) 20px 21px);
  box-shadow: inset 0 0 0 1px color-mix(in srgb, var(--ink) 12%, transparent);
}

.slot figcaption {
  position: absolute;
  z-index: 0;
  left: 0; right: 0; bottom: 0;
  padding: var(--s3) var(--s4);
  font-family: var(--font-body);
  font-size: 12px;
  line-height: 1.4;
  letter-spacing: 0.04em;
  color: var(--muted);
  background: color-mix(in srgb, var(--surface) 88%, transparent);
}

/* A foto fica por cima e cobre o placeholder no instante em que decodifica. */
.slot img, .slot picture { position: absolute; inset: 0; z-index: 1; }

.slot img {
  display: block;
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: var(--slot-focus, 50% 50%);
}
```

Como isso se comporta. A figure pinta o próprio placeholder: o preenchimento raised, um fio de
borda por dentro, uma hachura diagonal fraca, e uma legenda pequena em muted nomeando o arquivo.
Isso acontece no primeiro quadro, antes de qualquer requisição de imagem sair, então o slot se lê
como caixa reservada e medida desde o instante em que a página aparece. A foto é empilhada por
cima. No dia em que o operador salvar o arquivo real naquele caminho, ela cobre a hachura e a
legenda e as duas somem. Sem editar marcação, sem pulo de layout, sem ícone de imagem quebrada.

Não ligue o placeholder em `:not(:has(img))` com um `onerror` que remove a imagem que falhou. Essa
versão parece certa no hero e está errada em todo o resto. Todo slot abaixo da dobra carrega
`loading="lazy"`, então a requisição só sai quando o leitor chega perto, então o erro nunca
dispara, então o placeholder nunca liga. Um build real saiu assim e foi capturado com sete dos
oito slots como retângulos chapados e mortos. Placeholder que depende de uma requisição falhar é
placeholder que ainda não está lá. Pinte primeiro, cubra depois.

`onerror="this.remove()"` continua na imagem, mas só para tirar o ícone de imagem quebrada do
navegador. Nada do placeholder depende mais dele.

A linha de `box-sizing` fica. O fio é uma sombra interna, então não custa layout em nenhum dos
dois estados, e vazio e cheio medem igual até a casa decimal.

Com JavaScript desligado e o arquivo ainda faltando, o navegador desenha a marca de imagem
quebrada dele por cima do slot. A caixa medida e a hachura embaixo continuam ali, então ele
continua dimensionado e continua se lendo como slot. Diga isso na entrega se alguém perguntar.

O hero ganha um segundo corte, então ele ganha `<picture>`. Mesmo invólucro, mesmo comportamento.
O elemento `picture` é posicionado junto com a imagem, então um vazio não ocupa espaço sobre o
placeholder.

```html
<figure class="slot slot--hero" style="--slot-ratio: 16 / 9">
  <picture>
    <source media="(max-width: 640px)" srcset="imagens/01-hero-suv-preta-depois-mobile.webp">
    <img src="imagens/01-hero-suv-preta-depois.webp"
         alt="SUV preta estacionada na frente do box depois da estética completa, a pintura refletindo o céu"
         width="1920" height="1080" fetchpriority="high" onerror="this.remove()">
  </picture>
  <figcaption>Slot de foto 01. Dois arquivos, desktop e celular. Prompt 01 no imagens.md.</figcaption>
</figure>

<style>
  @media (max-width: 640px) { .slot--hero { --slot-ratio: 3 / 4; } }
</style>
```

### O hero como fundo de sangria total

O visual base para um site especulativo: a imagem do hero é o fundo da seção, o título fica por
cima, e um véu mantém a tipografia legível. O assunto fica de um lado do quadro e o título é dono
do lado escuro. Diga qual lado no prompt.

```html
<section class="hero">
  <figure class="slot slot--hero-bg" style="--slot-focus: 65% 55%">
    <picture>
      <source media="(max-width: 640px)" srcset="imagens/01-hero-mobile.webp">
      <img src="imagens/01-hero.webp" alt="..." width="1920" height="1080"
           fetchpriority="high" onerror="this.remove()">
    </picture>
    <video class="hero-video" src="imagens/01-hero-video.mp4"
           autoplay muted loop playsinline aria-hidden="true" onerror="this.remove()"></video>
    <figcaption>Slot de foto 01. Prompts no imagens.md.</figcaption>
  </figure>
  <div class="scrim" aria-hidden="true"></div>
  <div class="wrap hero-content">...</div>
</section>
```

```css
.hero { position: relative; min-height: clamp(560px, 86vh, 820px); display: flex;
  align-items: center; overflow: hidden; }
.hero .scrim { position: absolute; inset: 0; z-index: 2; pointer-events: none; opacity: 0;
  background: linear-gradient(90deg,
    color-mix(in srgb, var(--surface) 84%, transparent) 0%,
    color-mix(in srgb, var(--surface) 55%, transparent) 55%,
    color-mix(in srgb, var(--surface) 20%, transparent) 100%); }
.hero:has(.slot--hero-bg img) .scrim { opacity: 1; }
.hero-content { position: relative; z-index: 3; width: 100%; }

/* DEPOIS das regras base de .slot, senão o position: relative base ganha a cascata e a
   figure colapsa para tamanho zero. Esse bug já foi para produção uma vez. Mantenha a ordem. */
.slot.slot--hero-bg { position: absolute; inset: 0; border-radius: 0; }
.slot.slot--hero-bg::before { background: repeating-linear-gradient(135deg,
  transparent 0 20px, color-mix(in srgb, var(--ink) 8%, transparent) 20px 21px); }
.slot.slot--hero-bg figcaption { bottom: auto; top: 0; }

.slot video { position: absolute; inset: 0; z-index: 1; width: 100%; height: 100%;
  object-fit: cover; object-position: var(--slot-focus, 50% 50%); }
@media (max-width: 640px) { .hero-video { display: none; } }
```

Regras que fazem isso funcionar:

- O véu só pinta quando existe imagem. Está ligado em `:has(img)`, o que é seguro aqui porque o
  hero carrega de imediato, então arquivo faltando dispara o onerror e se remove. O slot vazio
  mantém a hachura em vez de virar um bloco morto escurecido.
- A hachura do hero roda em 8 por cento em vez de 5, e a legenda gruda no topo para ficar dentro
  do primeiro quadro em telas curtas.
- O vídeo fica sobre a imagem de poster. A imagem continua como reserva e como o hero inteiro no
  celular. Receita de vídeo em `04-imagens.md`.
- Se o par for o F17, três ou quatro palavras do h1 vão num span em Instrument Serif itálico e no
  accent, seguradas em uma linha só. Esse span é o único uso decorativo do accent.

### A entrada, e o único movimento com script

Uma subida quieta no carregamento, escalonada, e mais nada se mexe na rolagem.

```css
@keyframes rise { from { opacity: 0; transform: translateY(14px); } to { opacity: 1; } }
.hero-content .kicker { animation: rise 500ms var(--ease) 60ms backwards; }
.hero-content h1 { animation: rise 600ms var(--ease) 140ms backwards; }
.hero-content .lead { animation: rise 600ms var(--ease) 220ms backwards; }
.hero-content .hero-actions { animation: rise 600ms var(--ease) 300ms backwards; }
```

O bloco global de movimento reduzido já mata isso. Imagem de card e de galeria pode escalar 1.03
em 400ms no hover. Esse é o orçamento inteiro de movimento, mais o vídeo do hero.

### Cards que carregam foto

Card de pacote e de serviço começa com um slot de imagem colado no topo do card, depois o nome,
uma linha de texto com menos de doze palavras, e o preço. Nada de marcadores num card que tem foto.

```css
.card .slot { margin: calc(-1 * var(--s5)) calc(-1 * var(--s5)) 0;
  border-radius: var(--radius) var(--radius) 0 0; }
```

### Ícones da faixa de prova

Cada item de prova pode levar um ícone SVG de traço, 22px, acima do valor, centralizado. Ícone no
accent é uso decorativo do accent. Conte na auditoria e diga em voz alta na entrega.

### As regras dos slots

1. **A proporção é travada no invólucro.** `aspect-ratio` na figure, `width` e `height` na
   imagem. A caixa tem o mesmo tamanho vazia e cheia.
2. **Os caminhos de arquivo moram em `imagens/` na raiz do projeto.** Crie a pasta durante o
   build, mesmo vazia. Nomeie todo arquivo como `NN-slot-assunto.webp`, minúsculo, com hífen,
   onde `NN` bate com o número da linha em `imagens.md`. `01-hero-suv-preta-depois.webp`,
   `04-antes-sedan-prata.webp`, `07-retrato-dono.webp`. O corte de celular acrescenta `-mobile`.
   Nada de acento nem de espaço em nome de arquivo.
3. **O texto alternativo é escrito para a foto real**, no presente, descrevendo o que a foto vai
   mostrar. Nunca a palavra placeholder, nunca o nome do arquivo, nunca uma lista de palavras-chave.
   Slot decorativo leva `alt=""` e nenhuma legenda.
4. **O placeholder nunca parece quebrado, e ele está lá no primeiro quadro.** Sem ícone de imagem
   quebrada, sem X vermelho, sem "imagem em breve" em corpo 24 atravessando o hero. Preenchimento
   neutro, fio de borda, legenda pequena, tudo pintado por CSS. Um slot nunca pode precisar de uma
   requisição falhada para parecer um slot, porque todo slot abaixo da dobra é lazy e essa
   requisição não aconteceu.
5. **Nunca foto de banco de imagem, nem para a demonstração.** A foto de banco que você põe para
   a demo parecer cheia é a que vai publicada. Um slot vazio honesto ganha dela toda vez.
6. **O build escreve `imagens.md` na raiz do projeto.** Uma linha por slot, com o prompt. Modelo e
   formato em `templates/imagens.md`, receita em `04-imagens.md`. Um slot que não está no
   `imagens.md` não existe do ponto de vista do operador.
7. **Diga que a caixa 5 está ABERTA em voz alta** na entrega, com a contagem. "12 slots, 0
   preenchidos" é um build pronto com uma caixa aberta. "Imagens prontas" com um hero hachurado é
   mentira.

### Quantos slots

Tire da `Ordem Das Seções` da linha do estilo e da `Prova A Coletar` da linha do nicho. Uma home
de serviço local normalmente fica entre oito e quatorze. Se a sua página tem três, você pulou a
seção de prova que vende o serviço.

### Olhe os slots vazios antes de seguir

Ler o CSS não é a checagem. Abra a página com `imagens/` ainda vazia e tire uma captura da página
inteira, sem rolar antes. Todo slot vazio tem que mostrar a hachura e a legenda nessa captura,
incluindo o último, lá no rodapé.

Um bloco chapado nessa captura significa que o placeholder está ligado em algo que ainda não
aconteceu. Conserte o CSS, não role até aparecer. O prospecto que abre o site especulativo vê o
mesmo bloco chapado que você acabou de ver, e bloco chapado é a cara de uma imagem quebrada.

Sem navegador neste ambiente? Então diga na entrega que os slots vazios não foram renderizados,
com essas palavras, e coloque na lista de travas. Nunca marque como conferido.

## Passo 4. Texto

Texto é onde uma página bonita morre. Quatro regras.

### Regra 1. Venda o resultado

Leia as colunas `Compra Este Resultado` e `Nunca Venda Isto` do nicho antes de escrever uma
palavra.

```
NÃO  Vitrificação premium com nanotecnologia 9H, aplicada por instaladores certificados.
SIM  Sua pintura ainda vai repelir água em 2029. Pronto em uma visita.

NÃO  Odontologia completa para toda a família em ambiente de última geração.
SIM  Uma limpeza que não dói, e o preço antes de a gente começar.

NÃO  Entregamos soluções em paisagismo sob medida para a sua necessidade.
SIM  Seu jardim fica pronto o ano todo. Um preço, de abril a outubro.
```

### Regra 2. Apague as palavras de IA e veja o que sobra

Escreva a linha. Depois tire estas e leia o que restou. Se a frase sumiu, a afirmação era vazia e
você tem que achar uma de verdade.

Proibidas de saída: soluções, solução completa, inovador, inovação, tecnologia de ponta, última
geração, excelência, comprometimento, referência no mercado, líder de mercado, sob medida,
personalizado para você, potencializar, alavancar, transformar, jornada, robusto, escalável,
revolucionário, disruptivo, empoderar, elevar o seu negócio a outro patamar, experiência única,
atendimento diferenciado, know-how.

Também proibidas: "seu parceiro de confiança", "qualidade que você pode confiar", "fazemos além
do esperado", "a satisfação do cliente é a nossa prioridade", "com anos de experiência",
"profissionais altamente qualificados", "melhor custo-benefício", "venha nos conhecer".

Cada uma dessas é uma afirmação sem prova. Troque por um número, um nome ou uma data.

```
NÃO  Com anos de experiência, temos orgulho de entregar um serviço de qualidade.
SIM  Dezenove anos. 412 avaliações no Google. A mesma equipe em toda obra.
```

### Regra 3. Nenhum travessão na página

Zero. Nem no título, nem no card, nem no FAQ, nem na meta description. O traço longo é a marca
mais alta de que uma máquina escreveu a linha, e o comprador já lê assim.

Use ponto, vírgula, parênteses, ou parta a frase.

```
NÃO  Polimento, vitrificação e higienização interna — agendados no box.
SIM  Polimento, vitrificação e higienização interna. Agendados no box.

NÃO  Dezenove anos no mesmo bairro — a mesma equipe em toda obra.
SIM  Dezenove anos no mesmo bairro. A mesma equipe em toda obra.
```

Faça grep pelo caractere na marcação pronta antes de avaliar a caixa 5. Uma ocorrência reprova.

### Regra 4. Sem pilha de adjetivo, linhas curtas e contidas

Um adjetivo por substantivo, e só se ele merecer o lugar. Dois adjetivos seguidos é marca de IA.

```
NÃO  Um site lindo, moderno e totalmente responsivo, feito com tecnologia de ponta.
SIM  Um site que carrega em um segundo e fecha serviço pelo celular.
```

Tamanho de linha por posição:

| Posição | Limite |
|---|---|
| H1 | 12 palavras |
| Subtítulo | 20 palavras |
| Botão | 4 palavras, verbo primeiro |
| Título de seção | 8 palavras |
| Parágrafo de corpo | 3 frases |
| Corpo de card | 25 palavras |

Varie o tamanho das frases de propósito. Uma página inteira de frases de 18 palavras se lê como
escrita por máquina mesmo quando cada frase está boa.

Escreva "você" e "a gente" ou "nós". Nunca "nossos clientes" ou "o consumidor". Você está falando
com uma pessoa.

### Texto de botão

O botão diz o que acontece em seguida, nas palavras do comprador.

```
NÃO   Saiba mais.    Comece agora.    Enviar.    Fale conosco.
SIM   Chamar no WhatsApp.   Agendar terça.   Quero meu orçamento.   Mandar as fotos.
```

## Passo 5. Estados

Construa estes antes de considerar uma seção pronta. Eles são metade da caixa 8, nada vaza.

- Hover e foco em todo elemento interativo. O foco tem que ser visível pelo teclado.
- Estado vazio para qualquer lista que possa ficar vazia.
- Estado de carregando no botão do formulário, e ele tem que desabilitar no envio.
- Estado de erro em todo campo, com a mensagem ao lado do campo, não no topo.
- Estado de sucesso depois do envio, dizendo o que acontece em seguida e quando.

### O WhatsApp como ação de dinheiro

Na maioria dos nichos locais do Brasil, o botão principal é o WhatsApp. Ele tem uma vantagem que
formulário nenhum tem: não existe backend para quebrar, a conversa cai direto no celular do dono,
e o comprador já confia no canal.

```html
<a class="btn btn--primary"
   href="https://wa.me/5511987654321?text=Oi%2C%20vim%20pelo%20site%20e%20quero%20um%20or%C3%A7amento%20de%20vitrifica%C3%A7%C3%A3o."
   target="_blank" rel="noopener">
  Chamar no WhatsApp
</a>
```

Regras:

- O número vai em formato internacional, só dígitos, com o 55 na frente e o DDD. Sem `+`, sem
  parênteses, sem hífen. `wa.me/5511987654321`.
- A mensagem já escrita vai codificada em URL e diz de onde a pessoa veio. Isso resolve para o
  dono a pergunta "esse contato veio do site?", que é como o cliente decide se a mensalidade vale.
  Uma mensagem por seção também funciona, e aí você sabe qual seção converteu.
- Nada de biblioteca de widget flutuante de WhatsApp. É JavaScript de terceiro no caminho crítico
  para uma coisa que um `<a>` resolve.
- Teste o link no celular, não só no desktop. Número errado é o vazamento mais caro do build,
  porque a página parece funcionar perfeitamente.
- O número mora em `cliente.md` e em nenhum outro lugar.

### Nunca finja o envio

Uma mensagem de sucesso que aparece quando nada saiu do navegador é a pior coisa que você pode
publicar. O operador demonstra, parece funcionar, o cliente coloca num domínio real, e os leads
somem por um mês antes de alguém notar. Um formulário quebrado é consertado no primeiro dia. Um
formulário mentiroso não.

Então: nada de `setTimeout` fingindo, nada de `preventDefault` com confirmação falsa, nada de
endpoint de mentira atrás de um botão com cara de funcionando.

Se o endpoint real ainda não é conhecido, faça assim:

1. Deixe o `action` do formulário vazio e o botão de envio `disabled`, com uma linha embaixo
   dizendo `O formulário entra no ar quando o e-mail do cliente for conectado.`
2. Ponha o botão de WhatsApp no lugar do formulário como a ação de dinheiro que funciona, para a
   página continuar convertendo.
3. Coloque o endpoint no topo da lista de travas e diga que as caixas 8 e 9 estão ABERTAS.

A página nunca afirma que aconteceu algo que não aconteceu. Essa regra vale mais que o estado de
sucesso acima.

## O que não construir

- Carrossel no hero. Ninguém vê o slide dois.
- Pop-up ao carregar. Custa mais do que coleta num site de serviço local.
- Widget de chat que ninguém atende.
- Fundo animado no hero.
- Uma página de ícones onde deviam estar fotos.
- Um blog que ninguém vai escrever.

Próximo: `04-imagens.md`.
