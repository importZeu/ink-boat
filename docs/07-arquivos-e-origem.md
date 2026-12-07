# Arquivos e origem

## O que está neste repositório

```
README.md
docs/                      esta documentação
fotos/gota/                uma foto por fluido, resolução original (5202 × 3464 px)
fotos/mancha/              fotos da bacia com a mancha, 2000 px de largura
software/medidor-html/     medidor de área (HTML único) + manual
LICENSE                    licença da documentação e das fotos
```

## O que ficou de fora (e por quê)

| Arquivo | Onde está | Tamanho | Motivo |
|---|---|---|---|
| RAW `.CR2` das fotos | computador do experimento (`INKBOAT/fotos/`) | ~25 MB cada | fonte original; não é legível no GitHub e não pode ser modificado |
| PNG da gota usados na medida | `INKBOAT/dados/tensao-superficial-png/` | ~29 MB cada, 46 arquivos | resolução original; aqui está uma amostra em JPEG |
| JPEG das manchas | `INKBOAT/dados/01_jpeg/` | ~25 MB cada | aqui estão versões de 2000 px |
| Vídeos do espalhamento | `INKBOAT/videos/` | — | material bruto de vídeo, fora do escopo deste repositório |
| Diário de bordo interno e artigos | `INKBOAT/arquivos e refs/` | — | contém anotações internas do grupo |

## Nomes dos arquivos

Os nomes são os **originais da câmera** (`_MG_8213` = foto 8213 do cartão). Não renomear: é o que
liga a foto ao registro do dia e ao arquivo de resultados.

## Como regenerar as cópias comprimidas

Os JPEG daqui foram gerados a partir dos originais com OpenCV, qualidade 90 (gota) e 88 com largura
2000 px (mancha). Qualquer mudança de compressão **não altera a escala em px/mm** porque o número de
pixels da gota é mantido; só a mancha foi reduzida, e ela é medida com a régua da própria foto.

## Software

- Medidor de área: `software/medidor-html/ink-bolt-medidor.html` — escrito para este projeto (sem
  cabeçalho de licença; o autor decide o que fazer com ele).
- Tensão superficial: fork do OpenDrop em <https://github.com/importZeu/opendrop> (GPLv3, herdada do
  projeto original).
