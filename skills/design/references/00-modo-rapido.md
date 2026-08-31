# Modo rápido

O caminho de um comando só. O operador descreve o negócio, ou solta um `briefing.md` na pasta, e
a página sai sem entrevista.

Isto não é uma versão fraca do fluxo. É o mesmo fluxo com as perguntas em outro lugar.

## Quando entrar neste modo

Qualquer um destes:

- O operador pediu: `--rapido`, "modo rápido", "sem perguntas", "já manda", "não me pergunta nada".
- Existe um `briefing.md` na raiz do projeto. Nesse caso avise em uma linha que vai no modo rápido
  e siga. Não pergunte se pode.
- O operador respondeu a primeira pergunta com impaciência ("faz do teu jeito", "tanto faz").

Fora desses casos, o padrão continua sendo o fluxo normal da fase 1.

## A troca que este modo faz

O portão da fase 1 existe por um motivo só: construir em cima de chute causa refação. O modo
rápido não remove o portão, ele muda quando a pergunta é feita.

| | Modo padrão | Modo rápido |
|---|---|---|
| Quando pergunta | Antes de construir, sete perguntas | Depois de construir, só o que não se deduz |
| O que a resposta custa | Destrava o build | Vira uma correção pontual no `cliente.md` |
| Direções de estilo | Três, e uma parada dura | Uma, escolhida e justificada em uma linha |
| Nove caixas | Avaliadas | Avaliadas igual, sem desconto |
| Leis | Valem | Valem, sem exceção |

Perguntar no fim funciona porque tudo que foi deduzido mora no `cliente.md`. Trocar uma dedução é
editar uma linha e regerar a parte afetada, não recomeçar.

O que este modo economiza é a entrevista. Não é o rigor.

## Passo 1. Junte o que existe

Nesta ordem:

1. **`briefing.md` na raiz do projeto**, se existir. É a fonte mais forte. Modelo em
   `templates/briefing.md`. Ele é tolerante de propósito: campo vazio não trava, e a seção
   `Anexo bruto` no fim dele pode ter e-mail colado, transcrição de call ou texto de proposta.
   Leia o anexo bruto também, é onde costuma estar o fato que ninguém preencheu no campo certo.
2. **O que o operador escreveu no comando.** "Site pra uma barbearia no Batel, Curitiba" já traz
   nicho, cidade e bairro.
3. **A linha do nicho em `data/nichos.csv`.** É daqui que sai quase toda dedução.
4. **Site antigo, Instagram ou Google Meu Negócio**, se o briefing der o link e você tiver como
   ler. Telefone, endereço e horários vindos de lá são fato, não dedução, mas registre a fonte no
   `cliente.md` para o operador conferir.

## Passo 2. Deduza o que é dedutível

Estes campos você preenche sozinho, sem perguntar. A coluna da direita é de onde cada um sai.

| Campo do `cliente.md` | De onde | 
|---|---|
| `estilo`, `id_paleta`, `id_fontes` | Primeiro nome de `Estilos Sugeridos` da linha do nicho |
| Ordem das seções | `Ordem Das Seções` da linha do estilo |
| `acao_de_dinheiro` e `rotulo_acao` | Lei 12, WhatsApp, salvo nicho de madrugada (chaveiro, guincho, desentupidora), onde é ligar |
| `frase` e a seção Vende | `Compra Este Resultado` da linha do nicho, escrito para este negócio |
| Seção Nunca dizer | `Nunca Venda Isto` da linha do nicho |
| Seção Comprador | `Compra Este Resultado` mais a cidade |
| Seção Tom | O briefing, se ele disser; senão o `Ângulo Do Texto` da linha do estilo |
| Nomes dos serviços | O briefing; senão os serviços típicos do nicho, marcados `A CONFIRMAR` |
| Prompts de imagem | A receita da fase 4, normal |
| `formato` | `Formato` da linha do nicho |

Dedução é escolha de direção com base em dado que está no repositório. É por isso que ela é
segura: ela sai de `nichos.csv` e de `estilos.csv`, não da sua imaginação.

## Passo 3. O que nunca se deduz

Regra dura, e ela é o que separa este modo de um gerador de mentira:

**Fato que o comprador consegue conferir não se deduz.** Se a pessoa pode ligar no número, abrir o
CNPJ, contar as avaliações no Google ou chegar no endereço e descobrir que é falso, aquilo não
entra na página sem vir do cliente.

Nunca deduza, nunca invente, nunca preencha com exemplo plausível:

- Nome do negócio, telefone, WhatsApp, e-mail, link de agendamento
- Endereço, CEP, bairros atendidos, horários
- CNPJ, registro de conselho, alvará, ART, responsável técnico
- Preço, faixa de preço, condições de pagamento, condições de sinal
- Número de avaliações, nota, anos de mercado
- Nome de cliente, depoimento, resultado com número, logo de cliente
- Tempo de garantia

Um número de avaliações inventado é a mesma família da mensagem de sucesso falsa da lei 9: a
página afirma algo que não aconteceu. A diferença é que este o cliente descobre na frente de um
comprador.

### O que fazer com o fato que falta

Não invente e não deixe um `[preencher]` visível na página. Tire o elemento e anote a pendência.

