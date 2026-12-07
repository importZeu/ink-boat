# Medidor de área de manchas — Ink Bolt

Ferramenta interativa em **um único arquivo HTML**. Abre com duplo clique, funciona
offline, sem servidor e sem nenhuma dependência externa (JavaScript puro + canvas).

```
software/medidor-html/ink-bolt-medidor.html
```

## Como usar (fluxo mínimo)

1. **+ Imagens** (ou arraste as fotos para a área central) — aceita JPEG/PNG.
2. **Recorte (R)**: arraste um retângulo sobre a mancha. Só o que está dentro é
   processado — mais rápido e evita a trena, a bancada e a garrafa.
3. **Canal e contraste**: escolha o canal que melhor separa a tinta e ajuste
   estiramento/gama. Em tinta fraca isso muda tudo.
4. **Binarização**: Otsu automático, ou desmarque e use o limiar manual.
5. **O que entra na conta**: veja os contornos na vista *Sobreposição*, clique nos
   componentes para incluir/excluir, corrija com pincel (B) e borracha (X).
6. **Escala (E)**: clique 2 pontos sobre a trena e digite a distância real em cm.
   Cada imagem guarda a sua escala. **Copiar anterior (C)** replica pontos e cm
   quando a câmera não se moveu.
7. **Exportar CSV** — todas as imagens; **Exportar contorno** — PNG da imagem ativa
   com o contorno e os números desenhados; **Salvar sessão** — JSON com recortes,
   calibrações, parâmetros e edições.

Atalhos completos: tecla **H** dentro do app.

## Novidades da versão 1.13

**Histerese (folga do limiar).** Slider novo na seção 3, para o caso em que a ferramenta pega a
**borda** do fragmento e deixa o **miolo** de fora — aquela máscara em forma de anel.

Funciona com dois limiares: o limiar normal define as **sementes** (o que é forte, na prática a
borda) e a **folga** define até onde a região pode crescer (o miolo mais fraco). Só entra componente
que tem semente dentro — então o fundo, que nunca tem semente, fica fora mesmo com a folga grande.

Diferença em relação a *Preencher fragmento*: a histerese **não dilata nada**. A área cresce só até
onde existe sinal, e não funde fragmentos vizinhos. Para o caso do anel, prefira ela.

> [!note] Se o miolo não entrar, suba a folga
> A folga é medida no cinza **depois** do estiramento, então o valor útil costuma ser maior do que a
> diferença de tom original. Testado em caso sintético: folga 80 levou a área de 1.300 px (só a
> casca) para 15.373 px (disco inteiro, contra 15.394 px reais).

## Novidades da versão 1.12

**Preencher fragmento (fechar borda).** Slider novo na seção 3, para o caso em que a cor pega a
**borda** do fragmento mas não o **miolo** — aquele anel verde em volta de um centro vazio.

Ele dilata `r` px para fechar a borda, preenche só o que ficou **cercado**, erode de volta e une com
a máscara original (nunca remove tinta). Use o menor valor que feche: comece em 1.

> [!warning] Se o número de fragmentos cair muito, você fundiu peças
> Numa foto com pedaços encostados, `r=1` já fundiu 13 → 6 fragmentos e a área subiu +63 %. Numa
> imagem de blobs grandes com miolo escuro, é exatamente o que se quer. Sempre confira a vista
> Sobreposição e o número de fragmentos.

> [!tip] Antes, tente a cor
> Se o miolo tem cor própria, ponha uma segunda caixa **Amostra + cor** sobre ele: o classificador
> passa a aceitar as duas cores e o miolo entra sem morfologia. `preencher` é para quando o miolo
> varia demais para amostrar.

## Novidades da versão 1.11

**Suavizar a curva do contorno.** Dois sliders novos na seção 3:

| Slider | O que faz | A área muda? |
|---|---|---|
| **Suavizar curva (cantos)** 0–4 | arredonda os cantos do traçado | **não** |
| **Simplificar curva (desenho)** 0–6 px | reduz o número de vértices | **não** |

