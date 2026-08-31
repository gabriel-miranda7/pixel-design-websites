# Fase 6. Celular e publicação

A maioria dos compradores de serviço local vê a página no celular, com uma mão, na rua, com
pressa. Construa para essa pessoa e a versão de desktop se resolve sozinha.

No Brasil isso é ainda mais verdade: a maior parte do tráfego local chega do Google no celular ou
de um link colado no WhatsApp. Se a página não abre bem lá, ela não existe.

## Passo 1. A passagem de 375px

Coloque a viewport em 375 de largura e caminhe pela página inteira.

- Sem rolagem horizontal em 320, 375 e 414. Confira os três. Um elemento estourando quebra a
  página inteira.
- Texto de corpo com no mínimo 16px. Campos com no mínimo 16px, senão o iOS dá zoom no foco e o
  layout salta.
- Alvos de toque de no mínimo 44x44 com 8px entre eles.
- A ação principal fica nos dois terços de baixo da tela, onde o polegar alcança.
- O h1 quebra em no máximo três linhas. Se quebra em cinco, o clamp está errado.
- Tabelas refluem em linhas empilhadas. Cardápio vira texto de verdade, nunca rolagem lateral.
- O cabeçalho fixo tem 56px ou menos. Ele não pode comer um terço da tela.
- A marca e o botão do cabeçalho mantêm 16px entre eles em 375. Meça, não olhe por cima. Quando se
  encostam, tire o botão do cabeçalho e deixe a barra de baixo carregar a ação, porque duas coisas
  espremidas no topo é pior que uma coisa limpa.
- Conte os botões de dinheiro da primeira tela. Um. Se o cabeçalho, o hero e a barra fixa todos
  dizem Chamar, dois deles saem.
- Palavras longas do português estouram caixa estreita. `Disponibilidade`, `Estacionamento`,
  `Agendamento` num botão ou num rótulo de card em 320px é onde a rolagem lateral nasce. Confira
  esses três e ponha `hyphens: auto` com `lang="pt-BR"` no corpo do texto.

## Passo 2. A barra do celular para serviço local

Todo nicho que é chamado com urgência ganha uma barra fixa no celular.

- Fixa embaixo, largura cheia, fundo `--accent`, texto `--on-accent`.
- Um `<a href="https://wa.me/55DDDNUMERO?text=...">` com a mensagem já escrita, ou um
  `<a href="tel:...">` nos nichos em que se liga de madrugada (chaveiro, guincho, desentupidora).
- 56px de altura. Acrescente o mesmo respiro embaixo da página para ela nunca cobrir o rodapé.
- Uma ação só. Uma barra com botão de chamar e botão de agendar não é nenhum dos dois.

Para clínica, salão e restaurante, a mesma barra diz Agendar ou Pedir.

## Passo 3. O teste de um polegar

Comece no topo da página e tente dar dinheiro para o negócio, com um polegar, sem dar zoom.
Cronometre. Numa página de serviço local deveria levar menos de quinze segundos.

Se você precisou de duas mãos, de pinça ou de caçar, a caixa 7 continua aberta.

## Passo 4. Nada vaza: o que não se vê e a captura do lead

Percorra esta lista. Todo item, toda vez.

**Head**
- `<title>` escrito para este negócio. Formato: `Serviço em Cidade | Nome do Negócio`.
- Meta description com menos de 155 caracteres, com a cidade e a oferta dentro.
- `<meta name="viewport" content="width=device-width, initial-scale=1">`.
- URL canônica definida.
- Título, descrição e imagem de Open Graph. **Cole o link num WhatsApp e olhe.** É por lá que o
  link circula aqui, e a prévia do WhatsApp é mais exigente que a do resto: sem `og:image` com
  tamanho declarado ela às vezes nem aparece.
- Favicon em 32x32 e uma fonte em 512x512. Não o padrão do framework.
- `lang="pt-BR"` no `<html>`.

