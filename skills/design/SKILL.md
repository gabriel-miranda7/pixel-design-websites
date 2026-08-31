---
name: design
description: Projeta e constrói sites para negócios locais, marcas de conteúdo e páginas de anúncio. Use quando pedirem para projetar ou construir um site, uma landing page, uma home ou uma página de marca. Use quando pedirem para escolher uma direção de estilo, uma paleta de cores ou um par de fontes para um negócio real. Use quando pedirem para revisar, avaliar ou consertar uma página contra um padrão de qualidade. Use quando pedirem para reconstruir um site existente para outro negócio a partir de um arquivo cliente.md. Traz 16 direções de estilo, a lista das nove caixas e as leis anti-padrão. Adaptado ao mercado brasileiro.
license: MIT. Termos completos no LICENSE.
---

# Pixel Design

Um sistema de design para páginas pelas quais alguém paga. Três formatos só: site de
negócio local, página de marca de conteúdo e página de anúncio. Tudo aqui existe para
fazer o segundo site sair mais rápido que o primeiro.

## Quem é quem

Três palavras aparecem o tempo todo e não são sinônimos.

- **Operador**: quem está tocando o build. Você, o freelancer, o dono da agência.
- **Cliente**: o negócio que paga pelo site. A barbearia, a clínica, o encanador.
- **Comprador**: a pessoa que cai na página e vira cliente do seu cliente.

Quando este documento diz "venda o resultado", o resultado é o que o **comprador** leva.
Quando diz "todo lead cai numa lista", a lista é a do **cliente**.

## Quando usar

Toda vez que a entrega for uma página que um estranho vai julgar em três segundos.
Construir um site novo, reconstruir um velho, escolher uma direção, consertar uma página
com cara de feita por IA, ou avaliar um build antes de mandar para o cliente.

## Quando não usar

Backend, schema de banco, API, script, ferramenta interna que ninguém vende. Se a tarefa
não muda como alguma coisa aparece, se lê ou é clicada, esta skill não acrescenta nada.

## As nove caixas

Este é o padrão, e ele é cobrado por venda, não por beleza. Ninguém paga por fonte. O dono
paga por uma coisa: mais clientes. Um build está pronto quando as nove estão fechadas.
Avalie com honestidade e diga em voz alta quais caixas estão abertas. Os critérios completos
estão em `checklist.md`.

| # | Caixa | Fechada é assim | Aberta é assim |
|---|---|---|---|
| 1 | Um objetivo | Uma ação de dinheiro que a página inteira empurra, mais um motivo honesto para agir agora | Ações competindo, texto genérico, nenhum motivo para agir esta semana |
| 2 | Tipografia que sinaliza dinheiro | Um par de verdade, dimensionado numa escala, legível em 375px | Fonte padrão do sistema, um tamanho só, Inter no corpo |
| 3 | Cor mínima | Cinco valores, um deles alto, na ação de dinheiro | Seis ou mais cores, sopa de degradê, acentos aleatórios |
| 4 | O teste dos três segundos | Quem, onde e o botão, antes de qualquer rolagem | Tudo com o mesmo peso, nada conduz |
| 5 | Imagem que vende o resultado | O resultado que o comprador leva, um arquivo real em cada slot | Um placeholder ainda na página, ou o prestador trabalhando |
| 6 | Movimento que parece caro, não agitado | Zero ou um movimento intencional, abaixo de 250ms | Revelação em toda seção, contador, parallax |
| 7 | Feito para o celular | Construído em 375px primeiro, o polegar alcança toda ação | Desktop encolhido, alvos minúsculos, rolagem lateral |
| 8 | Nada vaza | Rápido, achável no Google, todo lead cai numa lista | Formulário quebrado, lead sumindo no vazio, hero de 4MB |
| 9 | Um comprador | Uma ação de dinheiro por tela, e ela funciona | Página bonita sem jeito de pagar, chamar ou agendar |

A caixa nove é a que toda ferramenta de design esquece. Página sem comprador é peça de
portfólio.