A área continua vindo da contagem de pixels da máscara — mexer nesses dois só muda o desenho e o
perímetro (que cai ~20 %, porque o traçado deixa de percorrer a escada de pixels).

> [!warning] O contorno "entrando para dentro" é da MÁSCARA, não do desenho
> Tentei corrigir isso suavizando a máscara, e as duas opções foram medidas e rejeitadas: a
> **abertura** destruiu o filme (81.906 → 21.066 → 470 px) porque as manchas são finas; o
> **fechamento** inflou a área em **+54 %** porque funde fragmentos vizinhos. Então o entalhe
> verdadeiro continua lá — para removê-lo, use o pincel/borracha ou ajuste o limiar/canal.

## Novidades da versão 1.10

**Estiramento mínimo e máximo ambos em 0–99.** Antes os dois eram faixas separadas (0–49 e 51–100),
o que impedia cruzar os valores. Agora os dois vão de 0 a 99, e se você cruzar um, o outro
acompanha — o cálculo nunca recebe `lo > hi`.

Por que 99 e não 100: percentil 100 é o pixel mais claro da imagem, então um único ponto de ruído
definiria o branco. Com 99 esse outlier é cortado.

## Novidades da versão 1.9

**Denoise muito mais forte.** Antes ele medianizava só a **luminância** — e como as tintas coloridas
são medidas no canal de **saturação**, o ruído de cor passava intacto. Agora a mediana é aplicada
**em cada canal (R, G, B)** e o slider vai até **300**, com passes encadeados:

| slider | o que faz | ruído medido |
|---|---|---|
| 100 | 1 passe | −65 % |
| 200 | 2 passes | −76 % |
| 300 | 3 passes | −81 % |

Custo: ficou mais lento (até ~2,7 s num recorte de 1,7 MP). Se travar o ajuste, use recorte menor.

**Saturação até 4,00** (era 2,00). Mas atenção: o ganho não é monotônico — na foto vermelha a área
medida foi 81.906 px com 1×, 95.966 com 2×, 105.693 com 3× e **84.871 com 4×**. Passar de ~3×
começa a estourar canais. 4× é para caso extremo, não para o dia a dia.

## Novidades da versão 1.8

**Copiar e colar filtros entre imagens.** Na seção 2, três botões:

| Botão | O que faz |
|---|---|
| **Copiar filtros** | guarda o tratamento da imagem atual |
| **Colar** | aplica esse tratamento na imagem atual |
| **Todas** | aplica em todas as imagens carregadas de uma vez |

Viaja o **tratamento**: os 8 ajustes de foto, canal, estiramento, gama, inversão, limiar, modo de
seleção e área mínima. **Não** viajam a escala, a massa, as regiões e as edições de máscara — essas
são de cada foto, e herdar a escala de outra imagem daria erro silencioso.

A área de transferência fica dentro da sessão (não usa o clipboard do sistema) e é salva junto com
o JSON da sessão.

## Novidades da versão 1.7

**Ensinar a cor em vez de acertar o limiar.** Dois botões novos na seção 1:

| Botão | O que faz |
|---|---|
| **Amostra + cor** | arraste uma caixa **sobre a tinta** — essa cor passa a ser somada |
| **Amostra − cor** | arraste uma caixa **sobre o que não é tinta** (fundo, sombra, trena) |

Com as duas, a segmentação passa a ser **por cor**, e não por limiar: o software compara
cromaticidade e saturação das suas amostras, o que **não depende do brilho** — resolve o caso da
luz desigual sem você ficar caçando o limiar certo. As caixas de amostra não limitam a área; elas só
ensinam. Se você usar **só** a caixa de amostra (+), ela já serve de área de busca.

Em modo cor o slider de limiar vira **confiança mínima** (150 = 59 %). Se a máscara vier vazia,
**baixe** a confiança — não é o modelo que quebrou.

> [!note] Amostra justa, resultado melhor
> A caixa ensina tudo o que está dentro dela, inclusive o fundo. Quanto mais justa sobre a tinta,
> melhor a separação.

