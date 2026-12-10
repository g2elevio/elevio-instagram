# Cadência (a partir de 14/12/2026)

**Um post a cada 4 dias (posta, fica 3 dias sem postar, posta no 5º), alternando carrossel e reel.** Pedido do usuário em 10/12/2026, no lugar do dia sim, dia não.

| Dia | Formato | Hora | Pilar |
| --- | --- | --- | --- |
| Dia 1 | Carrossel | 12h |
| Dia 5 | Reel | 19h |
| Dia 9 | Carrossel | 12h |
| Dia 13 | Reel | 19h |

A sequência não para no fim de semana (ex.: 14/12 carrossel, 18/12 reel, 22/12 carrossel...).

## Variedade (pedido de 10/12/2026)
Evitar que todo post seja "problema, lista numerada, CTA de diagnóstico". Alternar entre formatos:
- **Teste/quiz** (`quiz`): o seguidor responde de cabeça e comenta o resultado.
- **Conversas** (`chat`): situações reais do dia a dia de quem atende, com humor; pode terminar sem venda, só com pergunta.
- **Opinião** (`frase`): uma ideia forte, inclusive contrária ao óbvio ("nem todo negócio precisa de robô").
- **Bastidores sem filtro**: o que deu errado de verdade e o que aprendemos (só fatos reais).
- **Tema claro** (`"tema": "claro"`) em parte dos posts, para o feed não ficar todo igual.
- CTA variado: diagnóstico em no máximo metade dos posts; nos outros, pergunta para comentar ou marcar alguém.
- Não repetir o mesmo formato em dois posts seguidos.

## Estoque (`estoque.yaml`)
- **Carrosséis** são produzidos antes, em lote, e ficam prontos no estoque (meta: 4 ou mais além dos já agendados).
- **Reels** ficam com roteiro, legenda e prévia muda prontos, na fila de narração. A voz é feita no PC com a RTX 3060 **quando der**, em lote (`docs/voz-no-pc.md`).
- Todo reel no calendário tem um **carrossel de reserva** (`reserva:`). Se chegar o horário e o reel ainda não tiver `narracao.wav`, o `publicar.mjs` publica a reserva no lugar e o reel volta para a fila. Assim o ritmo não para se o PC não for ligado.

## Regras
- Stories saíram da cadência por enquanto (só manuais, quando houver algo para mostrar).
- Rodízio de pilares do plano: dor 30%, demonstração 25%, educação 20%, bastidores 15%, oferta 10% (sem oferta com prazo até os sócios definirem uma).
- Reels de 15 a 30 s, gancho nos 2 primeiros segundos. Carrosséis de 5 a 8 slides.
- O calendário cobre duas semanas e é aprovado de uma vez no PR.
