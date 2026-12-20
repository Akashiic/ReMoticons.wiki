# Testar e resolver problemas

## Comandos (só op)

| Comando | O que faz |
|---|---|
| `/remoticons reload` (ou `/emotes reload`) | lê a pasta de novo e manda a lista nova a quem está online |
| `/remoticons list` | mostra os emotes que foram lidos |

Arquivo com problema **não derruba nada**: o emote com erro fica de fora, os outros entram, e o motivo vai para o
**log do servidor** (`logs/latest.log` ou o console).

## Roteiro de teste de um emote novo

1. `/remoticons reload` e `/remoticons list`: o id do seu emote está na lista?
2. Olhe o log logo depois do reload: tem aviso com o nome do arquivo?
3. No jogo, **Editar roda**, ponha o emote na roda, **Salvar**.
4. Use o emote em **terceira pessoa** (F5), de frente (F5 duas vezes) e de costas.
5. Se tiver como, teste **nos dois corpos**: no jogador vanilla e num modelo do YSM (Steve, Alex e um modelo grande).
6. Num emote de Loop, deixe repetir várias vezes: tem tranco na volta?
7. Ande no meio do emote: ele para direitinho?
8. Num emote de interação, teste com **dois jogadores de verdade**: o botão aparece, o G encaixa, as posições batem, o
   Shift+Z encerra para os dois.

## O que os avisos do log querem dizer

| Aviso (trecho) | O que é | Como resolver |
|---|---|---|
| `not JSON` | o arquivo não é um JSON válido | exporte de novo pelo Blockbench; não edite à mão sem checar as vírgulas |
| `no "animations"` | não é um arquivo de animação Bedrock | use *Export Bedrock Animations*, não "Export Model" |
| `no emote id in the name` | o nome da animação não tem id | nomeie `animation.remoticons.<id>` |
| `... is already in ..., left out` | dois arquivos com o mesmo id | troque o id de um deles; vale o primeiro encontrado |
| `has this role twice` | dois papéis com o mesmo nome no mesmo emote | renomeie um dos papéis |
| `position is only read on root` | você moveu um osso que não é o `root` | gire o osso em vez de mover, ou mova o `root` |
| `scale is not read` | animou escala | tire as chaves de escala (ainda não são lidas) |
| `lerp_mode ... read as linear` | curva Bézier ou outra não suportada | use Linear, Catmull-Rom ou Step |
| `expression "..." read as 0` | expressão Molang no lugar de número | troque por números |
| `"carry" needs exactly two roles` | `"carry": true` num emote sem dois papéis | deixe exatamente dois papéis, ou tire o carry |
| `no "name"` | `.emote.json` sem o campo `name` | escreva `{"name": "..."}` |
| `icon larger than 64 KB` | ícone grande demais | reduza para 64 x 64 e salve de novo |
| `more than ... animations / bones / keyframes` ou `length` | passou de um limite | ver [[Referência do formato|Referencia-do-formato]] |

## Problemas comuns no jogo

**O emote não aparece na roda.**
A roda de cada jogador é dele: ponha o emote em **Editar roda**. Se não aparece nem na lista do editor, confira
`/remoticons list` e o log.

**O boneco "pula" no começo ou no fim.**
A primeira ou a última chave está longe da pose em pé. Comece e termine com tudo em zero (num Play Once).

**O laço dá um tranco.**
A primeira e a última chave do Loop são diferentes. Copie a primeira para o fim.

**O braço vai para o lado errado ou entra no rosto.**
Direita e esquerda são do boneco. Com o braço levantado, o Z não abre mais "para o lado" (ver
[[O esqueleto|Esqueleto]]). Confira de frente e de lado no Blockbench.

**No vanilla ficou estranho, no YSM ficou bom.**
O movimento principal está nos cotovelos ou joelhos, que o vanilla não tem (ele usa a metade do ângulo no braço
inteiro). Passe o movimento principal para o ombro ou o quadril.

**No YSM ficou estranho, no vanilla ficou bom.**
O modelo tem os braços abertos em descanso ou proporções diferentes. Teste em mais de um modelo e prefira ângulos que
não dependam de encostar exatamente (mãos quase juntas em vez de exatamente juntas).

**Sentou e ficou flutuando ou entrou no chão.**
A descida do `root` é em pixels (16 = 1 bloco). No modelo-base, sentado no chão desce uns 10 pixels.

**Mudei o arquivo e nada mudou.**
Faltou o `/remoticons reload`. Depois dele, quem está online recebe a versão nova na hora; quem entrar depois já
recebe a nova.

**Ninguém consegue entrar na interação.**
Quem entra precisa mirar em quem começou, a até 4,5 blocos, e segurar G por 1 segundo. O lugar do papel precisa estar
livre (sem bloco). O papel não pode já estar ocupado.
