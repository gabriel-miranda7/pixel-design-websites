# Pixel Design: Sites que Vendem

Um plugin de Claude Code para construir páginas pelas quais alguém paga.

Três formatos só: site de negócio local, página de marca de conteúdo e página de anúncio. Ele traz
16 direções de estilo com paletas e pares de fontes reais, uma lista de nove caixas cobrada por
venda e não por beleza, um conjunto de leis anti-padrão, e uma troca de cliente que reconstrói o
site inteiro para o próximo negócio a partir de um arquivo só.

Ninguém paga por fonte. O dono paga por clientes. Toda caixa, lei e consulta aqui existe para
produzir uma página que converte: um objetivo, um motivo para agir agora, e um caminho de contato
em que todo lead cai numa lista que o dono consegue ler.

## Instalar

```
/plugin marketplace add gabriel-miranda7/pixel-design-websites
/plugin install pixel-design-websites@pixel-design-websites
```

Se o resumo da instalação mandar rodar `/reload-plugins`, rode.

Depois use assim:

```
/pixel-design-websites:design
```

Ou só descreva o serviço. "Monta um site pra uma estética automotiva em Curitiba" já aciona.

### Instalação manual, sem marketplace

Se você preferir não usar o marketplace, copie só a skill:

```bash
git clone https://github.com/gabriel-miranda7/pixel-design-websites.git
mkdir -p ~/.claude/skills
cp -R pixel-design-websites/skills/design ~/.claude/skills/pixel-design
```

Aí é só pedir para o Claude "usa a skill pixel-design" no começo da conversa. A diferença é que a
instalação manual não atualiza sozinha e não traz o comando `/design`.

## Modo rápido

Quando você não quer responder nada:

```
/pixel-design-websites:design --rapido barbearia no Batel, Curitiba, WhatsApp (41) 99999-0142
```

Ele lê a linha do nicho e deduz o que dá para deduzir: estilo, paleta, fontes, ordem das seções,
ação de dinheiro, tom e ângulo do texto. Escolhe uma direção em vez de oferecer três, constrói, e
no fim entrega três blocos: **o que deduzi**, **o que não inventei** e **as nove caixas**. Você
corrige uma linha e ele regera só a parte afetada.

O que ele nunca faz, e é o que separa isso de um gerador de mentira:

- **Fato verificável não é deduzido.** Telefone, CNPJ, registro de conselho, endereço, horários,
  preço, número de avaliações, anos de mercado, depoimento e garantia só entram vindos do cliente.
  Faltando, o elemento sai da página e vira pendência declarada. Nunca um número plausível, porque
  esse é o tipo de coisa que o cliente descobre na frente de um comprador.
- **Ele pergunta uma vez, no máximo três coisas**, e só as que travam: nome do negócio, cidade e
  WhatsApp. Vindas do briefing, ele não pergunta nada.
- **Nicho com conselho de classe roda no modo padrão**, mesmo com `--rapido`. Odontologia,
  medicina, estética, veterinária e advocacia exigem confirmação por escrito do que o conselho
  permite, e nenhuma dedução substitui isso.

As nove caixas, os slots de imagem, o `imagens.md` e todas as leis continuam valendo iguais. O
modo rápido corta a entrevista, não o padrão.

## Briefing por escrito

Quando o cliente é uma empresa, o material chega por e-mail e por call, não numa conversa. Copie
`skills/design/templates/briefing.md` para a raiz do projeto como `briefing.md`, cole o que você
tem, e rode o comando: **a existência do arquivo já liga o modo rápido.**

O template cobre o que um cliente institucional traz de diferente: quem aprova a página (que quase
nunca é quem passou o briefing), manual de marca e cores obrigatórias, o que o jurídico proíbe
dizer, material que já existe, restrições de domínio e prazo. E tem uma seção `Anexo bruto` no fim
onde você cola o e-mail ou a transcrição sem organizar, porque metade dos fatos que ninguém
preencheu no campo certo está ali.

Preencha só o que tiver. Campo vazio não trava: vira dedução quando a linha do nicho permite, ou
falta declarada quando é fato verificável.

`briefing.md` é a entrada, escrita por gente. `cliente.md` é a saída, escrita pela skill, e é dele
que o build lê. Divergindo os dois, o `cliente.md` vence.

## O que ele faz

Sete fases, em ordem, cada uma com o próprio arquivo de referência que o modelo lê sob demanda.

