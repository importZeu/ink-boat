# Medição de área (densidade de área da mancha)

## O que se mede

A tinta que sai do barco forma uma mancha que **se fragmenta em dezenas de pedaços**. A área é a soma
de todos eles — pegar só o maior subestima a área por um fator grande.

Com a massa da gota (volume da seringa × densidade) e a área:

σ = m / A  [mg/cm²]

## Como a foto vira número

1. Foto de cima, bacia e **régua de aço** no mesmo quadro.
2. Escala: marcar dois pontos de distância conhecida na régua (o programa converte px → cm por foto,
   porque a câmera não fica na mesma posição entre sessões).
3. Região de interesse: recortar a área da bacia (a trena/garrafa costuma ficar fora ou cobrindo
   parte dela).
4. Segmentação: escolher o canal em que a tinta tem mais contraste com a água; o vermelho é o mais
   difícil. Ajustar o limiar olhando a máscara.
5. Correção manual: pintar o que faltou, apagar o que entrou (sombra, reflexo, borda da bacia).
6. Exportar: área total, área por fragmento, número de fragmentos e a escala usada.

## A ferramenta

`software/medidor-html/ink-bolt-medidor.html` — arquivo único, abre com duplo clique, offline.
O manual de uso está em `software/medidor-html/LEIA-ME.md`.

## Fotos de exemplo

- `fotos/mancha/_MG_8206-2000.jpg` — tinta vermelha fragmentada em muitos pedaços, régua na borda
  inferior.
- `fotos/mancha/_MG_8177-2000.jpg` — mesma montagem, mancha de outra cor; o papel branco sob a bacia
  é parte do método (fundo uniforme).

## Cuidados que mudam o resultado

- A câmera tem de ser **perpendicular**: bacia vista de lado vira elipse e a área cresce.
- Fundo uniforme: sombra da parede da bacia entra como "tinta" se o limiar for baixo.
- Esperar o espalhamento **parar** antes da foto; senão a área depende do instante escolhido.
- Régua no quadro, sempre — sem ela a escala de uma foto não vale para a próxima.