## As leis

Não são preferências. Quebrou uma, o build é reprovado.

1. **Venda o resultado, nunca a ferramenta.** Um telhadista vende casa seca. Uma academia
   vende o corpo em doze semanas. Ninguém compra a marca da telha nem a lista de aparelhos.
   `nichos.csv` traz o resultado de cada nicho na coluna `Compra Este Resultado` e a
   armadilha em `Nunca Venda Isto`.
2. **O portão do briefing se atravessa com resposta, não com chute.** As sete perguntas de
   `references/01-briefing-e-perguntas.md` podem ser respondidas na conversa ou por escrito, num
   `briefing.md` na raiz do projeto. No modo padrão você pergunta, depois oferece exatamente três
   direções de estilo e para, e não constrói até o operador escolher. No modo rápido
   (`references/00-modo-rapido.md`) você deduz o que a linha do nicho permite deduzir, escolhe uma
   direção só, e leva para o fim as perguntas que sobraram. O que não muda nos dois: chute não
   vira fato, e fato verificável não vira dedução.
3. **Inter é proibida como fonte de corpo.** Os padrões do sistema, sem definir, também. Inter
   é o que toda página feita por IA usa por padrão e o comprador já lê isso como falso. Escolha
   um par de `fontes.csv`. Se o manual de marca do cliente exigir Inter, diga isso em voz alta
   na entrega e combine com uma display que não seja Inter.
   A única exceção é o F17, o par assinatura: Inter carrega a página e Instrument Serif itálico
   carrega a ênfase, três ou quatro palavras do título na serifada e no accent, em nenhum outro
   lugar. Com o F17 a ênfase serifada é obrigatória. Inter sem ela continua sendo o padrão proibido.
4. **Cinco cores, uma alta.** Surface, Raised, Ink, Muted, Accent. É todo o sistema. Um accent
   só, usado na ação de dinheiro e em quase mais nada.
   O operador pode trocar o accent por causa da marca do negócio mantendo os outros quatro
   valores da linha da paleta. Registre a troca em `cliente.md` e nunca a apresente como um
   valor do `paletas.csv`.
5. **Todo slot de imagem entra na marcação, dimensionado, nomeado e com prompt.** A página nunca
   sai com zero fotografias e nenhum lugar para uma. Cada slot trava a proporção final, carrega
   o texto alternativo que a foto real vai precisar, aponta para um caminho dentro de `imagens/`
   e mostra um placeholder neutro que se lê como espaço reservado em vez de imagem quebrada.
   Esse placeholder é pintado por CSS no primeiro quadro, nunca amarrado a uma requisição que
   falhou, porque todo slot abaixo da dobra é lazy e a requisição dele ainda não aconteceu. O
   build escreve `imagens.md` na raiz do projeto com o prompt exato de cada slot, para o operador
   colar no fal.ai, no Higgsfield ou no ChatGPT e acabar. Nunca foto de banco de imagem, nem para
   demonstração. Marcação em `references/03-build.md`, prompts em `references/04-imagens.md`.
6. **O hero mostra o resultado que o comprador leva, nunca o prestador trabalhando.** O hero de
   uma estética automotiva é o carro pronto, não alguém polindo. O de um corretor é o imóvel que
   vendeu. O de uma academia é a sala com alunos de verdade, não um professor posando. Isto é lei.
   O hero é UM quadro pronto carregando um prompt de geração. Nunca um par antes e depois. Antes
   e depois é prova, mora na galeria, e é sempre foto real do cliente, então um hero montado
   como par é um hero que ninguém consegue preencher. Teste em todo build: pelo menos o hero e
   uma imagem de seção precisam ser preenchíveis hoje, pelo operador, sem nenhuma foto do cliente.
   Uma página em que todo slot diz FOTO DO CLIENTE é uma página de caixas vazias no dia em que
   ela é mandada para um prospecto, que é justamente o dia em que ela tem que vender.
   O operador pode derrubar a lei do hero por causa de uma direção de marca, registrando em
   `cliente.md`. Quando houver uma pessoa em quadro de propósito, ela aparece de costas e nenhum
   rosto é renderizado.