| Fase | O que acontece |
|---|---|
| 0. Modo rápido | Só quando ligado. Deduz da linha do nicho e substitui as fases 1 e 2 |
| 1. Briefing | Sete perguntas ao operador, depois o `cliente.md` é preenchido |
| 2. Escolha do estilo | Três direções com nome, hex e fontes de verdade, depois uma parada dura |
| 3. Build | Tokens, ordem das seções vinda da linha do estilo, texto escrito pelas leis |
| 4. Imagens | Todo slot colocado e dimensionado, `imagens.md` escrito com um prompt de verdade por slot |
| 5. Polimento | Nove caixas avaliadas, depois a passagem que tira toda marca de IA |
| 6. Celular e publicação | Passagem em 375px, o que não se vê, publicação, entrega |
| 7. Troca de cliente | O mesmo build rodando para o próximo negócio em quarenta minutos |

## O que faz ele ser diferente

A maioria dos plugins de design é um banco de dados genérico. Este é estreito de propósito, e
carrega regras que um banco de dados não carrega.

**Curado para três formatos, não para tudo.** 16 direções de estilo em vez de 84. Cada uma está
amarrada a nichos reais: estética automotiva, dentista, academia, empreiteiro, salão, restaurante,
contador, corretor. O `data/nichos.csv` mapeia 55 nichos para os estilos que servem, o resultado
que o comprador de fato quer, o que nunca vender para ele, a prova a coletar e a armadilha daquele
nicho.

**Ele carrega as leis.**

- Venda o resultado, nunca a ferramenta. Um telhadista vende casa seca, não marca de telha.
- O portão do briefing se atravessa com resposta, não com chute. Sete perguntas na conversa ou
  num `briefing.md`, três direções, parada dura. No modo rápido as perguntas vão para o fim.
- Inter é proibida como fonte de corpo. É o padrão de toda página feita por IA.
- Cinco cores, uma alta. Surface, Raised, Ink, Muted, Accent. Sem sexta.
- Todo slot de imagem entra na marcação, dimensionado, nomeado e com prompt. Nunca banco de imagem.
- O hero mostra o resultado que o comprador leva, nunca o prestador trabalhando.
- Apague as palavras de IA e veja o que sobra. Se não sobra nada, a afirmação era vazia.
- Um objetivo por página, e um motivo honesto para agir agora. Contador falso é proibido.
- Todo lead cai numa lista que o dono consegue ler. Lead que vaza é reembolso.
- No Brasil, a ação de dinheiro padrão é o WhatsApp.
- Conselho de classe manda mais que a página.

**O sistema de placeholder de imagem.** A página sai com todo slot de imagem já no lugar, na
proporção final, com o texto alternativo que a foto real vai precisar e um caminho dentro de
`imagens/`. O estado vazio é um slot neutro e medido, nunca um ícone de imagem quebrada e nunca
uma foto de banco de imagem. Junto, o build escreve o `imagens.md`: uma linha por slot com o nome
do arquivo, o tamanho em pixels, a proporção, onde aparece, o texto alternativo e o prompt exato.
Cole um prompt no fal.ai, no Higgsfield ou no ChatGPT, salve o arquivo com o nome indicado,
recarregue. A página está pronta e nada se mexeu. A caixa 5 fica aberta, dita em voz alta, com uma
contagem, até todo placeholder ter um arquivo real atrás.

**As nove caixas.** Um objetivo, tipografia que sinaliza dinheiro, cor mínima, o teste dos três
segundos, imagem que vende o resultado, movimento que parece caro, feito para o celular, nada
vaza, e a caixa nove, um comprador. A caixa nove é a que toda ferramenta de design esquece. Uma
página sem jeito de chamar, agendar ou pagar é peça de portfólio. O plugin avalia o build contra
as nove e relata quais estão abertas, pelo nome, sem arredondar para cima.

**A troca de cliente.** Todo fato do negócio mora no `cliente.md` na raiz do projeto. Nome, cidade,
nicho, cores, fotos, links, tom, prova. Troque esse arquivo, consulte o novo nicho, aplique a nova
paleta, e o site inteiro se regenera para o próximo negócio. Primeiro site em uma hora. Segundo em
quarenta minutos.

## Feito para o Brasil

O plugin inteiro assume que o comprador é brasileiro e que quem paga a conta é um negócio daqui.

- **Os 55 nichos são os daqui.** Encanador, eletricista, portão automático, dedetização,
  esmalteria, buffet, correspondente bancário, despachante, e a agência de automação e agentes de
  IA, que é o negócio de quem está usando esta skill.
