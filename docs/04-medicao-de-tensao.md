# Medição de tensão superficial (gota pendente)

## O princípio

A forma de uma gota pendurada depende do equilíbrio entre gravidade (que estica) e tensão superficial
(que arredonda). Ajustando o perfil de Young–Laplace à silhueta obtêm-se o **número de Bond** e o raio
de curvatura no ápice; com a densidade dos dois fluidos e a escala da imagem, sai a tensão:

γ = (Δρ · g · R₀²) / Bond

## A escala da imagem (`px/mm`)

O que dá a escala é a **agulha**: o diâmetro externo é conhecido (**0,715 mm**) e aparece na foto.

```
px/mm = diâmetro da agulha em pixels ÷ 0,715 mm
```

Nas fotos deste experimento o filete mede **56–60 px**, o que dá **78–84 px/mm**. Se o valor
encontrado for muito diferente disso, a medição da agulha está errada (na prática, o programa já
mediu 228, 359, 510 e 788 px para a mesma agulha — era o halo em volta dela, não o filete).

Se você sabe o valor, **digite** no campo `Pixel scale (px/mm)` e clique em **Use on all images**;
o programa não sobrescreve mais o que foi digitado.

## Passo a passo no software

1. **Preparation**: escolher as fotos (JPEG ou PNG). Ajustar **rotação** (a agulha tem de ficar
   vertical) e **contraste** — dá para aplicar em todas e depois corrigir uma imagem só com
   **Only this image**.
2. **Needle region**: caixa em volta do filete, no meio da agulha. O programa mede a largura na faixa
   de linhas ao longo da imagem inteira — a caixa pode ser estreita, mas não deve encostar na borda.
3. **Pixel scale**: automático quando o campo está vazio; manual (`79`, por exemplo) quando não.
   `Use on all images` aplica a todas.
4. **Drop region**: caixa em volta da gota, com folga — se o contorno encostar na borda da caixa, o
   ajuste está sendo feito sobre uma gota cortada.
5. **Exclude area** (opcional): apagar o **reflexo** dentro da gota, que o detector de borda confunde
   com a superfície. Várias caixas por imagem; só a última fica desenhada.
6. **Analyse**: cada imagem é analisada com a caixa e a escala **dela**.
7. **Copy values**: a tabela vai para a área de transferência em TSV (cola no Excel/Calc/Sheets), com
   uma linha por imagem e o bloco de estatísticas no fim: média, desvio padrão, SD da média (SEM),
   CV [%] e n.

## Validação da montagem

Antes de medir tinta, medir **água destilada** a 23 °C: o esperado é **≈ 72,8 mN/m**. Se a água não
fecha, o problema é calibração ou geometria — não a amostra. Na rodada de 20 fotos de água, uma deu
≈ 66 mN/m e foi descartada: um quadro ruim entre vinte é normal, e a média se faz sem ele (com o
desvio reportado).

## Quando a medida não vale

- Gota quase esférica / fio comprido: Bond mal determinado.
- Reflexo forte dentro da gota sem área excluída: a borda lida é a do reflexo.
- Contorno encostando na borda da caixa: gota cortada.
- Agulha fora de foco ou caixa encostando na borda da imagem: escala errada.

Nesses casos o número existe, mas **não deve ser publicado como resultado**.
