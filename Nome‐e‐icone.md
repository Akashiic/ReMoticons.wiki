# Nome e ícone na roda

O arquivo `.animation.json` só tem o movimento. O nome que aparece na roda e o ícone ficam em dois arquivos opcionais,
na mesma pasta do servidor.

## O nome: `.emote.json`

Um arquivo de texto pequeno, em JSON:

```json
{"name": "Acenar"}
```

* O nome pode ter acento, espaço e maiúsculas (até 64 caracteres). Salve o arquivo em **UTF-8** (o Bloco de Notas
  novo, o VS Code e o Notepad++ já salvam assim).
* Para um emote de carregar no colo, o mesmo arquivo leva `"carry": true` (ver
  [[Emotes de interação|Emotes-de-interacao]]).

## O ícone: `.png`

* **64 x 64 pixels**, fundo transparente, com uns 4 px de margem.
* **Branco puro** (`#FFFFFF`), silhueta chapada. A roda pinta o ícone na cor dela (escuro nas fatias claras, claro na
  fatia destacada); um ícone colorido não consegue clarear.
* Até 64 KB.
* Sem texto na imagem.

## Onde pôr: as duas formas

**1. Ao lado do arquivo, com o mesmo nome** (o mais simples, para um arquivo com um emote só):

```
solo/
├─ acenar.animation.json
├─ acenar.emote.json
└─ acenar.png
```

**2. Com o id do emote, em qualquer lugar da pasta** (para um arquivo com vários emotes, ou para guardar os ícones
juntos):

```
emotes_server/
├─ pacote-danca.animation.json   (tem animation.remoticons.valsa e animation.remoticons.tango)
└─ icones/
   ├─ valsa.png
   ├─ valsa.emote.json
   ├─ tango.png
   └─ tango.emote.json
```

Se existirem os dois, o do **id** vale primeiro. O "ao lado" só vale quando o arquivo de animação tem **um** emote.

## Sem nome ou sem ícone

* Sem `.emote.json`: a roda usa a tradução que o mod tem para alguns ids conhecidos (`wave`, `dance`, `sit`...) ou o
  próprio id.
* Sem `.png`: a roda usa o ícone do mod para esses ids conhecidos, ou a inicial do nome.
