# Emotes de interação (dois ou mais jogadores)

Um emote de interação é feito por **2 a 4 jogadores** ao mesmo tempo: um abraço, uma dança em par, um aperto de mão,
carregar alguém no colo.

## Como funciona no jogo

1. Quem começa escolhe o emote na roda e **fica parado esperando** (tocando a animação de espera, se houver).
2. Sobre ele aparece o botão **"Segure para entrar"**. Só vê o botão quem **mira nele de perto** (até 4,5 blocos).
3. Quem quer entrar segura **G** por 1 segundo (a tecla muda em Controles). O servidor confere a distância, se o papel
   está livre e se há espaço no lugar, e põe o jogador na posição dele.
4. Quando todos os papéis estão ocupados, **todos começam juntos**.
5. Qualquer um sai com **Shift+Z** (agachar e a tecla da roda juntos), e a interação acaba para todos. Shift sozinho
   não encerra. Também acaba se alguém sair do servidor, morrer, mudar
   de mundo, ou se ninguém entrar em 60 segundos.
6. Enquanto espera ou está numa interação, o jogador não anda (as teclas de movimento ficam presas). O colo é a exceção
   (abaixo).

## Como fazer: um papel por animação, na mesma cena

No Blockbench, você faz **uma animação para cada papel**, todas no mesmo projeto, e põe `@papel` no fim do nome:

```
animation.remoticons.abraco@abraca      quem começa (o primeiro do arquivo)
animation.remoticons.abraco@abracado    quem entra
animation.remoticons.abraco@wait        (opcional) o que quem começou faz enquanto espera
```

* O id do emote é `abraco` (o que vem antes do `@`, depois do último ponto).
* O nome do papel é livre (letras minúsculas, números, `_`, `-`), **exceto `wait`**, que é a espera.
* **A ordem no arquivo importa:** o primeiro papel é sempre o de quem começa. Os outros são de quem entra, na ordem.
* Todos os papéis vão **no mesmo arquivo** `.animation.json`.
* Um emote só é de interação se tiver dois papéis ou mais (`@wait` não conta).

### Montando a cena no Blockbench

Use **um projeto só, com o modelo-base**, e crie nele uma animação por papel (o **+** do painel Animations para cada
uma). O mod toca cada papel no jogador dele, usando os mesmos nomes de osso (`root`, `body`, `right_arm`...).

1. Crie e anime primeiro o papel de quem começa (`@abraca`), com o `root` em zero.
2. Crie o papel de quem entra (`@abracado`). Logo na primeira chave, ponha o `root` dele no lugar onde ele fica em
   relação a quem começou (ver abaixo). Clique numa animação e na outra para comparar as poses nos mesmos tempos.
3. Para ver os dois corpos juntos enquanto anima, uma saída é deixar uma captura de tela (ou uma segunda janela do
   Blockbench) com o outro papel aberto no mesmo instante da linha do tempo. O que vale no fim é o `root` de cada
   papel estar no lugar certo.
4. Exporte as animações juntas num arquivo só (*Export Bedrock Animations*, marcando todos os papéis), **na ordem**:
   quem começa primeiro. Para ter certeza da ordem, abra o `.animation.json` num editor de texto: o primeiro nome
   dentro de `"animations"` tem que ser o de quem começa.

### O `root` diz onde cada um fica

Todos os papéis usam **o mesmo ponto zero**: os pés de quem começou, virado para onde ele estava olhando.

* O `root` de cada papel diz **onde aquele jogador fica** em relação a quem começou. O servidor põe o jogador nesse
  lugar, virado para esse lado.
* Exemplo: o abraçado fica a 12 pixels na frente de quem abraça, virado para ele. No papel `@abracado`, o `root` tem
  **posição** 12 pixels para o lado do rosto de quem começa e **rotação Y 180** (de frente para ele), desde a primeira
  chave.
* A **frente** é o lado do rosto no modelo-base. Confira olhando a cena de cima.
* Deixe espaço entre os corpos: o servidor confere se há espaço no lugar de cada um; se não houver, o jogador não entra.
* O `root` de quem começa normalmente fica em zero.

### A espera (`@wait`)

* Opcional. É o que quem começou faz enquanto ninguém entra: um braço estendido, o pé batendo, um aceno chamando.
* Use **Loop**. Sem `@wait`, quem começou fica parado na pose normal.

### Sincronia

* Todos os papéis começam no mesmo instante. Faça as animações com **a mesma duração** e o mesmo Loop Mode, senão um
  termina antes do outro.
* Os momentos de contato (as mãos se encontrando) precisam cair no **mesmo tempo** nas duas animações.

## Carregar no colo (`"carry": true`)

Um emote de **exatamente dois papéis** vira um **carregar**, como o player carry do mod Carry On, quando o
`.emote.json` dele diz:

```json
{"name": "Carregar no colo", "carry": true}
```

* O primeiro papel carrega; o segundo é carregado.
* Quem entra **monta** em quem começou, como num cavalo: posição, câmera e sincronia são as do próprio Minecraft.
* **Quem carrega anda, pula e corre** com o emote ligado (ao contrário das outras interações). Quem é carregado
  **desce com Shift+Z**; quem carrega para o emote com Shift+Z (Shift sozinho não faz ninguém descer). O carregado é posto no chão à frente de quem carregava.
* **No modelo YSM** os dois tocam as animações de colo do próprio modelo (`carryon:player` e `carryon:princess`, as do
  YSM com o Carry On), e as suas keyframes não são usadas. Os modelos que não trazem essas animações usam as do modelo
  padrão.
* **No corpo vanilla** tocam as suas keyframes: o papel de quem carrega com os braços para frente, o de quem é carregado
  deitado de lado (girando o `root`). O jogador carregado fica montado em quem carrega, então o `root` dele é o que
  acerta a altura no colo: no emote de teste, o `root` do carregado sobe uns 18 pixels. Ajuste olhando no jogo.
* Com `"carry": true` num emote que não tem exatamente dois papéis, o mod ignora o carry (com aviso no log).

## Lista de conferência

* [ ] Todos os papéis no mesmo arquivo, com `@papel`, o de quem começa primeiro.
* [ ] Mesmo ponto zero; o `root` de cada um no lugar certo desde a primeira chave.
* [ ] Mesma duração e mesmo Loop Mode em todos os papéis.
* [ ] Espaço entre os corpos.
* [ ] Testado com dois jogadores de verdade (ver [[Testar e resolver problemas|Testar-e-resolver-problemas]]).
