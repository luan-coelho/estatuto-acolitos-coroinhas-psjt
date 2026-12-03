# Escalas de serviço

Cada escala mensal fica em `escalas/<ano>/<mês com dois dígitos>-<nome do mês>.html`, por exemplo [`2026/11-novembro.html`](2026/11-novembro.html). Cada mês também tem, ao lado, um arquivo `.md` com o mesmo nome, por exemplo [`2026/12-dezembro.md`](2026/12-dezembro.md). Ele reúne o que vale só naquele mês:

- as missas do mês, com a celebração litúrgica e o número de servidores;
- os pontos de atenção, como a virada do mês e as missas especiais;
- as pendências a confirmar com a Pastoral Litúrgica e com as famílias;
- os recados de disponibilidade e como cada um foi aplicado.

Este arquivo reúne as regras gerais da Coordenação, que valem para todos os meses. Quando o arquivo do mês diz algo diferente, vale o arquivo do mês.

## Missas

- Terças e quintas, às 19:30.
- Domingos, às 7:30 e às 18:30.
- Primeira sexta-feira do mês (Sagrado Coração de Jesus) e primeiro sábado do mês (Imaculado Coração de Maria). Confira o horário do sábado a cada mês: em novembro/2026, foi às 17:00.
- A missa de domingo à noite é sempre às 18:30, mesmo quando a escala da Pastoral Litúrgica indicar outro horário.
- Quando o horário de uma missa ainda não é conhecido, a escala usa 19:30, sem "a confirmar", "manhã" ou "noite".
- A escala da Pastoral Litúrgica do mês indica as missas extras, como Finados, Imaculada Conceição e Natal. Quando uma solenidade cai em dia de missa comum, confira se a missa das 19:30 continua ou se muda de horário.

## Regras de montagem

1. Luan é o coordenador e não entra na lista. Ele só aparece quando ele mesmo indicar, por exemplo como cerimoniário.
2. Missas de semana levam 2 servidores e, quando possível, 3. Missas especiais, como Finados, podem levar mais:

   | Servidores | Funções |
   |---|---|
   | 2 | Missal, Microfone/Credência |
   | 3 | Missal, Microfone, Credência |
   | 4 | Missal, Microfone, Turíbulo, Naveta |

3. Missas solenes (domingos e solenidades, como Todos os Santos, Imaculada Conceição e Natal) seguem a procissão de entrada e a liturgia eucarística:
   - Cruz, levada por coroinha ou acólito;
   - Turíbulo, de preferência com acólito;
   - Naveta;
   - duas Tochas do mesmo tipo: dois coroinhas ou dois acólitos.
4. Quem leva a cruz e as tochas assume o altar no ofertório e na preparação do altar:

   | Servidores | Funções |
   |---|---|
   | 5 | Missal/Tocha, Microfone/Cruz, Turíbulo, Naveta, Credência/Tocha |
   | 6 | Missal/Tocha, Microfone, Turíbulo, Naveta, Credência/Tocha, Cruz |
   | 7 | Missal, Microfone, Turíbulo, Naveta, Credência/Cruz, Tochas (par) |
   | 8 | Missal, Microfone, Turíbulo, Naveta, Credência, Cruz, Tochas (par) |

5. Com 5 servidores ou mais, não se usa `<Ministro>` na cruz. Abaixo disso, a cruz fica com `<Ministro>`. Nesse caso a escala traz a linha `<Ministro>` com a função Cruz, e os servidores mantêm tochas e credência: com 4, Missal/Tocha, Microfone/Credência/Tocha, Turíbulo e Naveta.
6. Turíbulo somente com quem já recebeu treinamento. Entre os coroinhas, Maria Paula e Pedro Henrique já têm treinamento. Atualize esta regra quando outro coroinha for treinado.
7. Consulte a escala da Pastoral Litúrgica e, quando possível, escale os filhos nas mesmas datas das mães. Não é obrigatório.
8. Respeite as disponibilidades informadas. Quem não informou pode ser distribuído livremente. Uma confirmação da própria pessoa ou da família vale mais que o recado geral.
9. Distribua de forma equilibrada, para dar oportunidade a todos: em geral, 3 ou 4 missas por pessoa no mês. Disponibilidade não é obrigação: quem pode todas as quintas ou todos os domingos de manhã não precisa ser escalado em todos.
10. Evite dias de missa seguidos, como terça e quinta, domingo e terça ou quinta e domingo. Vale a exceção quando a própria pessoa ou a família pede as datas. A regra vale também na virada do mês: quem serviu no último dia de missa do mês anterior evita o primeiro dia do mês seguinte.
11. Faça rodízio de funções. A mesma pessoa não repete a função em dois serviços seguidos e, sempre que possível, não a repete no mês. Em funções combinadas, como Missal/Tocha, vale a função do altar. Na virada do mês, confira a última função de cada um no mês anterior. Confira também todas as funções do mês anterior, pela escala final em PDF: cada um deve passar, sempre que possível, por funções que não fez nele.
12. Quem só serve em dias de semana alterna as semanas quando possível. Se só houver dias de semana disponíveis, pode servir em semanas seguidas.
13. A Coordenação revisa a escala e decide as exceções. O que ela confirmar prevalece sobre estas regras.

