# O esqueleto: ossos, pivôs e eixos

O mod toca o mesmo emote em dois tipos de corpo:

* **R15, o modelo do Yes Steve Model** (pelo 3D Futura Engine): muitos ossos, com cotovelo, pulso, joelho e tornozelo.
* **R6, o jogador vanilla**: seis partes (cabeça, tronco, dois braços, duas pernas), sem articulações no meio.

O modelo-base do ReMoticons tem o esqueleto do YSM, com os nomes simples abaixo. Você anima uma vez e o mod traduz para
os dois corpos.

## Os ossos

Pivô em pixels, a partir dos pés (16 pixels = 1 bloco). O pivô é o ponto em volta do qual o osso gira.

```
root (0, 0, 0)
├─ body (0, 12, 0)  a cintura: leva a cabeça e os braços
│  ├─ head (0, 24, 0)
│  ├─ right_arm (-5, 22, 0) > right_forearm (-6, 18, 0) > right_hand (-6, 12, 0)
│  └─ left_arm  (5, 22, 0)  > left_forearm  (6, 18, 0)  > left_hand  (6, 12, 0)
├─ right_leg (-1.9, 12, 0) > right_lower_leg (-1.9, 6, 0) > right_foot (-1.9, 2, 0)
└─ left_leg  (1.9, 12, 0)  > left_lower_leg  (1.9, 6, 0)  > left_foot  (1.9, 2, 0)
```

| Osso | O que faz | No YSM | No vanilla |
|---|---|---|---|
| `root` | o boneco inteiro: mover, girar, deitar, subir, descer | `Root` | o jogador inteiro |
| `body` | dobra na cintura e leva cabeça e braços junto | `UpperBody` | `bipedBody` |
| `head` | a cabeça | `Head` | `bipedHead` |
| `right_arm` / `left_arm` | o ombro | `RightArm` / `LeftArm` | o braço inteiro |
| `right_leg` / `left_leg` | o quadril | `RightLeg` / `LeftLeg` | a perna inteira |
| `right_forearm` / `left_forearm` | o cotovelo | `RightForeArm` / `LeftForeArm` | não tem (ver abaixo) |
| `right_hand` / `left_hand` | o pulso | `RightHand` / `LeftHand` | não tem |
| `right_lower_leg` / `left_lower_leg` | o joelho | `RightLowerLeg` / `LeftLowerLeg` | não tem |
| `right_foot` / `left_foot` | o tornozelo | `RightFoot` / `LeftFoot` | não tem |

**Direita e esquerda são do boneco**, não de quem olha. Olhando o boneco de frente, o `right_arm` fica do seu lado
esquerdo.

## O que dá para animar em cada osso

* **Rotação:** em todos os ossos.
* **Posição:** **só no `root`**. Para sentar, o `root` desce; para pular, sobe. A posição de outro osso é ignorada
  (com aviso no log).
* **Escala:** ainda não é lida.

## Os eixos de rotação

Os números são os graus do Blockbench, exatamente como aparecem no painel Keyframe. O mod usa os mesmos números nos dois
corpos (não precisa inverter sinal nenhum).

* **X:** para frente e para trás. Braço com X negativo vai para frente e para cima: -90 aponta para frente, -180 aponta
  para o céu. Cabeça com X positivo olha para baixo.
* **Y:** gira em volta do próprio eixo vertical (a cabeça dizendo "não", o tronco virando).
* **Z:** inclina para o lado.

Cuidado com braços e pernas levantados: o Z é aplicado depois do X, então com o braço no alto o Z não abre mais o braço
"para o lado" como em pé, e sim gira o braço em volta de si mesmo e pode trazê-lo para dentro (no primeiro teste o
aceno tampava o rosto). **Sempre confira olhando de frente e de lado no Blockbench.**

## Como o emote vira movimento em cada corpo

### No modelo YSM (R15)

* Cada osso vai direto para o osso do modelo com o nome da tabela, com cotovelos, joelhos, pulsos e tornozelos.
* O emote gira o `UpperBody` e o `Head`, não os pais deles: a respiração e o olhar que o próprio modelo anima
  continuam por baixo.
* A rotação do emote é **somada** à pose de descanso do osso. Muitos modelos YSM têm os braços já abertos uns 18° para
  fora; neles, um "braço para cima" fica um pouco mais aberto.
* Os modelos YSM são mais altos que o vanilla. Rotação não depende de tamanho; posição do `root` sim (um "descer 10
  pixels" desce os mesmos 10 pixels num modelo maior).
* **Ossos extras:** um osso com o nome exato de um osso do modelo (`Hair`, `Tail`, um dedo) também é aceito. Ele só
  mexe nos modelos que têm esse osso.

### No jogador vanilla (R6)

* O `body` dobra na cintura levando a cabeça e os braços, igual ao YSM.
* **Cotovelo e joelho não existem.** O mod gira o braço (ou a perna) inteiro pela **metade** do ângulo do antebraço
  (ou da canela). Mão e pé são ignorados.
* Por isso: **o emote tem que ficar bom só com os sete ossos principais** (`root`, `body`, `head`, os dois braços, as
  duas pernas). Use os ossos de detalhe para deixar mais bonito nos modelos YSM, não para fazer o movimento principal.
  Exemplo: num "palmas", junte as mãos girando os **ombros** (`right_arm`/`left_arm`); o cotovelo só dá o acabamento.
* A armadura acompanha as partes.

### Para os dois

* O `root` move e gira o desenho do jogador inteiro, então vale igual nos dois corpos. A plaqueta do nome continua em
  pé sobre o lugar do jogador.
* Na primeira pessoa o jogador não vê o próprio corpo: o emote é para os outros e para a terceira pessoa (F5). Não
  anime a câmera.

## Testar num modelo YSM no Blockbench (opcional)

Se você quiser ver o emote num modelo YSM antes de pôr no servidor, pode abrir o modelo YSM no Blockbench e animar com
os nomes do YSM (`RightArm`, `RightForeArm`...): o mod também entende esses nomes (e `rightArm`, `bipedRightArm` e
outras grafias). Mas lembre: o emote vai ser tocado também em quem usa o corpo vanilla e em modelos com outras
proporções. Na dúvida, faça no modelo-base.
