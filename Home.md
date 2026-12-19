# ReMoticons: Wiki

O ReMoticons é o mod de emotes do servidor (Minecraft 1.7.10). O jogador segura **Z**, escolhe um emote na roda e o
personagem faz o movimento; quem está por perto vê também. Alguns emotes são de **interação**: dois a quatro
jogadores fazem juntos (carregar no colo, dançar em par).

**Os emotes não vêm dentro do mod.** Eles ficam só na pasta do servidor, que manda tudo aos jogadores quando eles
entram. Para ter um emote novo, basta fazer a animação, pôr na pasta e recarregar. Não é preciso mexer no mod nem
reiniciar o servidor.

## Guia de criação de emotes

Leia na ordem, da primeira vez:

1. [[Primeiro emote: passo a passo|Primeiro-emote]]: do Blockbench instalado até o emote rodando no jogo.
2. [[O esqueleto: ossos, pivôs e eixos|Esqueleto]]: quais ossos existem, como cada um gira e como fica no corpo vanilla
   e nos modelos do YSM.
3. [[Tempo, laço e curvas|Tempo-e-laco]]: keyframes, duração, "Loop", "Hold on last frame" e as curvas.
4. [[Nome e ícone na roda|Nome-e-icone]]: o `.emote.json` e o `.png`.
5. [[Emotes de interação (dois ou mais jogadores)|Emotes-de-interacao]]: papéis, espera, posição de cada um e o
   carregar no colo.
6. [[Testar e resolver problemas|Testar-e-resolver-problemas]]: comandos, avisos do log e os erros mais comuns.
7. [[Referência do formato|Referencia-do-formato]]: tudo o que o mod lê do arquivo, e os limites.

## Resumo de uma linha

Blockbench → abrir o modelo-base → aba **Animate** → keyframes → **Export Bedrock Animations** → arquivo em
`remoticons/emotes_server/` no servidor → `/remoticons reload`.

## Regra importante

Os emotes do servidor são **privados**. Não publique arquivos de emote (`.animation.json`, `.emote.json`, ícones) no
GitHub, nesta Wiki ou em qualquer lugar público. Eles moram só na pasta do servidor. Os trechos de JSON desta Wiki são
só ilustrações curtas.

## Mais detalhes técnicos

No repositório: [`docs/MOTOR.md`](https://github.com/Akashiic/ReMoticons/blob/main/docs/MOTOR.md) (o motor de emotes),
[`docs/ANATOMIA.md`](https://github.com/Akashiic/ReMoticons/blob/main/docs/ANATOMIA.md) (o mapeamento para o Yes Steve
Model) e o modelo-base em
[`docs/emote-rig/`](https://github.com/Akashiic/ReMoticons/tree/main/docs/emote-rig).
