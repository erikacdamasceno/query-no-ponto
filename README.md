# Query no Ponto;

Um jogo no estilo Duolingo para aprender SQL do jeito Oracle.

Você herda a marmitaria da sua vó, e o caderno dela virou um banco de dados. A cada lição você resolve os pedidos da vizinhança com SQL, e a marmitaria cresce: da banca na calçada até a primeira loja.

## Como jogar

Abra o `index.html` em qualquer navegador. Não precisa instalar nada.

- Cada lição tem 7 exercícios: escolher a resposta, completar a lacuna, montar a consulta com blocos, prever o resultado e achar o erro.
- São 3 vidas por lição. Acerto de primeira vale 10 XP, e três acertos seguidos dão bônus.
- Errou? A questão volta no fim da lição para você treinar.
- Teclas 1 a 4 escolhem a resposta e Enter confirma.

## Fase 1 · Fogão de casa

| Lição | Tema |
| --- | --- |
| 1. O caderno sem desconto | NULL, NVL, DUAL e o texto vazio que vira NULL |
| 2. O fechamento do dia | SYSDATE, TRUNC, intervalos de data e TO_CHAR |
| 3. Os campeões do cardápio | ORDER BY, ROWNUM, FETCH FIRST e WITH TIES |
| 4. A conta do mês | COUNT, AVG, GROUP BY, HAVING e LISTAGG |
| 5. Quem pediu o quê | JOIN, LEFT JOIN, a sintaxe (+) e o JOIN que multiplica |

## Como foi feito

- Uma página HTML, com CSS e JavaScript puros, sem bibliotecas.
- Pixel art desenhada em SVG e efeitos sonoros sintetizados na hora com a Web Audio API.
- O progresso (lições concluídas, XP e dias seguidos) fica salvo só no navegador de quem joga.
- Respeita a configuração de movimento reduzido do sistema e funciona no celular.

## Próximos passos

- Fase 2 · Marmitaria do bairro
- Testes automatizados de ponta a ponta
- Caderno da vó: os conceitos aprendidos viram páginas colecionáveis

---

Projeto pessoal de [Érika Damasceno](https://www.linkedin.com/in/%C3%A9rika-damasceno-a717b1144/).
Oracle é marca registrada da Oracle Corporation. Este projeto não tem relação com a empresa.