**Dados estruturados para site de serviço local**
- JSON-LD de `LocalBusiness` com nome, endereço, telefone, horários, área atendida e URL.
- Todo valor lido de `cliente.md`, para a troca da fase 7 atualizar junto.
- Endereço no formato brasileiro: `streetAddress` com rua, número e bairro, `addressLocality` com
  a cidade, `addressRegion` com a UF, `postalCode` com o CEP, `addressCountry` com `BR`.

**Formulários**
- Envie um teste real e confirme que a mensagem chegou em algum lugar que o cliente lê.
- O destinatário é o endereço do cliente, não o da agência.
- O estado de sucesso diz o que acontece em seguida e quando.
- Proteção básica contra spam: um campo honeypot, ou limite de taxa. Não um quebra-cabeça que
  custa leads.
- **LGPD.** Se o formulário coleta nome, telefone, e-mail ou qualquer dado pessoal, a página diz
  para que aquilo vai ser usado e quem é o responsável, com um link para a política de
  privacidade ao lado do botão. Consentimento de contato é uma frase, não um modal. Isso é
  obrigação do cliente e ele vai perguntar; deixe pronto.

**Máscaras e formatos brasileiros**
- Telefone com máscara `(00) 00000-0000` e o campo aceitando colar com e sem formatação.
- CEP com hífen, `00000-000`, quando houver campo de endereço.
- CPF ou CNPJ só se o negócio realmente precisar. Campo de documento que ninguém usa derruba
  conversão e vira dado pessoal para guardar sem motivo.

**Velocidade**
- Maior imagem abaixo de 300KB.
- Fontes com preload e `font-display: swap`.
- Nenhum script bloqueando a renderização que não seja necessário para a primeira tela.
- Página interativa em menos de 2.5 segundos num perfil de 4G limitado.
- Rode o Lighthouse em celular. Performance e acessibilidade em 90 ou mais.

**Acessibilidade**
- Toda imagem com texto alternativo de verdade.
- Títulos em h1, h2, h3 na ordem, sem pular.
- O teclado alcança toda ação e o anel de foco é visível.
- `prefers-reduced-motion` é respeitado.

**Páginas**
- 404 existe, segue o design e leva para a home.
- Página de privacidade se algum formulário coleta dado pessoal.
- Rodapé com telefone, endereço, horários e o número de registro do conselho onde o nicho exige.

## Passo 5. Publicação

1. Builde localmente e confirme zero erro e zero aviso no console.
2. Publique primeiro numa URL de prévia. Mande essa para o cliente, não o domínio final.
3. Aponte o domínio só depois de o cliente aprovar a prévia por escrito.
4. Configure os redirects das URLs do site antigo, se existir um. Uma URL antiga morta perde o
   tráfego de busca que ele já tinha.
5. Coloque a analytics e confirme o primeiro evento disparando.
6. Confirme que o formulário dispara do domínio de produção também. Ele se comporta diferente lá.

**Domínio `.com.br`.** O registro é feito no Registro.br e exige CPF ou CNPJ brasileiro. O domínio
fica no nome do cliente, não no seu: domínio no CNPJ da agência é a coisa que trava a relação
quando ela acaba, e ela acaba. Se o cliente não tiver conta no Registro.br, faça junto com ele
numa call de dez minutos e deixe o acesso com ele.

## Passo 6. Entrega

Dê ao cliente três coisas e nada além:

1. A URL no ar.
2. Uma página avulsa dizendo o que muda sem desenvolvedor: horários, preços, fotos, e onde mora o
   `cliente.md`.
3. O que a mensalidade cobre. Fotos, pedido de avaliação no Google, troca de oferta, mudança do
   hero por temporada.

A montagem é o primeiro pagamento. A mensalidade é o negócio. Diga o que ela compra em português
claro no dia da entrega, não num e-mail de acompanhamento que ninguém lê.

## Passo 7. Checagem do sétimo dia

- Chegou algum lead, e o cliente respondeu?
- A página aparece quando você busca o nome do negócio?
- Algum erro de console vindo de tráfego real?
- Algum aparelho onde o layout quebrou?

Conserte isso, depois vá para `07-troca-de-cliente.md` e reconstrua para o próximo negócio.
