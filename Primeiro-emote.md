# Primeiro emote: passo a passo

Este guia faz um emote simples, **acenar** com o braço direito, do zero até rodar no jogo. Depois dele, os outros
emotes são só variações: mais ossos, mais keyframes.

O fluxo é parecido com o Animation Editor do Roblox: você posa o boneco em alguns momentos (os **keyframes**) e o mod
preenche o movimento entre eles.

## 1. Instale o Blockbench

* Baixe em [blockbench.net](https://www.blockbench.net/) (gratuito, Windows, Mac e Linux). Também existe a versão no
  navegador ([web.blockbench.net](https://web.blockbench.net/)), que serve igual para emotes.
* É o mesmo programa em que se fazem os modelos do Yes Steve Model. **Não use o Blender**: o mod lê o formato de
  animação do Blockbench (Bedrock).

## 2. Baixe o modelo-base

O modelo-base é o boneco do jogador já com os ossos, os pivôs e a hierarquia que o mod espera.

* Arquivo: [`remoticons_player.geo.json`](https://raw.githubusercontent.com/Akashiic/ReMoticons/main/docs/emote-rig/remoticons_player.geo.json)
  (clique com o botão direito e "Salvar link como").
* Guarde numa pasta sua de trabalho, por exemplo `Emotes/`.

> Por que usar o modelo-base e não um modelo YSM? Porque o emote precisa ficar bom **em todo mundo**: no jogador
> vanilla (seis partes, sem cotovelo) e em qualquer modelo do YSM. O modelo-base tem os ossos que os dois entendem.
> Veja [[O esqueleto|Esqueleto]].

## 3. Abra o modelo no Blockbench

1. *File > Open Model* e escolha o `remoticons_player.geo.json`. Ele abre como projeto **Bedrock**.
2. (Opcional, mas ajuda muito.) Arraste uma skin sua de 64 x 64 para o painel **Textures**: o boneco fica com cara de
   jogador e fica mais fácil ver frente, costas, braço direito e esquerdo.
3. No painel **Outliner** (à direita) aparecem os ossos: `root`, `body`, `head`, `right_arm`, `left_arm`,
   `right_leg`, `left_leg` e os de detalhe (`right_forearm`, `right_lower_leg`...). **Não renomeie, não mova e não
   apague ossos**: o mod acha cada um pelo nome.

## 4. Crie a animação

1. Mude para a aba **Animate** (canto de cima, à direita).
2. No painel **Animations** (à esquerda), clique em **+** para criar uma animação.
3. Dê o nome **`animation.remoticons.acenar`**.
   * O que vem depois do último ponto é o **id do emote**: aqui, `acenar`. Use só letras minúsculas sem acento,
     números, `_` e `-` (o resto vira `_`). O nome bonito que aparece na roda vem depois, no
     [[`.emote.json`|Nome-e-icone]].
4. Nas propriedades da animação (clique com o botão direito nela, *Properties*):
   * **Loop Mode:** `Play Once` (acenar acontece uma vez). Veja [[Tempo, laço e curvas|Tempo-e-laco]] para os outros.
   * **Snapping:** `20`. O Minecraft roda a 20 tiques por segundo; com 20 a linha do tempo encaixa as chaves nesses
     pontos. (O mod interpola entre as chaves, então o jogo fica liso a 60 fps do mesmo jeito.)

## 5. Pose e keyframes

Um keyframe é "neste instante, o osso está neste ângulo". O acenar vai ter 1,5 segundo:

| Tempo | `right_arm` (rotação X, Y, Z) | O que é |
|---|---|---|
| 0,00 | 0, 0, 0 | em pé, normal |
| 0,25 | -160, 0, -30 | braço no alto, aberto para fora |
| 0,45 | -160, 0, -10 | mão para dentro |
| 0,65 | -160, 0, -30 | mão para fora |
| 0,85 | -160, 0, -10 | para dentro |
| 1,05 | -160, 0, -30 | para fora |
| 1,50 | 0, 0, 0 | volta a ficar em pé |

Como fazer no Blockbench:

1. Clique em `right_arm` no Outliner.
2. Ponha o cursor da linha do tempo (embaixo) em **0**. Na linha do osso, clique no ícone de chave ao lado de
   **Rotation** para criar um keyframe com tudo em zero.
3. Leve o cursor para **0,25**. Gire o braço com a ferramenta de girar (tecla **R**) ou, mais preciso, crie o keyframe
   e digite os números no painel **Keyframe** (à esquerda): X `-160`, Z `-30`.
4. Repita para os outros tempos da tabela.
5. Aperte **Espaço** (ou o botão de play) para ver. Ajuste até gostar.

Dicas:

* **Comece e termine em pé, tudo em zero.** O mod mistura 0,15 s na entrada e na saída; se o primeiro quadro já
  estiver longe da pose normal, o boneco "pula" para ela.
* **Mexa mais de um osso.** Um aceno fica muito mais vivo com a cabeça inclinando um pouco (`head` Z ±5) e o tronco
  acompanhando (`body` Z ±3).
* Ordem dos eixos: com o braço levantado, o **Z** gira o braço em volta do próprio braço, não "para o lado" como em
  pé. Confira sempre olhando o boneco de frente e de lado no Blockbench.

## 6. Salve o projeto (para editar depois)

*File > Save Project* grava um `.bbmodel` com o modelo e as animações. **Guarde só no seu computador.** O mod não lê o
`.bbmodel`; ele é para você abrir de novo e mudar o emote.

## 7. Exporte a animação

1. *File > Export > Export Bedrock Animations* (ou, no painel Animations, o botão de exportar).
2. Marque as animações que vão no arquivo (pode ser só `acenar`).
3. Salve como **`acenar.animation.json`**.

Um arquivo pode ter vários emotes (várias animações), mas **um emote por arquivo** é mais fácil de organizar e de
dar nome e ícone.

## 8. Ponha no servidor

1. Na pasta do servidor (onde fica o `server.jar` e o `server.properties`), abra `remoticons/emotes_server/`. A pasta
   é criada sozinha na primeira vez que o servidor sobe com o mod.
2. Copie o `acenar.animation.json` para lá. Pode usar subpastas para organizar (`solo/`, `duplas/`, `dancas/`...); a
   pasta não muda o id do emote.
3. (Opcional) Ao lado dele, um `acenar.emote.json` com o nome na roda e um `acenar.png` com o ícone: ver
   [[Nome e ícone|Nome-e-icone]].

```
<pasta do servidor>/remoticons/emotes_server/
└─ solo/
   ├─ acenar.animation.json
   ├─ acenar.emote.json
   └─ acenar.png
```

## 9. Recarregue e teste

1. No jogo (como op) ou no console: **`/remoticons reload`**. O servidor lê a pasta de novo e manda a lista nova para
   quem está online. Não precisa reiniciar.
2. **`/remoticons list`** mostra os emotes lidos. Se o seu não estiver lá, olhe o log do servidor: o motivo aparece
   lá (ver [[Testar e resolver problemas|Testar-e-resolver-problemas]]).
3. No jogo: segure **Z**, clique no meio da roda (**Editar roda**), arraste o emote novo para um espaço e **Salvar**.
   A roda de um jogador novo começa vazia: cada um escolhe os seus.
4. Segure **Z**, aponte para o emote e solte. Aperte **F5** para se ver em terceira pessoa.

Para mudar o emote: edite no Blockbench, exporte por cima do arquivo, `/remoticons reload`. Quem está online
recebe a versão nova na hora.

## Próximos passos

* Entender bem cada osso: [[O esqueleto|Esqueleto]].
* Emotes que ficam (sentar, dançar): [[Tempo, laço e curvas|Tempo-e-laco]].
* Emotes de dois jogadores: [[Emotes de interação|Emotes-de-interacao]].
