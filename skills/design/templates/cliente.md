# cliente.md

Copie este arquivo para a raiz do projeto como `cliente.md`. Ele é o único lugar onde fatos do
negócio moram. Preencha todo campo. Onde um fato for desconhecido, escreva `DESCONHECIDO` e
coloque na lista de travas.

Tudo abaixo do bloco de metadados é lido pelo build. Nada no código deve conter o nome do
negócio, o telefone, a cidade ou as cores da marca. Só este arquivo.

```yaml
---
# Identidade
nome: DESCONHECIDO             # razão social ou nome fantasia, escrito como eles escrevem
nome_curto: DESCONHECIDO       # como as pessoas chamam, usado no menu e no rodapé
nicho: DESCONHECIDO            # tem que bater com um Nicho de data/nichos.csv, ou o mais próximo
formato: servico-local         # servico-local | marca-de-conteudo | pagina-de-anuncio
frase: DESCONHECIDO            # o resultado, nas palavras do comprador, 12 palavras ou menos

# Lugar
cidade: DESCONHECIDO
uf: DESCONHECIDO               # sigla do estado
pais: Brasil
endereco: DESCONHECIDO         # rua, número, bairro, ou NENHUM se não recebe ninguém
cep: DESCONHECIDO
area_atendida: DESCONHECIDO    # bairros ou um raio, do jeito que o comprador diria
fuso: America/Sao_Paulo

# Contato
whatsapp: DESCONHECIDO         # como aparece na página, ex.: (41) 99999-0142
whatsapp_link: DESCONHECIDO    # só dígitos com 55 e DDD, ex.: 5541999990142
whatsapp_mensagem: DESCONHECIDO # a mensagem já escrita no link, ex.: Oi, vim pelo site e quero um orçamento
telefone: DESCONHECIDO         # fixo, se tiver, ou NENHUM
telefone_tel: DESCONHECIDO     # E.164 para o link tel:, ex.: +554133330142
email: DESCONHECIDO            # para onde o formulário envia, o endereço do cliente e não o nosso
link_agendamento: DESCONHECIDO # a agenda dele, não a da agência
link_maps: DESCONHECIDO
horarios: DESCONHECIDO         # ex.: Seg a Sex 8h às 18h, Sáb 8h às 12h, Dom fechado
horario_emergencia: NENHUM     # plantão 24h se o nicho tiver

# Dinheiro
acao_de_dinheiro: DESCONHECIDO       # whatsapp | ligar | agendar | orcamento | pedido | assinar | aplicar
rotulo_acao: DESCONHECIDO            # o texto do botão, verbo primeiro, máximo 4 palavras
exibicao_de_preco: DESCONHECIDO      # faixa | a partir de | exato | nenhum, e os números se houver
formas_de_pagamento: DESCONHECIDO    # Pix, cartão, parcelamento, boleto
condicoes_sinal: NENHUM

# Estilo, preenchido na fase 2 depois da escolha do operador
estilo: DESCONHECIDO           # um nome de Estilo de data/estilos.csv
id_paleta: DESCONHECIDO        # P01 a P16
id_fontes: DESCONHECIDO        # F01 a F17
cores_da_marca: NENHUM         # hex de marca existentes, se houver
logo: NENHUM                   # caminho do arquivo da logo, ou NENHUM

# Sinais de confiança, da coluna Sinais Locais deste nicho
cnpj: DESCONHECIDO
registro_conselho: NENHUM      # CRO, CRM, CRMV, CREA, CRECI, OAB, CRC, CREF, com o número
responsavel_tecnico: NENHUM    # nome e registro, onde o conselho exige
alvara: NENHUM                 # vigilância sanitária, corpo de bombeiros, prefeitura
garantia: DESCONHECIDO         # o que é garantido e por quanto tempo, por escrito
anos_de_mercado: DESCONHECIDO
qtd_avaliacoes: DESCONHECIDO
fonte_avaliacoes: DESCONHECIDO # Google, Facebook, Instagram

# Links
site_antigo: NENHUM            # o site que está sendo substituído, para os redirects
google_meu_negocio: DESCONHECIDO
instagram: NENHUM
facebook: NENHUM

# Conselho de classe, preenchido na fase 1 quando o nicho tiver
publicidade_restricoes: NENHUM # o que o conselho proíbe anunciar, confirmado por escrito pelo cliente
publicidade_ficou_de_fora: NENHUM # o que deixamos de fora por causa disso, e por quê
---
```

## Vende

O resultado que o comprador está de fato pagando, em uma frase, nas palavras dele. Comece pela
coluna `Compra Este Resultado` deste nicho em `data/nichos.csv`, depois torne específico para
este negócio.

> DESCONHECIDO

## Nunca dizer

Palavras e afirmações que estão erradas para este negócio. Comece pela coluna `Nunca Venda Isto`
do nicho, depois acrescente o que o dono odeia. Esta lista sustenta tanto quanto a de cima.

- DESCONHECIDO

## Comprador