7. **A caixa 5 fica aberta até arquivos reais substituírem todo placeholder**, e o build diz isso
   em voz alta com uma contagem. Foto real ganha de gerada. Gerada ganha de slot vazio. Banco de
   imagem perde para as três.
   Só para demonstração especulativa, e só com instrução explícita do operador, linhas FOTO DO
   CLIENTE podem receber substitutas geradas, marcadas trocar-antes-de-publicar no `imagens.md`.
   Um antes e depois substituto é montado a partir de um quadro só, pelo endpoint de edição, para
   as duas metades serem o mesmo carro. Substitutas nunca vão para um site no ar, e a caixa 5
   continua aberta enquanto alguma existir.
8. **Apague as palavras de IA e veja o que sobra.** Escreva o texto, tire toda pilha de adjetivo
   e toda palavra de enchimento, e leia o que restou. Se não restou nada, a afirmação era vazia.
   Nenhum travessão na página, nunca. Faça um grep pelo caractere antes de avaliar. Regras de
   texto em `references/03-build.md`.
9. **A página nunca finge que enviou.** Nada de envio simulado, nada de mensagem de sucesso quando
   nada saiu do navegador, nada de botão com cara de funcionando atrás de um endpoint de mentira.
   Se ainda não existe destino de verdade, desabilite o botão, diga isso na página, e deixe o
   WhatsApp carregar a ação de dinheiro. Procedimento em `references/03-build.md`.
10. **Um objetivo por página, e um motivo honesto para agir agora.** Decida a ação de dinheiro
    antes de escrever a primeira seção: chamar no WhatsApp, ligar, agendar ou pedir orçamento.
    Toda seção aponta para ela. Depois dê ao comprador um motivo verdadeiro para se mexer esta
    semana: uma condição de temporada, as vagas deste mês, um preço de primeira visita. Só
    restrição real. Contador falso e escassez inventada são proibidos; sempre existe uma
    restrição de verdade, ache e diga qual é.
11. **Todo lead cai numa lista.** O formulário não é decoração, é a coisa pela qual o dono está
    pagando. Ligue ele em algo que o cliente consiga ler: uma tabela no banco, uma planilha, uma
    caixa de entrada que alguém abre, um número de WhatsApp que toca. Teste com um envio real
    antes de entregar, toda vez. Lead que vaza é reembolso marcado.
12. **No Brasil, a ação de dinheiro padrão é o WhatsApp.** Ligação é a exceção, não a regra: para
    a maioria dos nichos locais daqui o comprador manda mensagem e espera resposta em minutos.
    O botão vai com `https://wa.me/55DDDNUMERO?text=` e uma mensagem já escrita que identifique
    de onde a pessoa veio. O telefone continua na página para quem prefere ligar, e a barra fixa
    do celular carrega uma ação só. Detalhes em `references/06-celular-e-publicacao.md`.
13. **Conselho de classe manda mais que a página.** Odontologia, medicina, estética e advocacia
    têm regra de publicidade no Brasil, e ela é mais restritiva que o instinto de marketing:
    antes e depois, promessa de resultado, preço e sorteio caem em proibição ou restrição
    dependendo do conselho. Antes de publicar página desses nichos, leia a coluna `Cuidado` do
    nicho em `nichos.csv`, confirme a norma vigente com o cliente por escrito, e registre em
    `cliente.md` o que ficou de fora e por quê. Uma página que dá processo no cliente não é um
    site bom, por mais que converta.

## Os dados

Quatro arquivos CSV moram em `data/`, ao lado deste arquivo. Leia com a ferramenta Read, ou pelo
shell:

```bash
cat "$CLAUDE_PLUGIN_ROOT/skills/design/data/nichos.csv"
cat "$CLAUDE_PLUGIN_ROOT/skills/design/data/estilos.csv"
cat "$CLAUDE_PLUGIN_ROOT/skills/design/data/paletas.csv"
cat "$CLAUDE_PLUGIN_ROOT/skills/design/data/fontes.csv"
```

