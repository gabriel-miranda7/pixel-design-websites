# Fase 5. Polimento

O build renderiza. Isso não é estar pronto. Esta fase é onde a página para de ter cara de feita
por IA.

## Passo 1. Avalie as nove caixas

Abra o `checklist.md` e avalie toda caixa, com honestidade, por escrito. Relate a nota com as
caixas abertas nomeadas. Não conserte nada até a avaliação inteira estar escrita, porque
consertar enquanto avalia faz você nunca enxergar o padrão.

## Passo 2. A passagem anti-IA

Procure isto, nesta ordem. Cada um é um sinal que o comprador lê como "uma máquina fez isto e
ninguém conferiu".

**Sinais de tipografia**
- Inter, ou uma pilha de sistema que caiu no Inter.
- Todo título do mesmo tamanho.
- Espaçamento entre letras intocado numa display de 64px. Tipo grande precisa de tracking mais
  fechado.
- Viúvas: uma palavra sozinha na última linha de um título. Conserte com espaço não separável.
- Uma acentuada que caiu para outra fonte. Procure por `ç`, `ã`, `õ`, `Ê` num título grande.

**Sinais de cor**
- Um degradê de roxo para azul em qualquer lugar.
- Degradê em texto.
- Seis ou mais cores no build.
- Texto cinza em 3:1 que pretendia parecer calmo.
- O mesmo azul que toda página de IA usa. Se o accent veio de um padrão e não de `paletas.csv`,
  troque.

**Sinais de layout**
- Três cards de recurso com um ícone, um título de duas palavras e uma frase. A seção mais comum
  construída por IA na internet inteira.
- Ícones onde deviam estar fotografias.
- Respiro perfeitamente igual em todo lugar, então nada agrupa e nada conduz.
- Uma seção chamada "Por que nos escolher" com três motivos genéricos.

**Sinais de texto**
- Qualquer palavra da lista proibida de `03-build.md`.
- Toda frase entre 15 e 25 palavras.
- Uma regra de três em todo título.
- Pilhas de adjetivo.

**Sinais de movimento**
- Fade ao rolar em toda seção.
- Números contando.
- Parallax.
- Um cursor customizado.

Conserte. Depois olhe de novo.

## Passo 3. A passagem de especificidade

Vá linha por linha e faça uma pergunta a cada frase: o concorrente da esquina poderia dizer isto
palavra por palavra? Se sim, é enchimento. Troque por um número, um nome, um lugar, uma data, ou
apague.

```
ANTES   Atendemos clientes de toda a região com compromisso com a qualidade.
DEPOIS  Água Verde, Portão e Novo Mundo. A mesma equipe desde 2011.
```

Conte quantos fatos concretos estão na página: números, nomes de lugar, datas, preços, pessoas
com nome. Uma home de serviço local deveria carregar pelo menos doze. Se ela carrega três, a
página não está pronta, está decorada.

## Passo 4. O teste de apertar os olhos

Borre a página até não conseguir ler palavras.

- A forma mais forte deveria ser a promessa.
- A segunda mais forte deveria ser o botão de dinheiro.
- Se o menu ou uma grade de cards ganhar, a hierarquia está errada.

Depois repita em 375px.

## Passo 5. O teste de ler em voz alta

Leia o hero e a primeira seção de prova em voz alta. Se você ficar sem ar, a frase é longa demais.
Se você sentir vergonha de dizer, a afirmação está inflada e o cliente vai sentir também.

## Passo 6. Contraste

Confira todo par de texto sobre fundo com uma ferramenta de contraste de verdade, não a olho.

- Texto de corpo: mínimo 4.5:1.
- Texto em 24px ou maior, ou 19px em negrito: mínimo 3:1.
- Texto sobre o accent usa o valor `Texto Sobre Accent` de `paletas.csv`. Não improvise.
- Texto sobre imagem precisa de um véu sólido, não de desfoque. Uma camada de `--ink` a 60 por
  cento é o padrão seguro.
- Anel de foco precisa de 3:1 contra o que está atrás dele.

## Passo 7. Corte

A última passagem é subtração. Ache:

- Uma seção que repete uma seção acima dela. Apague.
- Um parágrafo que explica algo que a foto já mostrou. Apague.
- Todo botão que não é a ação de dinheiro nem um passo real de navegação. Apague.
- Qualquer selo, pílula ou degradê que chegou sem decisão. Apague.

Uma página melhora perdendo coisas muito mais vezes do que ganhando.

## Passo 8. Reavalie

Rode o `checklist.md` de novo, de folha em branco. Relate a nota nova. Se uma caixa continuar
aberta, diga por quê e o que destrava.

Próximo: `06-celular-e-publicacao.md`.