## Novidades da versão 1.6

**Erro "offset is out of bounds" corrigido.** Ele aparecia principalmente depois de usar o **laço**:
o laço grava vértices fracionários e as duas contas de caixa envolvente arredondavam de formas
diferentes, deixando o buffer da foto 1 px maior que a máscara. Agora existe uma única fórmula.

**Botão "↻ Atualizar cálculo"** (seção 1). Relê o recorte do arquivo, descarta os caches e refaz a
área do zero, mostrando o tempo gasto. Use quando o cálculo parecer travado ou aparecer erro.

## Novidades da versão 1.5

**Pincel com sinal.** O pincel pinta (**+**) e, segurando `Alt`, borra (**−**) sem trocar de
ferramenta. Um selo ao lado do cursor mostra o modo em uso: quadradinho azul com **+**, vermelho
com **−**.

**Botão "Inverter área".** Em destaque na seção 3 (e tecla `I`): troca o que entra na conta entre a
área **clara** e a **escura**. Use quando a área medida parecer a do fundo em vez da tinta.

**Histórico de edições.** A lista mostra as 5 últimas edições; `Z` desfaz uma por vez, até 60
edições atrás.

**Duplo clique no deslizador** devolve o valor padrão — vale para todos os sliders (contraste,
gama, limiar, pincel, denoise…).

## Novidades da versão 1.4

**Ajustes com preview imediato.** Arrastar qualquer slider de ajuste agora redesenha a foto na
hora, sem esperar a segmentação. A máscara verde é atualizada em seguida, quando você solta.

**Denoise e over-sharp.** Dois sliders novos na seção 2:

| Filtro | O que faz | Efeito na área |
|---|---|---|
| **Denoise** (mediana 3×3) | tira ruído de grão antes de tudo | reduz fragmentos falsos (medido: 48 → 43 fragmentos, −5 % de área) |
| **Nitidez / over-sharp** | realça borda com halo, como no DarkTable | **altera** a área, para mais ou para menos, conforme a tinta |

Ambos vão para o CSV nas colunas `denoise` e `sharp`, então a comparação entre fotos fica auditável
— se uma foto foi medida com sharp 100 e outra sem, isso aparece na planilha.

## Novidades da versão 1.3

**Laço livre.** Tecla **L** (ou os botões **+ Laço** / **− Laço**): clique nos vértices do contorno
e dê duplo clique para fechar. Com `Alt` o laço subtrai. Serve para seguir o contorno irregular da
mancha em vez de aproximá-la por retângulos; `Esc` cancela um laço em construção.

**Importar massas (CSV).** Na seção 7, o botão **Importar massas** lê um arquivo com duas colunas
`nome_do_arquivo;massa_mg` e preenche a massa de todas as imagens de uma vez — é o que faltava para
a densidade de área sair pronta no CSV.

## Novidades da versão 1.2

**1. Ajustes da foto (seção 2, antes do canal).** Brilho, contraste, saturação, gama, temperatura,
contraste local e **nivelar iluminação**. São aplicados no RGB da foto, não no canal de cinza, e
aparecem na vista *Original*. O nivelamento remove o gradiente de sombra da bacia — é o ajuste que
resolve a falta de padronização da luz.

**2. Regiões com soma e subtração (seção 1).** Desenhe quantos retângulos quiser: **+ Região** soma,
**− Subtrair** (ou `Alt` ao arrastar) subtrai. A área final é a união das somas menos as
subtrações — o mesmo modelo da ferramenta de área do Photoshop. A lista mostra cada região e
permite remover uma por vez.

**3. Física (seção 7).** Informe a **γ da tinta** (medida na gota pendente) e o medidor calcula:

| Grandeza | Fórmula |
|---|---|
| Δγ (teto do gradiente) | γ_água − γ_tinta |
| Densidade de área | massa ÷ área |
| Re | U·ℓ/ν, com ν = 10⁻⁶ m²/s |
| Pe_s | U·L/D_s, com L = ℓ/2 |
| δ (camada de gradiente) | L·Pe_s^(−1/2) |