Se `$CLAUDE_PLUGIN_ROOT` estiver vazia, os arquivos estão na pasta `data/` ao lado deste
SKILL.md. Use esse caminho absoluto. Nunca chute um valor que está no arquivo.

| Arquivo | Linhas | O que responde |
|---|---|---|
| `nichos.csv` | 55 | Para este nicho: quais estilos servem, o que o comprador realmente compra, o que nunca vender, a prova a coletar, a faixa de preço em reais, os sinais de confiança e a armadilha. Cobre os três formatos: 43 de serviço local, 8 de marca de conteúdo, 4 de página de anúncio |
| `estilos.csv` | 16 | A direção de estilo: clima, ordem das seções, raio, orçamento de movimento, direção de imagem, ângulo do texto, para o que não serve |
| `paletas.csv` | 16 | Os cinco valores hex com seus papéis, a cor do texto que vai sobre o accent, e a regra de uso |
| `fontes.csv` | 17 | Par de display e corpo, pesos, a linha de import do Google Fonts, as variáveis CSS, a escala de tipos, a armadilha |

Como eles se ligam:

- `nichos.csv` → os nomes em `Estilos Sugeridos` batem com a coluna `Estilo` de `estilos.csv`.
- `estilos.csv` → `ID Paleta` bate com `ID Paleta` em `paletas.csv`.
- `estilos.csv` → `ID Fontes` bate com `ID Fontes` em `fontes.csv`.

Ou seja, um nome de nicho te dá a especificação inteira em três consultas. Leia a linha do nicho
primeiro, sempre.

## O fluxo

Sete fases. Cada uma tem um arquivo de referência. Leia o arquivo da fase em que você está, não
todos de uma vez.

| Fase | Leia isto | Você sai com |
|---|---|---|
| 0. Modo rápido | `references/00-modo-rapido.md` | Só quando o modo rápido está ligado. Ele substitui as fases 1 e 2 |
| 1. Briefing | `references/01-briefing-e-perguntas.md` | Um `cliente.md` preenchido e as sete perguntas respondidas |
| 2. Escolha do estilo | `references/02-escolha-do-estilo.md` | Três direções oferecidas, uma escolhida pelo operador |
| 3. Build | `references/03-build.md` | Tokens, seções na ordem, slots de imagem, texto real |
| 4. Imagens | `references/04-imagens.md` | `imagens.md` escrito, um prompt por slot, arquivos reais onde existirem |
| 5. Polimento | `references/05-polimento.md` | Nove caixas avaliadas, as abertas fechadas |
| 6. Celular e publicação | `references/06-celular-e-publicacao.md` | Passagem em 375px, o que não se vê, URL no ar |
| 7. Troca de cliente | `references/07-troca-de-cliente.md` | O mesmo build rodando para o próximo negócio |

Não pule a fase 2. Construir antes de o operador escolher uma direção é como um site é refeito
três vezes de graça. A exceção é o modo rápido, que não pula a escolha: ele a faz por você, diz em
uma linha por quê, e avisa que trocar agora é barato.

## Modo rápido

O caminho de um comando só, para quando o operador não quer responder nada. Leia
`references/00-modo-rapido.md` inteiro antes de usar.

Entre neste modo quando o operador pedir (`--rapido`, "modo rápido", "sem perguntas", "já manda"),
quando ele responder a primeira pergunta com impaciência, ou quando existir um `briefing.md` na
raiz do projeto. Nesse último caso, avise em uma linha que vai no modo rápido e siga.

O que ele faz: lê o `briefing.md` e a linha do nicho, deduz estilo, paleta, fontes, ordem das
seções, ação de dinheiro, tom e ângulo do texto, escolhe uma direção só, constrói, e no fim declara
em três blocos o que deduziu, o que não inventou, e como estão as nove caixas.

