# Tempo, laço e curvas

## Keyframes

* Um keyframe diz o ângulo (ou, no `root`, a posição) de um osso num instante. Entre dois keyframes o mod calcula o
  meio.
* Use **Snapping 20** nas propriedades da animação: 20 chaves por segundo é o tique do Minecraft. O jogo interpola a cada
  quadro, então fica liso a 60 fps.
* Poucas chaves bem colocadas ficam melhores que muitas. Um aceno inteiro cabe em 6 ou 7 chaves por osso.
* **Duração:** se você não definir, é o tempo da última chave. Pode definir na propriedade "Animation Length" (útil para
  um emote que fica parado no fim por um tempo).

## Loop Mode: como o emote termina

| No Blockbench | No jogo | Use em |
|---|---|---|
| **Play Once** | toca uma vez e acaba | acenar, aplaudir, sim, não, comemorar, rir, pular, girar |
| **Loop** | repete até o jogador se mexer | dançar, pensar, chorar, qualquer coisa contínua |
| **Hold On Last Frame** | toca uma vez e **fica na última pose** até o jogador se mexer | sentar, deitar, ajoelhar, cruzar os braços |

* Em todos os casos, **andar, pular ou agachar** para o emote (ou **Shift+Z**). Num emote de interação, só o
  **Shift+Z** encerra.
* **Laço:** o primeiro e o último quadro precisam ser **iguais**, senão a repetição dá um tranco. Dica: copie a
  primeira chave (Ctrl+C) e cole no fim (Ctrl+V).
* **Hold On Last Frame:** pense na animação como "a entrada" (descer para sentar, por exemplo, 0,6 s). A última pose é
  a que fica. Para respirar enquanto está sentado, use **Loop** e repita a pose sentada com um movimento pequeno.
* **Play Once:** termine em pé, tudo em zero.

## Entrada e saída

O mod mistura **0,15 s** entre a pose normal e o emote, na entrada e na saída. Então:

* Comece na pose em pé (tudo em zero) ou bem perto dela.
* Num emote que fica (Loop ou Hold), a saída é misturada da pose em que o jogador estiver; não precisa animar a volta.

## Curvas (interpolação)

No painel Keyframe, cada chave tem um tipo de curva:

| Curva | Como o mod lê |
|---|---|
| **Linear** | reta de uma chave à outra (o padrão) |
| **Catmull-Rom** | curva suave passando pelas chaves; ótima para movimentos orgânicos (dança, balanço) |
| **Step** | pula direto para o valor da próxima chave, sem meio (bom para efeitos "travados") |
| **Bézier** | ainda **não** é lida: vira linear, com aviso no log |

Também funciona a chave com valor "antes" e "depois" diferentes (o "pre" e "post" do Bedrock), para um corte seco num
ponto da animação.

## Expressões (Molang)

O Blockbench deixa escrever fórmulas no lugar de números (por exemplo `math.sin(query.anim_time * 360) * 10`).
**O mod ainda não lê fórmulas:** elas viram 0, com aviso no log. Use só números. Para um balanço, faça chaves de ida e
volta com curva Catmull-Rom.