## Formato

- O modelo segue o docx das escalas anteriores. O título fica em verde: "PASTORAL DOS ACÓLITOS E COROINHAS - PSJT" e "ESCALA DO MÊS DE …/ano".
- O vitral de São Judas Tadeu aparece no alto de todas as páginas, e a logo da paróquia fica acima do título. As duas imagens estão em [`assets/`](assets/).
- Cada dia tem um cabeçalho em vermelho com a data e a celebração litúrgica, por exemplo "08/11/2026 - XXXII Domingo do Tempo Comum".
- Colunas: horário, Coroinha e Função. Os títulos "Coroinha" e "Função" ficam em negrito, e a coluna Função fica centralizada.
- Cada nome leva o selo **A** (acólito) ou **C** (coroinha).
- Depois da tabela vêm as nove Orientações do docx, com o título e os rótulos em vermelho.
- Durante a revisão, a escala tem um quadro de pendências e uma tabela de conferência por pessoa. A versão final e o PDF saem sem esses dois.
- Se a escala sair depois do início do mês, as missas que já aconteceram ficam no HTML só como registro. O PDF enviado aos servidores começa na próxima missa.
- O PDF é impresso a partir do HTML em A4, em fluxo contínuo e sem espaço em branco entre os dias. Uma missa pode continuar na página seguinte, mas o cabeçalho do dia e a linha do horário nunca ficam sozinhos no fim da página. O PDF não é guardado no repositório.

## Membros

| Nome | Tipo | Responsável | Preferência |
|---|---|---|---|
| Allana | Acólito | — | Domingos de manhã |
| Douglas | Acólito | — | Qualquer dia, menos sexta-feira |
| João Pedro | Acólito | — | Domingos à noite |
| José Antônio | Acólito | — | Domingos de manhã |
| Lucas | Acólito | — | Só meio de semana |
| Miguel | Acólito | — | Dois dias no mês, sempre junto com o irmão José Antônio |
| Pedro Luciano | Acólito | — | Quintas-feiras à noite |
| Pedro Miguel | Acólito | Charlene | Domingos de manhã; de preferência com Ana Júlia |
| Pietro | Acólito | Fernanda | Meio de semana sem problema |
| Sara | Acólito | — | Informa as datas a cada mês |
| Vitória | Acólito | Laís Dias | Terças e domingos, manhã ou noite |
| Aline | Coroinha | Flávia | Domingos às 18:30, nas datas informadas |
| Ana Júlia | Coroinha | Charlene | De preferência com Pedro Miguel |
| Eliza | Coroinha | Dandara | Fins de semana; por ser pequena, só Microfone ou Naveta, sem a Cruz |
| Luiz Gustavo | Coroinha | Ananda | Domingos à noite, junto ou revezando com Pedro Henrique |
| Magno | Coroinha | Juliana | Terças e domingos de manhã |
| Maria Paula | Coroinha | Rosilene | Quintas e domingos, manhã ou noite |
| Milene | Coroinha | — | Domingos de manhã |
| Pedro Henrique | Coroinha | Ananda | Domingos à noite, junto ou revezando com Luiz Gustavo |
| Pedro Oliveira | Coroinha | Luana | Pede datas específicas a cada mês |
| Sofia | Coroinha | Angela | Domingo de manhã e uma missa fixa na semana (veja abaixo) |
| Yan | Coroinha | — | Não informou |
| Yasmim | Coroinha | — | Não pode aos domingos de manhã |

Luan é acólito e coordenador, e fica fora da lista.

## Famílias e caronas

- Charlene (Pedro Miguel e Ana Júlia), Laís Dias (Vitória) e Angela (Sofia) são amigas e revezam as caronas. De preferência, esses quatro servem juntos.
- Angela não tem carro. De preferência, Sofia fica na mesma missa que Vitória, Ana Júlia ou Pedro Miguel. Quando Angela confirma, Sofia pode servir sem essa carona.
- Sofia serve no domingo de manhã. Na semana, só uma missa: terça ou quinta, sempre o mesmo dia, uma semana sim e outra não. Na terça, combine com Vitória.
- Miguel e José Antônio são irmãos. Miguel só serve na mesma missa que José Antônio.
- Mães que servem na Pastoral Litúrgica: Charlene, Laís Dias, Ananda e Luana.