Quem são, onde moram, e com o que estão preocupados quando caem na página. Duas ou três frases.
Sem persona, sem nome inventado.

> DESCONHECIDO

## Serviços

De três a seis. Cada um com um nome que o comprador usaria, uma linha de descrição, e um preço ou
faixa. Se o preço realmente não for possível, escreva `só sob orçamento` e diga por quê.

| Serviço | O que ele resolve | Preço |
|---|---|---|
| DESCONHECIDO | DESCONHECIDO | DESCONHECIDO |

## Prova

Tudo que é real e já existe. Avaliações entram na íntegra, com o primeiro nome e o bairro quando o
cliente permitir. Nunca corrija a gramática de uma avaliação.

- Avaliações: DESCONHECIDO
- Anos: DESCONHECIDO
- Resultados com nome: DESCONHECIDO
- Certificações e registros: DESCONHECIDO
- Clientes reconhecíveis: DESCONHECIDO

## Fotos

O que o cliente já tem, e o que ele ainda deve. A lista completa de slots, com tamanhos e prompts,
mora em `imagens.md` na raiz do projeto, escrito a partir de `templates/imagens.md`. Esta seção é
só a pergunta da origem: quais fotos existem como reais, e quais slots vão ser gerados.

Foto real sempre ganha, e alguns slots só podem ser reais. Rosto, par de antes e depois, e a logo
nunca são gerados.

| Slot | Existe foto real | Quem deve |
|---|---|---|
| Hero | DESCONHECIDO | cliente ou gerar |
| Retrato do dono | DESCONHECIDO | cliente, sempre |
| Trabalho 1 antes e depois | DESCONHECIDO | cliente, sempre |
| A sala, a loja ou o carro | DESCONHECIDO | cliente ou gerar |
| Logo e favicon | DESCONHECIDO | cliente, sempre |

## Tom

Como este negócio fala. Uma linha, mais duas frases que ele diria e uma que ele nunca diria. Tire
as frases de uma mensagem real, de uma resposta a avaliação ou de um áudio, se você tiver.

> DESCONHECIDO

## Travas

O que o build está esperando, e quem deve.

- DESCONHECIDO

## Exemplo preenchido

Abaixo o mesmo arquivo preenchido para um negócio real. Use como padrão de quão específico cada
campo tem que ser.

```yaml
---
nome: Boa Vista Desentupidora e Hidráulica ME
nome_curto: Hidráulica Boa Vista
nicho: Encanador e hidráulica
formato: servico-local
frase: Ralo funcionando hoje, com o preço combinado antes de a gente subir.
cidade: Curitiba
uf: PR
pais: Brasil
endereco: Rua Cel. Amazonas de Souza Azevedo, 480, Boa Vista
cep: 82560-030
area_atendida: Boa Vista, Bacacheri, Santa Cândida, Cabral, Juvevê
fuso: America/Sao_Paulo
whatsapp: (41) 99814-0142
whatsapp_link: "5541998140142"
whatsapp_mensagem: Oi, vim pelo site e preciso de um orçamento de desentupimento
telefone: (41) 3333-0142
telefone_tel: "+554133330142"
email: contato@hidraulicaboavista.example
link_agendamento: NENHUM
link_maps: https://maps.google.com/?cid=EXEMPLO
horarios: Seg a Sex 7h às 18h, Sáb 8h às 14h
horario_emergencia: 24 horas para vazamento e entupimento
acao_de_dinheiro: whatsapp
rotulo_acao: Chamar no WhatsApp
exibicao_de_preco: faixa
formas_de_pagamento: Pix, cartão em até 6x, dinheiro
condicoes_sinal: NENHUM
estilo: Confiança Local
id_paleta: P11
id_fontes: F11
cores_da_marca: NENHUM
logo: /marca/hbv-logo.svg
cnpj: "12.345.678/0001-90"
registro_conselho: NENHUM
responsavel_tecnico: NENHUM
alvara: Alvará municipal 2026/44821
garantia: 90 dias por escrito em todo serviço de desentupimento
anos_de_mercado: 19
qtd_avaliacoes: 412
fonte_avaliacoes: Google
site_antigo: https://hidraulicaboavista.example
google_meu_negocio: https://g.page/exemplo
instagram: NENHUM
facebook: NENHUM
publicidade_restricoes: NENHUM
publicidade_ficou_de_fora: NENHUM
---
```

Vende: um ralo que volta a funcionar hoje, com o preço combinado antes de a equipe subir.

Nunca dizer: especificação da máquina, lista do que tem na van, "seu parceiro de confiança em
hidráulica".

Comprador: moradores da Boa Vista e do Bacacheri, a maioria acima de quarenta anos, que chama
porque já está vazando. A preocupação deles é ser cobrado pelo que o encanador quiser depois que
o serviço começou.

Tom: curto, calmo, sem empurrar serviço. Eles dizem "a gente passa o preço antes" e "consigo
chegar antes do meio-dia". Eles nunca dizem "premium" nem "soluções".
