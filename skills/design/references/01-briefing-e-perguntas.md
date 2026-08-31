# Fase 1. Briefing e perguntas

O portão. Nenhum build acontece antes de este arquivo estar pronto e o operador ter respondido.

A maioria dos sites ruins de cliente não é falha de design. É falha de briefing. O operador
chutou, construiu por seis horas, e o cliente disse "não é isso que a gente é". Fazer sete
perguntas antes custa dez minutos e evita a refação.

## A regra

Faça as perguntas. Espere respostas de verdade. Preencha `cliente.md`. Depois ofereça três
direções. Qualquer coisa antes disso é opinião sua, e ninguém está pagando pela sua opinião
ainda.

Se o operador disser "faz qualquer coisa", entregue as sete perguntas como uma lista que ele
responde em dois minutos. Resposta curta ganha de chute. Se ele insistir que não quer responder
nada, isso é um pedido de modo rápido: vá para `00-modo-rapido.md` em vez de forçar a entrevista.

## O briefing por escrito

As sete perguntas não precisam ser respondidas numa conversa. Um `briefing.md` na raiz do projeto
responde as mesmas coisas de forma assíncrona, e é o formato normal quando o cliente é uma empresa:
quem passa o material raramente é quem aprova, e as respostas chegam por e-mail e por call.

O modelo está em `templates/briefing.md`. Três coisas para saber sobre ele:

1. **Ele é a entrada, o `cliente.md` é a saída.** O briefing é escrito por gente, aceita campo
   vazio e texto desorganizado. O `cliente.md` é escrito por você, e é dele que o build lê.
   Divergindo os dois, o `cliente.md` vence, porque é ele que a troca de cliente da fase 7 lê.
2. **Leia o `Anexo bruto` no fim dele.** É onde o operador cola o e-mail, a transcrição da call ou
   o texto da proposta. Metade dos fatos que ninguém preencheu no campo certo está ali.
3. **A existência do arquivo liga o modo rápido.** Se você achou um `briefing.md`, avise em uma
   linha e vá para `00-modo-rapido.md`. Não faça as sete perguntas por cima de um documento que
   já as respondeu.

Campo do briefing em branco não trava o build. Ele vira dedução, quando a linha do nicho permite
deduzir, ou vira falta declarada, quando é fato verificável.

## As sete perguntas

Faça nesta ordem. Cada uma muda o build.

**1. O que este negócio vende de verdade, nas palavras do cliente dele?**

Não é a lista de serviços. É o resultado. Um telhadista vende casa seca. Um dentista vende uma
consulta que não dói. Consulte o nicho em `data/nichos.csv` e leia a coluna `Compra Este
Resultado` de volta para ele como ponto de partida. Pergunte se está certo.

Complemento: o que o cliente fala quando manda mensagem? Essas palavras vão para o hero.

**2. Quem é o comprador, e onde ele está?**

Cidade e bairros, não "todo mundo". Dono do imóvel ou inquilino, empresa ou pessoa física,
comparador de preço ou indicação. Uma página para um serviço de R$ 200 e uma para um de R$
20.000 são páginas diferentes.

**3. Qual é a única ação que você quer que o visitante tome?**

Uma. Chamar no WhatsApp, ligar, agendar, pedir orçamento, comprar, assinar. Se ele citar três,
faça ranquear, e a primeira vira a ação de dinheiro em toda tela.

**4. Que prova você já tem hoje?**

Avaliações e quantas. Anos de mercado. Registro no conselho, CNPJ, garantia por escrito. Fotos
de trabalho pronto. Resultados com nome. Qualquer coisa que já existe ganha de qualquer coisa
que precisaria ser inventada.

Anote o que falta. Isso vira a lista de fotos da fase 4.

**5. O que você tem de foto e de marca?**

Logo existente, cores, fotos, perfil no Google Meu Negócio com imagens, feed do Instagram.
Peça os arquivos agora, não na fase 4. Se não tiver nada, diga isso com todas as letras e
planeje a sessão de fotos.

**6. Quais três sites você gosta, e qual você odeia?**

O odiado é mais útil que os outros três. Ele te diz a direção a evitar, e normalmente é a
direção que o operador teria escolhido por instinto.

**7. O que precisa estar na página e você esqueceria de me contar?**

Horários. Raio de atendimento. Formas de pagamento e se parcela. Política de sinal. Número de
registro que o conselho exige. Uma segunda unidade. Se atende convênio. Esta pergunta pega a
coisa que só se descobre depois de publicar.

## Duas perguntas a mais para página de anúncio

Se o formato for `pagina-de-anuncio`, acrescente:

**8. O que o anúncio diz, palavra por palavra?**

O H1 repete o gancho do anúncio exatamente. Não é paráfrase, não é melhoria. Casar a mensagem
é a maior parte da taxa de conversão.

**9. O que acontece depois que a pessoa envia?**

Quem recebe o lead, em quanto tempo responde, e o que a página de obrigado diz. Um lead que
ninguém responde em dois dias é uma página desperdiçada.

## Duas perguntas a mais para nicho com conselho de classe

Se o nicho for odontologia, medicina, estética, veterinária, advocacia, contabilidade,
engenharia ou corretagem de imóveis:

**10. Qual é o seu número de registro, e quem é o responsável técnico?**

CRO, CRM, CRMV, CREA, CRECI, OAB, CRC. O número vai no rodapé de toda página, porque o
comprador confere e o conselho exige.

**11. O que o seu conselho proíbe anunciar?**

Antes e depois, promessa de resultado, preço, sorteio e depoimento têm regra diferente em cada
conselho, e a regra muda. Peça por escrito o que o cliente entende que pode publicar, registre
a resposta em `cliente.md`, e leia a coluna `Cuidado` do nicho em `nichos.csv`. Quando houver
divergência, fica de fora da página.

## Preenchendo o cliente.md

Copie `templates/cliente.md` para a raiz do projeto. Preencha todo campo. Regras:

- Nada de chute. Se um fato for desconhecido, escreva `DESCONHECIDO` e coloque na lista de
  travas.
- Telefone, endereço e horários entram exatamente como o cliente escreve, e depois são
  conferidos uma vez contra o perfil dele no Google Meu Negócio.
- Cores entram como hex. Se o cliente mandar a logo e nenhum hex, tire a cor da logo com
  conta-gotas e confirme.
- A lista `nunca_dizer` é tão útil quanto a `vende`. Preencha.

`cliente.md` passa a ser o único lugar onde fatos do negócio moram pelo resto do build. É isso
que faz a troca da fase 7 levar minutos.

## Travas

Mantenha uma lista curta do que você está esperando. Relate ela em toda atualização de
andamento. Um build que para em silêncio nos 80 por cento porque ninguém cobrou um telefone é
a forma mais comum de o primeiro site levar três semanas.

Formato:

```
Travado em: fotos reais de dois trabalhos prontos, o número do CREA, o link da agenda.
Consigo construir sem: mais nada.
```

## Depois pare

Briefing feito. Vá para `02-escolha-do-estilo.md`. Não abra o editor de código ainda.
