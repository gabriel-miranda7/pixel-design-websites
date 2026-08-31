---
description: Constrói ou reestiliza um site de cliente com o sistema Pixel Design. Passe o briefing depois do comando.
---

Use a skill `design` deste plugin para tudo abaixo. Leia o `SKILL.md` dela, o `checklist.md`, e a
referência da fase em que você está antes de escrever qualquer linha de código.

O briefing do operador vem a seguir. Se estiver vazio, peça.

$ARGUMENTS

**Antes de qualquer coisa, decida o modo.** Entre no modo rápido se os argumentos acima trouxerem
`--rapido`, "modo rápido", "sem perguntas" ou equivalente, ou se existir um `briefing.md` na raiz
do projeto. Nesse caso leia `references/00-modo-rapido.md` e siga por ele: ele substitui as fases
1 e 2, deduz o que a linha do nicho permite, e declara no fim o que deduziu e o que faltou. Nicho
com conselho de classe roda no modo padrão mesmo com `--rapido`.

Não havendo nada disso, rode as fases em ordem:

1. **Briefing e perguntas** (`references/01-briefing-e-perguntas.md`). Não construa ainda. Faça as
   perguntas, depois ofereça exatamente três direções de estilo tiradas de `data/estilos.csv`,
   combinadas com o nicho em `data/nichos.csv`. Pare e espere a escolha.
2. **Escolha do estilo** (`references/02-escolha-do-estilo.md`). Trave o estilo, a paleta de
   `data/paletas.csv` e o par de fontes de `data/fontes.csv`. Nunca use Inter.
3. **Build** (`references/03-build.md`). Escreva a página. Venda o resultado, nunca a ferramenta.
   Coloque todo slot de imagem na marcação enquanto constrói as seções, já na proporção final, com
   texto alternativo real e um caminho de arquivo dentro de `imagens/`.
4. **Imagens** (`references/04-imagens.md`), **Polimento** (`references/05-polimento.md`) e
   **Celular e publicação** (`references/06-celular-e-publicacao.md`) conforme o trabalho chega
   neles.

Escreva `imagens.md` na raiz do projeto, a partir de `templates/imagens.md`, com uma linha e um
prompt pronto por slot. Os prompts têm que rodar como estão no fal.ai, no Higgsfield ou no
ChatGPT, e são escritos em inglês mesmo com o site em português.

A ação de dinheiro padrão no Brasil é o WhatsApp. Todo link `wa.me` sai com a mensagem já escrita
e o número mora só no `cliente.md`.

Se o nicho tiver conselho de classe (odontologia, medicina, estética, veterinária, advocacia,
contabilidade, engenharia, corretagem), leia a coluna `Cuidado` do nicho antes de escrever a
primeira linha de texto. Antes e depois, promessa de resultado e preço têm restrição, e isso muda
a página.

Avalie contra as nove caixas do `checklist.md` sempre que pedirem, e diga quais caixas ainda estão
abertas. A caixa cinco é imagem, e ela fica aberta com uma contagem até existir um arquivo real em
cada slot. A caixa nove é comprador, e ela fica aberta até alguém pagar.
