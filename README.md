# Ink Boat — tensão superficial e mancha de tinta

Experimento de física em que um barquinho colocado na superfície da água é propulsionado pela
**tinta** que sai dele: a tinta se espalha e, como ela tem tensão superficial diferente da água, cria
um gradiente de tensão que empurra o barco (propulsão de Marangoni).

Para o modelo funcionar são precisos dois números medidos, e é isso que este repositório documenta:

1. **Tensão superficial de cada tinta** — medida por **gota pendente** (perfil Young–Laplace), com o
   fork do OpenDrop feito para o grupo.
2. **Densidade de área da mancha** (massa ÷ área) — a tinta que sai do barco forma uma mancha que se
   fragmenta em dezenas de pedaços; a área é a **soma de todos** eles.

## Por onde começar

| Documento | O que tem |
|---|---|
| [O experimento](docs/01-o-experimento.md) | o que é medido, por quê, e o que o modelo precisa |
| [Itens e montagem](docs/02-itens-e-montagem.md) | cada item do aparato, para que serve e por que importa na medida |
| [Tintas e amostras](docs/03-tintas-e-amostras.md) | as tintas usadas, o comportamento de cada uma, validade |
| [Medição de tensão](docs/04-medicao-de-tensao.md) | gota pendente, calibração, passo a passo no software |
| [Medição de área](docs/05-medicao-de-area.md) | bacia, régua, medidor em HTML, densidade de área |
| [Erros e lições](docs/06-erros-e-licoes.md) | sintoma → causa → contorno, do que deu errado |
| [Arquivos](docs/07-arquivos-e-origem.md) | o que está aqui, o que ficou fora e por quê |

## Fotos

As fotos deste repositório são **cópias comprimidas** das originais, escolhidas para documentar o
procedimento:

- `fotos/gota/` — uma foto de cada fluido usada na tensão superficial (esmalte, sabão, nanquim, álcool),
  na resolução original da câmera (5202 × 3464 px), que é o que a calibração em px/mm pressupõe.
- `fotos/mancha/` — fotos da bacia com a mancha de tinta, reduzidas a 2000 px de largura; a régua de
  aço aparece na própria foto e é ela que dá a escala.

Os **originais** (RAW `.CR2` e os PNG de 29 MB) não estão aqui: são a fonte do projeto e ficam no
computador do experimento. Ver [Arquivos](docs/07-arquivos-e-origem.md).

## Software

- **Tensão superficial** — fork do OpenDrop, com rotação/contraste por imagem, régua, calibração por
  agulha e cópia dos resultados em TSV:
  <https://github.com/importZeu/opendrop>
  (o processo, os erros e os números estão no
  [diário de bordo](https://github.com/importZeu/opendrop/blob/feat/rotate-jpeg-copy/DIARIO-DE-BORDO.md)).
- **Área da mancha** — `software/medidor-html/ink-bolt-medidor.html`: um arquivo HTML único, abre com
  duplo clique, funciona offline, com correção manual da segmentação e exportação dos resultados.

## O que ainda não está fechado

- Medida em valor absoluto das tintas: a calibração está consistente e reprodutível, mas quadros com
  reflexo forte ou gota pouco deformada não sustentam uma medida confiável (ver
  [Erros e lições](docs/06-erros-e-licoes.md)).
- Fotos do aparato montado (seringa, agulha, fundo difusor) — a documentação descreve os itens, mas
  esse conjunto de fotos ainda não foi organizado.
