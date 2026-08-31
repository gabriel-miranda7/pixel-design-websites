# As nove caixas

A folha de avaliação. Rode antes de qualquer entrega, e rode de novo depois de uma troca de
cliente.

Toda caixa é cobrada por venda, não por beleza. Um site vale o que ele converte: o dono paga
por clientes, não por fonte. Cada caixa abaixo existe porque move um estranho para mais perto
de agendar, chamar no WhatsApp ou pagar. Bonito é decoração até converter.

Marque cada caixa como FECHADA ou ABERTA. Não existe crédito parcial e não existe média.
Relate as abertas pelo nome. "Sete de nove, caixas 5 e 8 abertas" é uma resposta de verdade.
"Ficou bom" não é.

## Caixa 1. Um objetivo

A página inteira empurra uma ação, e dá um motivo para tomar essa ação agora.

FECHADA quando:
- Uma ação de dinheiro, decidida antes do build: chamar no WhatsApp, ligar, agendar ou pedir
  orçamento. Toda seção aponta para ela.
- Uma frase no hero nomeia o comprador e o resultado.
- Existe um motivo honesto para agir agora, dito perto da ação: uma condição de temporada, as
  vagas deste mês, um preço de primeira visita. Só restrição real. Contador falso é uma mentira
  que o comprador sente, e ele abre a caixa.
- Trocar o nome do negócio quebraria o texto, porque o texto é específico.

ABERTA quando:
- Duas ações competem. Chamar E assinar E seguir é ninguém decidindo.
- O hero poderia ser de qualquer negócio do nicho.
- O texto abre com "atendimento de qualidade", "anos de experiência" ou "seu parceiro de
  confiança".
- Não existe motivo para agir esta semana em vez de nunca.

Teste: tampe a logo. Dá para dizer que negócio é esse, o que ele quer que você faça, e por que
agora? Se alguma resposta for não, a caixa 1 está aberta.

## Caixa 2. Tipografia que sinaliza dinheiro

Um par de verdade, dimensionado numa escala, legível no celular.

FECHADA quando:
- Display e corpo vêm de um par de `data/fontes.csv`, importado e aplicado.
- O corpo tem no mínimo 16px, de preferência 17px, com entrelinha 1.6 ou mais folgada.
- A escala de títulos usa `clamp`, então nada estoura em 375px nem fica minúsculo em 1440px.
- A medida de linha nas seções de texto fica entre 60 e 75 caracteres.
- **As acentuadas renderizam na fonte escolhida.** Escreva `Ação, coração, você, avaliação,
  José` num h1 e num parágrafo e confira se algum caractere caiu para a fonte de fallback. Se
  caiu, a fonte não tem latin-ext e o par sai.

ABERTA quando:
- Inter é a fonte do corpo.
- A fonte nunca foi importada e o navegador caiu no padrão do sistema.
- Todo título tem o mesmo tamanho, ou o h1 quebra em cinco linhas no celular.
- O texto está em 14px em algum lugar onde o comprador precisa ler uma frase.

Teste: abra a página em 375px e leia um parágrafo inteiro sem dar zoom.

## Caixa 3. Cor mínima

Cinco valores, um alto, aplicados do mesmo jeito toda vez. Menos cor se lê como caro, e caro
se lê como confiável.

FECHADA quando:
- Surface, Raised, Ink, Muted e Accent estão como variáveis CSS e são usados pelo nome.
- O accent aparece na ação de dinheiro e em no máximo um outro lugar decorativo. Anel de foco,
  estado de erro e link dentro de texto são funcionais e não contam.
- O texto de corpo contra o fundo dele passa de 4.5:1. Título grande passa de 3:1.
- O texto sobre o accent usa o valor `Texto Sobre Accent` de `data/paletas.csv`.

ABERTA quando:
- Existem seis ou mais cores, ou um degradê que ninguém decidiu colocar.
- Texto cinza sobre card cinza em 3:1 se chamando de discreto.
- O botão é um azul diferente do azul do link.
- Modo escuro foi adicionado sem checar um par de contraste sequer.

Teste: liste todo hex usado no build. Cinco valores da paleta, mais uma cor de erro se o
formulário precisar, e esse é o teto. Um sétimo hex abre a caixa 3.

Depois conte o accent. Faça grep por `var(--accent)` e diga o que cada ocorrência está fazendo.
Estrela, tag, marcador, selo e asterisco são decoração. Três ou mais ocorrências decorativas
abrem a caixa 3, e "eu avisei" não é motivo para fechar. O aviso é o achado.

## Caixa 4. O teste dos três segundos

Caia na página do zero. Quem você é, onde você está, e o botão, antes de qualquer rolagem.
O olho pousa onde está o dinheiro.

FECHADA quando:
- Três segundos acima da dobra respondem: que negócio, que lugar, que ação. Nome, cidade ou
  raio de atendimento, e o botão de dinheiro, todos visíveis antes da primeira rolagem.