- **As faixas de preço estão em reais**, calibradas para o que um freelancer ou uma agência pequena
  cobra no Brasil, de montagem e de mensalidade.
- **WhatsApp é a ação de dinheiro padrão** (lei 12). Barra fixa no celular, links `wa.me` com a
  mensagem já escrita para o dono saber de onde veio o contato, e a checagem de número errado, que
  é o vazamento mais caro do build porque a página parece funcionar perfeitamente. Ligar continua
  sendo o padrão nos nichos de madrugada: chaveiro, guincho, desentupidora.
- **Os sinais de confiança são os daqui.** CNPJ, registro do conselho (CRO, CRM, CRMV, CREA,
  CRECI, OAB, CRC, CREF, CREFITO), alvará da vigilância sanitária, ART, garantia por escrito,
  avaliações no Google, Pix e parcelamento no cartão.
- **Conselho de classe é lei** (lei 13). Odontologia, medicina, estética e advocacia têm regra de
  publicidade que proíbe ou restringe antes e depois, promessa de resultado e divulgação de preço.
  A coluna `Cuidado` desses nichos diz isso, e o fluxo obriga a confirmar a norma vigente com o
  cliente por escrito antes de publicar. A advocacia é o caso mais duro: o provimento da OAB
  proíbe preço, garantia de resultado, depoimento de cliente e captação de clientela.
- **LGPD está na caixa 8.** Formulário que coleta dado pessoal precisa dizer para que serve e quem
  é o responsável, com link para a política.
- **Detalhes de idioma e de plataforma.** `lang="pt-BR"`, teste das acentuadas contra a fonte
  escolhida (fonte sem latin-ext quebra `ç`, `ã` e `õ` em silêncio), palavras longas do português
  estourando caixa em 320px, e a prévia do Open Graph testada colando o link **no WhatsApp**, que é
  por onde o link circula aqui.
- **O prompt de imagem é escrito em inglês**, porque os modelos rendem mais assim, mas com a
  instrução de nomear o contexto brasileiro na cena. Sem isso o modelo entrega subúrbio americano
  com caixa de correio na calçada e o comprador daqui percebe na hora. O texto do site continua em
  português.

## Estrutura

```
pixel-design-websites/
├── LICENSE
├── README.md
├── .claude-plugin/
│   ├── marketplace.json
│   └── plugin.json
├── commands/
│   └── design.md
└── skills/
    └── design/
        ├── SKILL.md
        ├── checklist.md              as nove caixas, com os critérios de avaliação
        ├── data/
        │   ├── estilos.csv           16 direções de estilo
        │   ├── paletas.csv           16 paletas, 5 valores hex cada
        │   ├── fontes.csv            17 pares com linha de import e escala
        │   └── nichos.csv            55 nichos mapeados para estilos e resultados
        ├── references/
        │   ├── 00-modo-rapido.md
        │   ├── 01-briefing-e-perguntas.md
        │   ├── 02-escolha-do-estilo.md
        │   ├── 03-build.md
        │   ├── 04-imagens.md
        │   ├── 05-polimento.md
        │   ├── 06-celular-e-publicacao.md
        │   └── 07-troca-de-cliente.md
        └── templates/
            ├── briefing.md           o que o cliente te passou, entrada do modo rápido
            ├── cliente.md            todo fato do negócio, a troca lê daqui
            └── imagens.md            o manifesto de imagem, um prompt por slot
```

## Os dados

Quatro arquivos CSV. Leia a linha do nicho primeiro, depois faça a junção.

- `nichos.csv` `Estilos Sugeridos` bate com `estilos.csv` `Estilo`
- `estilos.csv` `ID Paleta` bate com `paletas.csv` `ID Paleta`
- `estilos.csv` `ID Fontes` bate com `fontes.csv` `ID Fontes`

Um nome de nicho te dá a especificação inteira em três consultas. Toda fonte é uma Google Font de
verdade com uma linha de import que funciona. Toda paleta foi conferida em contraste, e a cor do
texto que vai sobre o accent está guardada ao lado.

## Conferir uma mudança

A partir desta pasta:

```bash
claude plugin validate .
claude --plugin-dir .
```

Mexeu nos CSVs? Confira as junções antes de commitar: todo estilo citado em `nichos.csv` tem que
existir em `estilos.csv`, e todo `ID Paleta` e `ID Fontes` tem que resolver. Uma linha órfã não
quebra nada em silêncio, ela faz o modelo inventar um hex.

## Licença

MIT. Veja o arquivo `LICENSE`.