| Falta | O que a página faz |
|---|---|
| Avaliações e nota | A faixa de prova sai com os itens que sobraram. Sem faixa de prova se não sobrar nada |
| Anos de mercado | O item sai da faixa. Não vira "anos de experiência", que é frase proibida |
| Horários | O bloco de horário sai do rodapé, e a página não afirma que atende 24h |
| Preço | `exibicao_de_preco: nenhum`, e o texto diz que o orçamento sai na hora pelo WhatsApp, que é verdade |
| Depoimento | A seção de avaliações sai inteira. Depoimento inventado é o pior item desta lista |
| CNPJ e registro | Saem do rodapé. Em nicho que exige registro por lei, isso vira bloqueio, não pendência |

Seção que sai vira linha na lista de pendências do passo 6. O operador devolve o dado e ela volta.

## Passo 4. Pergunte uma vez só, e só o que trava

Três fatos, sem os quais não existe página nenhuma:

1. O nome do negócio.
2. A cidade, e os bairros se houver.
3. O número de WhatsApp, ou o telefone nos nichos de madrugada.

Se os três vierem do briefing ou do comando, **não pergunte nada** e vá construir.

Se faltar algum, peça os que faltam **numa mensagem só**, em uma linha cada, e diga que o resto
você resolve. Nunca transforme isso nas sete perguntas disfarçadas.

```
Falta só isto para eu subir a página:
1. Nome do negócio como ele escreve.
2. WhatsApp com DDD.
O resto eu deduzo e te mostro no fim para você corrigir.
```

Enquanto espera, você pode construir tokens, seções e slots com um marcador interno. O que não
pode é publicar ou entregar com esses três em branco.

## Passo 5. Escolha uma direção e diga por quê

Sem as três direções. Pegue o primeiro estilo de `Estilos Sugeridos` da linha do nicho e escreva
uma linha:

```
Estilo Confiança Local, paleta P11, fontes F11. É o primeiro sugerido para hidráulica e é o
padrão de serviço chamado com urgência. Trocar agora custa um minuto. Depois das imagens, custa
refazer.
```

Se o briefing disser alguma coisa que contraria o primeiro da lista (um manual de marca, um site
que o cliente odeia, um público que não bate), use o segundo da lista e diga que foi por isso.

A janela de troca barata é real e é a mesma da fase 2: até as imagens entrarem, mudar de direção é
trocar cinco hex e uma linha de import.

## Passo 6. Declare tudo que você deduziu

Este bloco é o que faz o modo rápido ser honesto. Ele sai no fim da entrega, sempre, mesmo quando
tudo deu certo.

```
MODO RÁPIDO. 12 fatos vieram do briefing, 7 foram deduzidos.

DEDUZI. Corrija qualquer uma e eu refaço só a parte afetada:
 1. Estilo Confiança Local, primeiro sugerido para o nicho.
 2. Ação de dinheiro no WhatsApp, por lei 12.
 3. Ordem das seções da linha do estilo, com a área atendida antes das dúvidas.
 4. Tom curto e sem empurrar serviço, do Ângulo Do Texto do estilo.
 5. Três serviços com os nomes típicos do nicho, marcados A CONFIRMAR no cliente.md.

NÃO INVENTEI, então saiu da página:
 - Avaliações e nota. A faixa de prova ficou com dois itens em vez de quatro.
 - Horários. O rodapé está sem o bloco de horário.
 - Depoimentos. A seção de avaliações não existe nesta versão.

NOVE CAIXAS: 6 fechadas, 3 abertas.
 ABERTA 5 Imagens: 9 slots, 0 preenchidos. Prompts no imagens.md.
 ABERTA 8 Nada vaza: o formulário não tem destino. O WhatsApp está carregando a conversão.
 ABERTA 9 Comprador: sem preço na página até o cliente passar a faixa.
```

Três blocos, sempre nesta ordem: o que deduzi, o que não inventei, como estão as caixas. O
operador lê em vinte segundos e responde com uma correção, não com uma entrevista.

## Onde o modo rápido não entra

**Nicho com conselho de classe roda no modo padrão, sempre.** Odontologia, medicina, estética,
veterinária e advocacia. A lei 13 exige confirmação por escrito do que o conselho permite, e isso
é a única coisa nesta skill que nenhuma dedução resolve: o risco não é uma página feia, é uma
representação contra o cliente.

Nesses nichos, mesmo com `--rapido`, você para e faz as duas perguntas do fim de
`01-briefing-e-perguntas.md`. Diga por que está parando em uma linha:

```
Este é um nicho com conselho de classe. Preciso de duas respostas antes de escrever a primeira
linha de texto, porque antes e depois, promessa de resultado e preço têm restrição:
1. Número de registro e responsável técnico.
2. O que o conselho dele proíbe anunciar, confirmado por escrito.
```

O resto do modo rápido continua valendo. É só este portão que não cai.

## O que o modo rápido não afrouxa

- As nove caixas são avaliadas igual, e a nota é relatada com as abertas nomeadas.
- Todo slot de imagem entra na marcação, dimensionado e com prompt, como na fase 3.
- `imagens.md` é escrito.
- Nada de foto de banco de imagem, nada de rosto gerado, nada de antes e depois gerado.
- O formulário não finge que enviou.
- Nenhum travessão, nenhuma palavra da lista proibida.
- `cliente.md` continua sendo o único lugar onde fato do negócio mora, senão a troca de cliente da
  fase 7 quebra.

Rápido é sobre quantas perguntas o operador responde. Não é sobre o que sai na página.

## Depois

Vá para `03-build.md` e construa normalmente. As fases 4, 5 e 6 não mudam.

Se o operador devolver correções no bloco do passo 6, aplique no `cliente.md` primeiro e regere só
o que depende daquele campo. Trocar o estilo mexe em tokens, ordem das seções e prompts de imagem.
Trocar um telefone mexe em uma linha.
