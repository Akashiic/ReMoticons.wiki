# Referência do formato

O arquivo de emote é o `.animation.json` do Blockbench (Bedrock). Esta página lista exatamente o que o mod lê.

## Estrutura (ilustração)

```json
{
  "format_version": "1.8.0",
  "animations": {
    "animation.remoticons.exemplo": {
      "loop": true,
      "animation_length": 2.0,
      "bones": {
        "right_arm": { "rotation": { "0.0": [0, 0, 0], "1.0": [-90, 0, 0], "2.0": [0, 0, 0] } },
        "root":      { "position": { "0.0": [0, 0, 0], "1.0": [0, 2, 0],   "2.0": [0, 0, 0] } }
      }
    }
  }
}
```

## O que é lido

| Campo | Lido | Observação |
|---|---|---|
| nome da animação | sim | id = o que vem depois do último ponto (antes do `@`); papel = depois do `@` |
| `loop` | sim | `true` = Loop; `"hold_on_last_frame"` = segura a última pose; ausente ou `false` = uma vez |
| `animation_length` | sim | sem ele, a duração é a última chave |
| `bones > <osso> > rotation` | sim | graus do Blockbench, em qualquer osso |
| `bones > root > position` | sim | pixels (16 = 1 bloco), só no `root` |
| `position` em outro osso | não | aviso no log |
| `scale` | não | aviso no log |
| valor fixo (sem chaves) | sim | `"rotation": [0, 45, 0]` vale a animação inteira |
| chave com `pre` / `post` | sim | valores diferentes antes e depois da chave |
| `lerp_mode` | `linear`, `catmullrom`, `step` | outros (Bézier) viram linear |
| texto que é número (`"12.5"`) | sim | |
| Molang (`math.sin(...)`, `query.*`) | não | vira 0, com aviso |
| eventos de som, partícula, timeline | não | |

## Nomes de osso aceitos

`root`, `body`, `head`, `right_arm`, `left_arm`, `right_leg`, `left_leg`, `right_forearm`, `left_forearm`,
`right_hand`, `left_hand`, `right_lower_leg`, `left_lower_leg`, `right_foot`, `left_foot`.

Também em outras grafias (`rightArm`, `RightArm`, `bipedRightArm`, os nomes do YSM como `UpperBody`). Qualquer outro
nome vai para o osso com esse nome exato no modelo YSM, se existir.

## O id e os papéis

* `animation.remoticons.danca` → emote `danca`.
* `animation.player.danca` → também `danca` (só o que vem depois do último ponto importa).
* `animation.remoticons.abraco@abraca` → emote `abraco`, papel `abraca`.
* `@wait` → a espera do emote, não é papel.
* O id e o papel viram minúsculas; o que não for letra, número, `_` ou `-` vira `_`. Até 48 caracteres.

## `.emote.json`

| Campo | Tipo | O que é |
|---|---|---|
| `name` | texto (até 64) | o nome na roda |
| `carry` | `true` / `false` | carregar no colo (só em emote de exatamente dois papéis) |

Até 16 KB.

## Limites

| O quê | Limite |
|---|---|
| tamanho de um `.animation.json` | 512 KB |
| animações num arquivo | 256 |
| ossos numa animação | 64 |
| chaves num canal | 4096 |
| duração de uma animação | 600 s |
| papéis num emote de interação | 4 |
| ícone | 64 KB |
| emotes no servidor | 1024 |
| tudo junto | 32 MB |
| profundidade de subpastas | 16 |

Arquivos e pastas que começam com `.` são pulados. Se o mesmo id aparecer em dois arquivos, vale o primeiro.

## Configuração do servidor (`config/remoticons-server.cfg`)

| Chave | Padrão | O que é |
|---|---|---|
| `emotes.folder` | `remoticons/emotes_server` | a pasta dos emotes, a partir da pasta do servidor |
| `emotes.viewRange` | 96 | até quantos blocos os outros veem o emote |
| `interaction.joinRange` | 4 | distância máxima para entrar numa interação |
| `interaction.waitSeconds` | 60 | quanto tempo quem começou espera |
