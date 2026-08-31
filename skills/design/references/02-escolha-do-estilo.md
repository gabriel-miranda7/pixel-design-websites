# Fase 2. Escolha do estilo

Três direções, com nome e valores reais. O operador escolhe uma. Depois você constrói.

## Por que três

Uma opção é uma imposição. Cinco opções é uma pesquisa. Três é uma decisão que o cliente toma
em um minuto, e é o que faz a direção ser dele, que é o que evita a refação depois.

## A consulta

Três leituras, nesta ordem. Nunca pule a linha do nicho.

1. Leia `data/nichos.csv`. Ache a linha do nicho do cliente. Pegue `Estilos Sugeridos`,
   `Compra Este Resultado`, `Nunca Venda Isto`, `Prova A Coletar`, `Sinais Locais` e `Cuidado`.
2. Leia `data/estilos.csv`. Puxe as linhas dos estilos sugeridos mais um forasteiro deliberado
   que sirva ao formato. Esse forasteiro é o que faz três parecerem uma escolha de verdade.
3. Leia `data/paletas.csv` e `data/fontes.csv` usando o `ID Paleta` e o `ID Fontes` de cada
   linha de estilo. Copie os valores hex e a linha de import exatamente.

Se o nicho não estiver em `nichos.csv`, case por formato em vez de por indústria. Banho e tosa
em domicílio se comporta como limpeza residencial: recorrente, no endereço do comprador,
contratado por confiança. Diga qual linha você pegou emprestada e por quê.

## Qual formato

| Formato | Use quando | Páginas |
|---|---|---|
| `servico-local` | Um negócio atende uma região e é chamado, agendado ou orçado | 1 a 5 |
| `marca-de-conteudo` | Uma pessoa ou publicação quer assinante, espectador ou leitor | 1 a 2 |
| `pagina-de-anuncio` | Um anúncio aponta para uma oferta e mais nada | 1, sem menu |

Uma página de anúncio também pode pegar emprestado o estilo do nicho. Pegue a paleta e as fontes
do nicho, depois use a ordem de seções de `Resposta Direta` e tire o menu. Isso mantém o anúncio,
a página e o eventual site com cara do mesmo negócio.

## Como apresentar as três

Cada direção ganha um nome, uma frase, a paleta, o par de fontes e para o que ela não serve.
Mantenha tudo em menos de uma página. Mostre as amostras como hex, e se conseguir renderizar,
mostre como blocos.

Modelo:

```
DIREÇÃO A. Obra Pesada
Pesado e direto. Feito para quem quer ver a equipe e a máquina.

Paleta (Pátio Âmbar)   Surface #F4F1EC   Raised #E5E0D6   Ink #14161A
                       Muted #5E6269     Accent #F2A20C
Tipografia             Archivo Black sobre Archivo
Movimento              Só hover. Nada anima na rolagem.
Não serve para         Qualquer coisa vendida por suavidade ou calma.

DIREÇÃO B. ...
DIREÇÃO C. ...
```

Depois uma linha: "Escolha A, B ou C, ou me diga o que está errado que eu ajusto uma delas."

## No modo rápido, uma direção só

Se o modo rápido está ligado (`00-modo-rapido.md`), esta fase encolhe para três linhas: pegue o
primeiro estilo de `Estilos Sugeridos` da linha do nicho, escreva por que ele, e siga.

```
Estilo Confiança Local, paleta P11, fontes F11. É o primeiro sugerido para hidráulica e é o
padrão de serviço chamado com urgência. Trocar agora custa um minuto. Depois das imagens, custa
refazer.
```

Use o segundo da lista, dizendo que foi por isso, quando o briefing contrariar o primeiro: um
manual de marca que não combina, um site que o cliente odeia naquela direção, um público que não
bate.

A parada dura não some, ela vira um aviso. A janela de troca barata é a mesma: até as imagens
entrarem, mudar de direção é trocar cinco hex e uma linha de import.

## Depois pare

No modo padrão, esta é uma parada dura. Não construa nenhuma das três "só para mostrar". Não
construa um híbrido. Espere a escolha.

Se o operador não escolher nada e pedir para você decidir, escolha o primeiro estilo sugerido da
linha do nicho, diga por quê em uma frase, e avise que dá para trocar na fase 5, antes de entrar
imagem. Depois das imagens, trocar de direção custa uma reconstrução.

## Depois da escolha

Escreva a escolha em `cliente.md`, na chave `estilo`:

```
estilo: Obra Pesada
id_paleta: P01
id_fontes: F01
```

Essas três linhas são o que a troca de cliente da fase 7 lê. Nada depois disso deve descobrir o
estilo de outro jeito.

## A checagem anti-padrão

Antes de ir para o build, confirme as quatro:

- A fonte de corpo não é Inter e não é uma pilha de sistema sem definir.
- Exatamente cinco cores estão definidas, uma delas alta.
- A ordem das seções veio da linha do estilo, não do costume.
- O orçamento de movimento da linha do estilo está anotado.

Se alguma dessas não for verdade, a direção ainda não foi escolhida.

Próximo: `03-build.md`.
