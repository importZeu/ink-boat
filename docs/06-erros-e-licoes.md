# Erros e lições

Registro do que deu errado, com sintoma, causa e contorno. Serve para não repetir e para o relatório
do grupo.

## Na aquisição

| Sintoma | Causa | Contorno |
|---|---|---|
| gota "desaparece" na foto | água transparente em fundo claro | fundo azul atrás da gota |
| tensão dá 66 mN/m numa foto e 72,8 nas outras | quadro ruim (vibração/forma instável) | descartar o quadro e reportar a média com desvio |
| área diferente para a mesma mancha | câmera inclinada / zoom diferente | câmera no teto, perpendicular, mesmo zoom no lote |
| tinta espalha menos que na semana anterior | tinta aberta há dias | abrir o tubo no dia |
| diâmetro da agulha "muda" entre lotes | foco e distância diferentes; agulha medida com halo | refazer a caixa da agulha em cada lote e conferir 78–84 px/mm |

## No software (fork do OpenDrop)

| Sintoma | Causa real | Contorno |
|---|---|---|
| só aceita PNG | filtro por MIME type, que o seletor nativo do Windows ignora | filtros por padrão de nome (`*.jpg`…) |
| pixel scale mostrando 527 080 959 | campo em px/mm, modelo em px/m | converter na leitura |
| zoom/rotação voltando para a imagem 1 | índice zerado no re-render | guardar e limitar o índice |
| caixas de uma imagem aparecendo na outra | fábrica com um valor só para o lote | regiões e escala por imagem |
| "Analyse" não faz nada | exceção engolida dentro do callback | log + diálogo com a causa |
| análise parada em 0 % | `TypeError` na chamada de extração, job esperando para sempre | log no callback e teste da assinatura |
| diâmetro da agulha 4 a 14× maior | recorte do ajuste mais estreito que o filete: media o halo | medir na faixa de linhas ao longo da imagem inteira |
| escala digitada sumindo | preenchimento automático sobrescrevendo | automático só com campo vazio |

## Lições que valem para o próximo experimento

1. **Instrumentar antes de diagnosticar**: sem log, "não funciona" não tem endereço.
2. **Validar contra um valor conhecido** (água, 72,8 mN/m) antes de acreditar em qualquer mudança.
3. **Checar a física do número**: a gota tem de ser maior que a agulha; se a escala diz o contrário,
   a escala está errada.
4. **Reverter é resultado**: tentativas que não se sustentam no dado real devem sair do código, não
   ficar "por garantia".
5. **A aquisição limita mais que o software**: reflexo, gota pouco deformada e vibração não têm
   correção de software que salve.
