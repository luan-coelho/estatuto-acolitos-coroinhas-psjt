# Missal Romano (CNBB, 2023)

Texto do Missal Romano, 3ª edição típica, tradução da CNBB (2023), dividido conforme o Índice Geral do livro. Use-o para responder perguntas sobre liturgia.

- Para achar uma celebração (domingo, dia, santo, prefácio, Missa ritual), comece por `indice-de-titulos.md`, que dá o arquivo e a página.
- Normas e rubricas estão em `00-introducao/04-instrucao-geral-missal-romano-igmr.md` (cite como "IGMR, n. X") e nas rubricas de `02-ordinario-da-missa/`.
- Para buscar no livro todo, use grep em `*/*.md`. Teste variantes com e sem acento (`acólit`, `acolit`).
- `[p. N]` marca o início de cada página, e o número é o mesmo do livro impresso. Cite a página mais próxima acima do trecho.
- Símbolos: `®` marca o que é próprio da edição brasileira (Missal, p. 14). `✠` é o sinal da cruz, e `℣.`/`℟.` marcam versículo e resposta.
- Nas Orações Eucarísticas e no Ordinário, alguns trechos aparecem duas vezes: primeiro a versão falada, com o texto correto, e depois a versão cantada, que vinha com partitura e ficou fragmentada. Cite sempre a versão falada.
- O texto vem de OCR e pode ter letras trocadas. Ao copiar uma oração ou rubrica, avise quando o trecho parecer errado. Para conferir uma página, gere a imagem com `pdftoppm -f N -l N -png -r 110 ~/Downloads/"Missal Romano (Brasil) 2023.pdf" /tmp/missal-pN` e leia.
