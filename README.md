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
2. a chave **pública** está congelada no `.uf2`, que não se actualiza por WiFi;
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

⛔ **E a âncora de confiança ainda não está fechada.** A chave pública viaja
hoje *dentro* da imagem; enquanto for assim, a verificação protege de um
servidor trocado e de rede hostil, mas não de uma imagem que já tenha sido
instalada — uma imagem maliciosa traria a sua própria chave. Fechar a cadeia
exige congelar a pública no `.uf2`, que não se actualiza por WiFi.

### ⚠️ A instalação ainda não existe

O aparelho descarrega e **prova** a imagem, mas escrevê-la na partição exige um
modo de arranque: não se reescreve a partição de onde o código está a executar.
Até lá, instala-se por cabo.
## Verificar uma imagem à mão

```sh
sha256sum locator-1.0.0.romfs      # tem de dar o sha256 do manifesto
```

O mesmo número aparece no aparelho em **Definições › About**, calculado sobre
os bytes da imagem (cabeçalho + comprimento), não sobre a partição inteira — a
cauda da partição guarda restos de deploys anteriores e não faz parte da imagem.