- Apertando os olhos no hero, a promessa aparece primeiro e o botão em segundo.
- Os títulos de seção são visivelmente mais pesados que o corpo e mais leves que o h1.
- O espaço em branco agrupa o que é relacionado e separa o que não é.
- Só uma coisa por tela é alta.

ABERTA quando:
- Tudo está em negrito, então nada está.
- O menu é mais pesado que o título do hero.
- Cards, selos e pílulas competem na mesma linha.
- O respiro é igual em todo lugar, então nada agrupa.

Teste: borre a captura de tela até não conseguir ler as palavras. A forma que você ainda vê tem
que ser a promessa e o botão.

## Caixa 5. Imagem que vende o resultado

O carro depois, não o cara esfregando. Todo slot colocado e dimensionado desde o primeiro build.
Arquivos reais em todos eles antes de fechar.

Esta é a caixa que fica aberta por mais tempo, e a que mais é marcada como fechada porque a
página "parece pronta". Ela não fecha em placeholder. Ela fecha em arquivo.

FECHADA quando:
- `imagens.md` existe na raiz do projeto e toda linha diz `preenchido`.
- Nenhum placeholder sobrou na página. Nenhum.
- Toda imagem mostra este negócio, o trabalho dele, as pessoas dele ou o lugar dele, ou é uma
  imagem gerada que segue a lei do hero de `04-imagens.md`: o resultado que o comprador leva,
  nunca o prestador trabalhando.
- Pares de antes e depois são fotos reais, mesmo assunto, mesmo ângulo, mesma luz.
- Nenhum rosto gerado, nenhuma logo gerada, nenhum texto legível gerado em lugar nenhum.
- As imagens estão cortadas para o slot, não espremidas dentro dele.

ABERTA quando:
- Algum slot ainda é placeholder. Uma caixa hachurada no rodapé abre a caixa.
- `imagens.md` está faltando, ou a contagem de `Preenchidos` não bate com o que está na página.
- Não existe nenhum slot de imagem. Um site de serviço sem uma foto do trabalho é um template,
  não importa o que a tipografia e a cor estejam fazendo.
- Um aperto de mão de banco de imagem, uma reunião de equipe de banco de imagem ou um modelo
  sorrindo de jaleco está na página.
- Uma imagem gerada tem seis dedos, texto derretido ou uma logo que não diz nada.
- O hero é uma pessoa trabalhando em vez do resultado pronto.
- O hero é um par antes e depois, então nada na página pode ser preenchido sem o cliente. O slot
  01 diz FOTO DO CLIENTE no `imagens.md`. O hero é um quadro pronto só e ele é sempre `gerar`.
- Toda linha do `imagens.md` diz FOTO DO CLIENTE. O operador não consegue preencher nada hoje, e
  o site especulativo que ele manda para o prospecto é todo caixa hachurada.
- Um slot vazio renderiza como bloco chapado em vez de caixa hachurada com legenda. Carregue a
  página e tire uma captura da página inteira sem rolar antes. Todo slot vazio mostra a hachura
  e a legenda nessa captura, ou a caixa 5 está aberta. Um placeholder que só aparece depois que
  o leitor rola até ele é uma imagem quebrada para todo mundo que vê antes.
- A imagem do hero é um JPEG de 4MB direto do celular.

Teste: abra `imagens.md`, leia a contagem de `Preenchidos`, depois conte os elementos
`figure.slot` na marcação. Os dois números têm que bater, e os dois têm que ser a contagem
cheia. Depois diga a origem de cada imagem da página. Qualquer resposta "de um banco de imagem"
abre a caixa 5.

Diga em voz alta na entrega, com a contagem:

```
ABERTA 5 Imagens: 11 slots, 0 preenchidos. Prompts estão no imagens.md.
```

Isso é um build pronto com uma caixa aberta honesta, e é o que traz as fotos de volta em um dia.
"Imagens prontas" com um slot hachurado no hero é a versão que o cliente descobre na call.

## Caixa 6. Movimento que parece caro, não agitado

Zero ou um movimento intencional. Movimento quieto sinaliza dinheiro; movimento agitado sinaliza
template.

FECHADA quando:
- O orçamento de movimento da linha do estilo foi respeitado e nada extra entrou.
- Hover entre 120ms e 200ms. Revelação de seção, se houver, entre 200ms e 300ms.
- `prefers-reduced-motion` é respeitado.
- Nada se mexe no hero além de um vídeo que o cliente pagou.

ABERTA quando:
- Toda seção surge com fade ao rolar.
- Números contam subindo.
- Tem parallax.
- Existe um cursor customizado.

Teste: carregue a página e role uma vez. Conte as coisas que se mexem. Mais de uma abre a caixa 6.

## Caixa 7. Feito para o celular

Construído em 375px primeiro, porque é onde o comprador local pesquisa.