Três coisas que ele não abre mão, e que fazem o modo ser seguro:

1. **Fato verificável nunca é deduzido.** Telefone, WhatsApp, CNPJ, registro de conselho, endereço,
   horários, preço, número de avaliações, anos de mercado, depoimento e garantia só entram vindos
   do cliente. Faltando, o elemento sai da página e vira pendência. Nunca um número plausível.
2. **Ele pergunta uma vez, no máximo três coisas**, e só as que travam: nome do negócio, cidade e
   WhatsApp. Vindas do briefing, ele não pergunta nada.
3. **Nicho com conselho de classe roda no modo padrão**, mesmo com `--rapido`. A lei 13 pede
   confirmação por escrito, e nenhuma dedução substitui isso.

O modo rápido corta a entrevista, não o padrão. As nove caixas, os slots de imagem, o `imagens.md`
e todas as leis continuam valendo iguais.

## Começando um projeto

1. Copie `templates/cliente.md` para a raiz do projeto como `cliente.md`. Se o operador já tiver o
   material do cliente por escrito, `templates/briefing.md` é onde ele cola isso, e a existência de
   um `briefing.md` liga o modo rápido.
2. Faça as sete perguntas da fase 1 e preencha, ou leia o `briefing.md` e preencha a partir dele.
   Não deixe nada como chute. Se um fato for desconhecido, escreva `DESCONHECIDO` e peça antes do
   build.
3. Consulte a linha do nicho em `nichos.csv`.
4. Ofereça três direções com nomes, paletas e fontes. Pare e espere.
5. Construa. `cliente.md` é o único lugar onde fatos do negócio moram. Nenhum nome, telefone,
   cidade ou cor fica cravado em outro lugar.
6. Crie `imagens/` na raiz do projeto e escreva `imagens.md` ao lado de `cliente.md`, a partir de
   `templates/imagens.md`, com uma linha e um prompt pronto por slot da página.

## Se o dado não tiver correspondência

A consulta acerta ou não acerta. Diga qual dos dois.

1. Tente de novo com um nome de nicho mais largo. "Banho e tosa em domicílio" não está em
   `nichos.csv`, mas o formato é o mesmo de "Limpeza residencial": visita recorrente no endereço
   do comprador.
2. Se ainda assim errar, pegue a linha mais próxima por formato, não por indústria, e diga em voz
   alta qual linha você pegou emprestada e por quê.
3. Se nada chegar perto, projete pelas leis e pelas nove caixas, e diga com todas as letras que
   nenhuma linha bateu. Nunca apresente paleta ou fonte inventada como se tivesse vindo do dado.

Um hex chutado que parece dado é pior que uma lacuna assumida.

## A troca de cliente

Este é o motor de reuso e o motivo de o segundo site levar quarenta minutos em vez de uma hora.
Todo fato do negócio mora em `cliente.md` na raiz do projeto. Mais nada no build sabe o nome do
cliente.

Para reconstruir o site inteiro para o próximo negócio:

1. Copie a pasta do projeto pronto.
2. Substitua `cliente.md` pelo novo negócio.
3. Rode a troca: leia o novo `cliente.md`, consulte o novo nicho em `nichos.csv`, aplique a nova
   paleta e as novas fontes, regenere o texto e a ordem das seções, esvazie `imagens/` e escreva
   um `imagens.md` novo com os prompts reescritos para o novo negócio.
4. Avalie as nove caixas de novo. Uma troca não está pronta porque renderizou.

O procedimento completo, incluindo o que tem que mudar e o que não pode mudar, está em
`references/07-troca-de-cliente.md`.

## Antes de entregar

Avalie as nove caixas do `checklist.md` e relate a nota com honestidade. Nomeie toda caixa aberta.
Um build com três caixas abertas entregue como pronto é como um cliente para de pagar a
mensalidade.

A caixa 5 leva contagem, não adjetivo. "11 slots, 0 preenchidos, prompts no imagens.md" é o
relatório. "Imagens prontas" com um placeholder no hero não é.