γ da água (72,3 mN/m a 23 °C) e D_s são constantes globais; U e ℓ são opcionais (sem eles, Re e
Pe_s ficam vazios). Todas essas colunas vão no CSV.

> [!tip] CSV ampliado
> Além das colunas antigas, a exportação traz `gamma_tinta_mN_m`, `delta_gamma_mN_m`,
> `velocidade_cm_s`, `comprimento_cm`, `re`, `pe_s`, `delta_mm` e `n_regioes`.

## Decisões que valem saber

- **Ponto de partida por tinta** (verificado nesta série de fotos):

  | Tinta | Canal | Inverter | Limiar inicial |
  |---|---|---|---|
  | Vermelho / magenta | Saturação | não | ~150 |
  | Azul | Saturação | não | ~165 |
  | Preto | Luminância | **sim** | ~150 |

  O limiar automático (Otsu) só funciona com recorte justo sobre a mancha; em recorte largo ele
  divide "bandeja × resto" e pega a sombra. Na dúvida: desmarque o Otsu e suba o limiar olhando a
  vista **Sobreposição** até o fundo ficar limpo e as manchas bem contornadas.
- **O seletor “Preset por tinta” aplica a tabela acima de uma vez** (canal, inversão, limiar e
  seleção por fragmentos). O botão **Todas** replica no lote inteiro — use só quando todas as
  fotos abertas forem da mesma tinta.
- **A tinta preta precisa de "Inverter"**: ela é mais escura que a água, então sem inverter a
  máscara seleciona o fundo e a tinta aparece como buraco.
- **Sem recorte, nada é processado.** Numa foto de 18 MP a análise da imagem inteira
  leva segundos e a segmentação pegaria a bancada toda. O botão "Processar imagem
  inteira" existe para quando você realmente quiser isso.
- **Dois canais extras além dos cinco pedidos**: `Saturação` e `Croma R−G`. Eles são
  invariantes à iluminação — na foto do vermelho a bandeja tem um gradiente de sombra
  e qualquer limiar de intensidade pegava a sombra; com saturação a máscara adere
  às manchas.
- **Perímetro** é a soma dos contornos de todos os fragmentos. Para um filme
  fragmentado é uma grandeza geométrica, não física.
- **CSV** com `;` e vírgula decimal (abre direto no Excel em português).
- **Sessão** guarda as edições como *traços* (pontos), não como bitmap: o JSON fica
  com poucos KB mesmo com 20 fotos. Ao reabrir, carregue o JSON e depois as mesmas
  imagens — os parâmetros são reaplicados pelo nome do arquivo.

## Arquitetura (pensando em vídeo)

O arquivo é dividido em módulos. O importante é a separação:

- **`Core`** — análise **pura**, sem nenhuma referência a DOM/canvas. A entrada é um
  *frame* `{data: RGBA, width, height, offsetX?, offsetY?}` e os parâmetros
  (região, canal, contraste, limiar, escala, edições); a saída é máscara, contornos
  e medições. É a função que você vai chamar por frame de vídeo.
- **`Source`** — abstração da fonte de imagem. Hoje `fromFile()`; `fromFrame()` já
  existe para quando a origem for um `<video>`/frame capturado.
- `App` (estado), `View` (zoom/pan/desenho), `Tools` (ponteiro), `UI`, exportação.

Para processar vídeo depois: capture o frame em `ImageData`, chame
`INK.Core.analyze(frame, params)` e leia `areaPx` / `contornos`. O `offsetX/offsetY`
permite passar só o recorte (muito mais rápido que o frame inteiro).

## Testes

`testes/*.js` são scripts para colar no console do navegador (ou rodar via
automação) que validam o núcleo contra formas de área conhecida: quadrado
(10.000 px e perímetro 396), dois componentes, cruz, filamento de 1 px, anel com
buraco, grade de 144 fragmentos, além do pipeline completo numa foto real.

`window.INK` expõe `Core`, `App`, `View`, `UI`, `Source` e as operações principais
para depuração.
