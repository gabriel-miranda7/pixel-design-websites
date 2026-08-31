# Fase 7. A troca de cliente

Este é o motor de reuso. O primeiro site leva uma hora. O segundo leva quarenta minutos, porque
tudo que deixou o primeiro específico mora em um arquivo só.

Mais nada no build sabe o nome do cliente.

## A regra

Todo fato do negócio mora em `cliente.md` na raiz do projeto. Nome, cidade, nicho, telefone,
WhatsApp, horários, cores, fotos, links, tom, prova. Se um fato do negócio aparece em qualquer
outro lugar do código, isso é bug e vai te custar tempo em toda troca daqui para a frente.

Confira antes de considerar um build pronto:

```bash
# Da raiz do projeto. Toda ocorrência fora do cliente.md é bug.
grep -rn "Estética Acme" --exclude=cliente.md .
grep -rn "5541" --exclude=cliente.md .
grep -rn "Curitiba" --exclude=cliente.md .
```

Zero ocorrências é o alvo. Se o grep achar o nome do cliente em seis componentes, a troca vai
levar uma hora de novo.

## A troca, passo a passo

**1. Copie a pasta.**

```bash
cp -R sites/estetica-acme sites/encanador-boa-vista
cd sites/encanador-boa-vista
```

**2. Substitua o cliente.md.** Preencha para o novo negócio usando as sete perguntas de
`01-briefing-e-perguntas.md`. Não edite em cima do antigo. Comece de `templates/cliente.md` e
preencha do zero, senão o negócio antigo vaza para o site novo por um campo que ninguém releu.

**3. Consulte o novo nicho.** Leia a linha do novo nicho em `data/nichos.csv`. Os estilos
sugeridos, o resultado que o comprador quer, a armadilha, a prova a coletar e os sinais de
confiança mudam todos. Estética automotiva e encanador são os dois serviço local e não são a
mesma página.

**4. Ofereça três direções de novo.** O novo cliente escolhe. Não reaproveite o estilo do cliente
anterior porque ele já está montado. Duas barbearias da mesma rua com o mesmo site é como se
perde as duas.

**5. Aplique os tokens novos.** Troque a paleta e o par de fontes no bloco de tokens, de
`paletas.csv` e `fontes.csv`. Cinco valores e uma linha de import. Mais nada no CSS deveria
precisar de mudança, porque tudo referencia uma variável.

**6. Reordene as seções.** Pegue a `Ordem Das Seções` da nova linha de estilo. Seções são
componentes, então isso é reordenar, não reconstruir.

**7. Reescreva o texto.** Do zero, a partir do novo `Compra Este Resultado` e do novo
`cliente.md`. Nunca faça localizar e substituir no texto antigo. A página de um encanador com a
estrutura de frase de uma estética automotiva se lê exatamente tão errada quanto ela é.

**8. Esvazie a pasta de imagens e escreva um `imagens.md` novo.** Os dois, nessa ordem, e sem
atalho em nenhum.

```bash
# Da raiz do projeto novo. As fotos do cliente anterior não viajam.
rm -rf imagens && mkdir imagens
rm imagens.md
```

Depois escreva `imagens.md` do zero a partir de `templates/imagens.md`, com os prompts reescritos
para o novo negócio. Reescritos, não editados. O prompt é montado a partir do novo `Compra Este
Resultado`, da nova `Prova A Coletar` e da `Direção De Imagem` da nova linha de estilo, então a
oficina escura e a luz dura de uma estética automotiva não têm nada que fazer no manifesto de um
encanador. A lei do hero vale de novo do zero: o hero novo mostra o resultado novo, nunca o novo
prestador trabalhando.

A contagem de slots muda também. A ordem das seções mudou no passo 6, então o número de slots
mudou com ela. Reconte os elementos `figure.slot` e case a tabela com eles.

Confira antes de seguir:

```bash
ls imagens/          # vazia, ou só com arquivos gerados para ESTE cliente
grep -c "figure class=\"slot\"" index.html   # bate com a contagem de linhas do imagens.md
```

Uma única foto que sobrou do cliente anterior é a forma mais rápida de perder um contrato. É
também a coisa mais fácil do mundo de deixar passar, porque a página continua renderizando e
continua parecendo cheia. Apague a pasta. Não audite ela.

**9. Feche a caixa 8 de novo, nada vaza.** Title, meta description, imagem de Open Graph, favicon,
JSON-LD, destinatário do formulário, links de WhatsApp e telefone, propriedade de analytics. Tudo
isso lê de `cliente.md` se você construiu direito. Confirme mesmo assim.

**10. Avalie as nove caixas.** De folha em branco, no `checklist.md`. Uma troca não está pronta
porque renderizou.

## O que tem que mudar em toda troca

Nunca deixe um destes sobreviver do cliente anterior.

| Coisa | Onde |
|---|---|
| Nome do negócio, em todo lugar | `cliente.md`, title, rodapé, JSON-LD |
| Telefone, número de WhatsApp e os links `wa.me` e `tel:` | `cliente.md`, cabeçalho, barra fixa, rodapé |
| Endereço, horários, área atendida | `cliente.md`, rodapé, JSON-LD, mapa |
| Toda foto | `imagens/`, apagada e recriada vazia |
| Todo prompt de imagem | `imagens.md`, reescrito a partir das novas linhas de nicho e estilo |
| Todo texto alternativo | A marcação e o `imagens.md`, batendo entre si |
| Nome dos arquivos de slot | `imagens/NN-slot-assunto.webp`, renumerados para a nova ordem de seções |
| Toda avaliação e todo nome | Bloco de prova do `cliente.md` |
| Destinatário do formulário | Configuração de ambiente, não o código |
| Link de agendamento ou agenda | `cliente.md` |
| Propriedade de analytics | Configuração de ambiente |
| Favicon e imagem de Open Graph | `public/` |
| Número de registro do conselho, CNPJ, alvará | `cliente.md`, rodapé |

## O que pode ficar

- A biblioteca de componentes. Botões, cards, campos, casca das seções.
- O componente de slot. A marcação `figure.slot` e o CSS dela são estrutura, então ficam. As
  proporções, os nomes de arquivo, os textos alternativos e os prompts de dentro, não.
- As primitivas de layout e a escala de espaço.
- A lógica do formulário e a validação dela, incluindo as máscaras de telefone e CEP.
- A configuração de build, o setup de publicação e o padrão de redirect.
- A folha de avaliação das nove caixas.

Essa divisão é o ponto todo. Estrutura se reusa. Conteúdo nunca.

## Tempo

Um segundo build realista:

| Passo | Tempo |
|---|---|
| Briefing e `cliente.md` | 10 min |
| Consulta do nicho e três direções | 5 min |
| Tokens e ordem das seções | 5 min |
| Texto | 10 min |
| Slots e um `imagens.md` novo | 5 min |
| O que não se vê e publicação | 5 min |

Quarenta minutos para uma página que sai com todo slot colocado, dimensionado e com prompt.
Preencher os slots é a próxima hora do operador, ou o próximo dia do cliente, e acontece contra o
`imagens.md` em vez de contra uma página em branco. A lista de fotos continua saindo durante o
briefing, não na fase 4, porque foto de cliente é a única parte que ninguém consegue gerar.

## A armadilha

A tentação na terceira troca é parar de fazer as sete perguntas e parar de oferecer três direções,
porque você já sabe com o que se parece o site de um encanador. É aí que todo site começa a ficar
igual, o operador vira vendedor de template, e o preço cai.

Mantenha o portão. São dez minutos e é o que o cliente está de fato pagando.
