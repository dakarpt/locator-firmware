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

### ⛔ Estado actual: `"sig": null`

A verificação de assinatura **ainda não está escrita** (é a fase 5 do plano), e
por isso o campo vem `null` — dito, não omitido.

Enquanto for `null`, a regra do lado do aparelho é: **instala-se se e só se a
assinatura fechar.** Sem `sig`, o update **recusa-se e diz porquê**; nunca se
instala "porque não havia nada a comparar". Até lá o manifesto serve para
**avisar que há versão nova**, e não para instalar nada.

## Verificar uma imagem à mão

```sh
sha256sum locator-1.0.0.romfs      # tem de dar o sha256 do manifesto
```

O mesmo número aparece no aparelho em **Definições › About**, calculado sobre
os bytes da imagem (cabeçalho + comprimento), não sobre a partição inteira — a
cauda da partição guarda restos de deploys anteriores e não faz parte da imagem.
