# locator-firmware

Imagens de aplicação para o **Locator** — um aparelho de mão com GPS, LoRa e
Meshtastic, em MicroPython sobre RP2350.

Este repositório existe só para **distribuir updates**. O código-fonte vive
noutro sítio; aqui ficam o manifesto e as imagens já montadas.

## O que é uma "versão", aqui

Uma versão é **uma imagem ROMFS** — a aplicação inteira num bloco só, que o
MicroPython monta em `/rom`. O interpretador (`.uf2`) **não** se actualiza por
WiFi, e isso é deliberado: esta placa não tem duas ranhuras de firmware nem um
gestor de arranque que escolha entre elas, e uma escrita de `.uf2` interrompida
deixa o aparelho a precisar de BOOTSEL e cabo. A aplicação muda muitas vezes,
o firmware muito poucas — o ganho está todo do lado da aplicação.

## Os ficheiros

| ficheiro | onde | para quê |
|---|---|---|
| `manifest.json` | na raiz do ramo `main`, **sempre no mesmo endereço** | é o único endereço que o aparelho pode ter escrito no código |
| `locator-<versão>.romfs` | anexo do release `v<versão>` | a imagem |
| `locator-<versão>.romfs.sig` | anexo do release | a assinatura (ver abaixo) |

O manifesto:

```json
{
  "versao": "1.0.0",
  "data": "2026-12-11",          // a data do COMMIT, nao a de hoje
  "romfs_bytes": 0,             // os numeros reais estao no manifest.json
  "sha256": "…",
  "url": "https://github.com/…/releases/download/v1.0.0/locator-1.0.0.romfs",
  "sig": null,
  "minimo_firmware": "1.29.0",
  "notas": "uma linha, que cabe no ecrã"
}
```

`minimo_firmware` **não é enfeite**: se uma aplicação nova precisar de algo que
só existe num `.uf2` novo, o aparelho tem de recusar o update em vez de o
instalar e morrer no arranque.

## ⚠️ A confiança está na imagem, não no canal

O aparelho faz TLS **sem autenticar o servidor** — não tem autoridades de
certificação a bordo, e arrastar um CA para lá e mantê-lo válido é trabalho sem
fim. Para mapas públicos isso explica-se (não vai credencial nenhuma); para
**código que o aparelho executa**, não.

Por isso a imagem é **assinada**, e o canal pode ser hostil sem que importe:

1. a chave **privada** nunca está neste repositório, nem em nenhum outro;
2. a chave **pública** está em dois sítios no aparelho, e um desacordo entre
   elas **recusa tudo** (ver abaixo);
3. o aparelho só escreve a partição se a assinatura fechar.

⭐ É isso que torna o servidor **descartável**: GitHub hoje, outra coisa amanhã.
E o endereço do manifesto é uma definição no aparelho (`conf.json`), não um
literal — senão mudar de host exigiria um update, que é exactamente o que não se
consegue fazer quando o host dos updates morreu.

### ✅ Desde a v1.1.0 as imagens vão **assinadas**

A chave pública está em [`pubkey.pem`](pubkey.pem). Para verificar à mão:

```sh
openssl dgst -sha256 -verify pubkey.pem \
    -signature locator-1.1.0.romfs.sig locator-1.1.0.romfs
```

⚠️ **O `sig` do manifesto só aparece se a assinatura estiver publicada.** Um
manifesto que aponta para uma assinatura que não existe manda o aparelho
descarregar 1,1 MB para falhar no fim — e, pior, faz parecer que há
verificação. Com `"sig": null` o aparelho **recusa** o update e diz porquê;
nunca se instala "porque não havia nada a comparar".

### A âncora: dois sítios, e um desacordo recusa tudo

A chave pública está em dois lugares no aparelho:

| | um update reescreve? | a app pode reescrever? |
|---|---|---|
| `/ota_pubkey.json`, no sistema de ficheiros | **não** (um update toca na partição) | sim |
| `ota_key`, dentro da imagem ROMFS | **sim** | — |

A do sistema de ficheiros tem precedência, e **se as duas discordarem o
aparelho recusa todos os updates** e di-lo no ecrã (`chave discorda`).
Repoõe-se por cabo.

⭐ Duas cópias que se escolhem em silêncio são dois donos; duas que, ao
discordarem, param tudo e dizem porquê, são um dono com uma testemunha.

⛔ **O que isto ainda não fecha:** a aplicação tem escrita no sistema de
ficheiros, logo uma imagem maliciosa **já instalada** pode substituir a âncora
para o update seguinte. A única cópia que nem a aplicação pode reescrever é
uma congelada no `.uf2` — e essa exige uma build de firmware e um cabo. O que
**está** fechado: um servidor trocado ou uma rede hostil não conseguem pôr uma
primeira imagem no aparelho.

### ✅ A instalação acontece no arranque, e tem volta atrás

Não se reescreve a partição de onde o código está a executar — por isso a
aplicação descarrega, prova e reinicia, e quem instala é o código de arranque:

1. confere outra vez o `sha256` do ficheiro;
2. copia a partição actual para uma cópia de reversão — **antes** de escrever;
3. apaga a partição toda e escreve a imagem nova;
4. lê de volta e confere o `sha256`;
5. reinicia.

Se a aplicação nova não chegar viva ao laço principal em três arranques, a
cópia de reversão volta sozinha. E uma escrita interrompida é detectada no
arranque seguinte (há uma marca no sistema de ficheiros) e recuperada.
## Verificar uma imagem à mão

```sh
sha256sum locator-1.0.0.romfs      # tem de dar o sha256 do manifesto
```

O mesmo número aparece no aparelho em **Definições › About**, calculado sobre
os bytes da imagem (cabeçalho + comprimento), não sobre a partição inteira — a
cauda da partição guarda restos de deploys anteriores e não faz parte da imagem.

## Direitos

© 2026. **Todos os direitos reservados.** As imagens e assinaturas aqui
publicadas existem para que o aparelho se possa actualizar e para que quem o
tenha possa verificar o que instala. Não há licença de uso, cópia ou
redistribuição — o código-fonte é privado.