FECHADA quando:
- O layout foi desenhado em 375px e cresceu a partir dali.
- Alvos de toque com no mínimo 44px e a ação principal no alcance do polegar.
- Sem rolagem horizontal em 320px, 375px e 414px.
- O botão de WhatsApp é tocável e fixo, ou alcançável, num site de serviço local.
- Tabelas e cardápios refluem em vez de rolar para o lado.

ABERTA quando:
- O layout de desktop foi encolhido e o texto virou 11px.
- Alguma coisa empurra a página 20px além da viewport.
- O cabeçalho fixo come um terço da tela.
- Os campos do formulário são pequenos demais para tocar sem dar zoom.

Teste: 375px de largura, um polegar, marque o horário. Se precisou de duas mãos, a caixa 7 está
aberta.

## Caixa 8. Nada vaza

Rápido, achável no Google, e todo lead cai numa lista. A parte que ninguém vê até quebrar, e a
parte pela qual o dono está de fato pagando.

FECHADA quando:
- Title e meta description escritos para este negócio, não deixados como do template.
- Favicon existe e não é o padrão do framework.
- A imagem de Open Graph renderiza quando o link é colado no WhatsApp. Teste colando de verdade:
  é por lá que o link circula no Brasil.
- Toda imagem tem texto alternativo de verdade.
- O formulário envia mesmo, e todo pedido cai numa lista que o cliente consegue ler: uma tabela
  no banco, uma planilha, uma caixa de entrada que alguém abre, ou um número de WhatsApp que
  toca. Lead que dispara no vazio é vazamento, e vazamento é a única coisa que esta caixa existe
  para impedir.
- Todo link de WhatsApp abre uma conversa com o número certo e com a mensagem já escrita.
- Maior imagem abaixo de 300KB. Fontes com preload. Página interativa em menos de 2.5 segundos
  no 4G.
- Página 404 existe e leva para a home.
- Telefone, endereço e horários no rodapé batem com o `cliente.md` exatamente.
- Se o formulário coleta dado pessoal, existe aviso de privacidade e finalidade declarada. LGPD
  vale para o site do seu cliente também.

ABERTA quando:
- O title ainda diz o nome do framework.
- O formulário posta para lugar nenhum e ninguém testou.
- O Google não enxerga o nome do negócio, a cidade nem o serviço em lugar nenhum da marcação.
- A página pesa 6MB.

Teste: envie o formulário você mesmo e confirme que a mensagem chegou. Toda vez.

## Caixa 9. Um comprador

A página pede dinheiro, uma mensagem ou um agendamento, e o caminho funciona de ponta a ponta.

FECHADA quando:
- Em toda altura de tela existe uma ação de dinheiro visível ou a uma rolagem de distância.
- A ação combina com o nicho: WhatsApp para a maioria dos serviços locais, ligação para urgência
  de madrugada, agendamento para clínica e salão, formulário para orçamento, assinatura para
  marca de conteúdo.
- O caminho funciona: clicar, preencher, enviar, confirmar, e o cliente ser avisado.
- A seção de dinheiro se repete no fim da página.
- Os valores estão declarados, pelo menos como faixa. Preço escondido não é mistério, é atrito.
  A exceção é onde o conselho de classe proíbe divulgar preço. Nesse caso a página diz o que
  acontece na primeira consulta, e isso vale como o mesmo compromisso.

ABERTA quando:
- O único caminho de contato é um e-mail no rodapé.
- O botão diz "Saiba mais" e leva para uma página com outro "Saiba mais".
- O link de agendamento está quebrado, ou aponta para a agenda da agência em vez da do cliente.
- Ninguém testou um envio real.
- O formulário mostra mensagem de sucesso sem enviar nada. Isso não é caixa aberta, é defeito.
  Arranque a confirmação falsa antes de entregar a página para qualquer pessoa.
- Um botão ou link visível aponta para `#` e não faz nada.

Teste: seja o comprador. Comece no topo da página e tente dar dinheiro para o negócio. Se você
travar ou se entediar, a caixa 9 está aberta. Depois abra a aba de rede, envie o formulário e
olhe a requisição sair. Sem requisição não tem comprador, não importa o que a página tenha te
respondido.

## Como relatar

Relate assim:

```
Nove caixas: 7 fechadas, 2 abertas.
ABERTA 5 Imagens: 11 slots, 0 preenchidos. Prompts no imagens.md. Os slots 04 a 09 são os pares
de antes e depois e precisam das fotos do cliente, não de geradas.
ABERTA 8 Invisível: o formulário de orçamento não posta para lugar nenhum. Travado no e-mail do
cliente.
```

Nomeie o que está aberto, por quê, e o que destrava. Nunca arredonde para cima.

Um build que sai com todo slot colocado, dimensionado e com prompt, e relata a caixa 5 aberta,
está fazendo o trabalho dele. Um build que relata sete de nove quando a nota honesta é três é
pior que um build ruim, porque ninguém volta para consertar um build que foi chamado de pronto.
