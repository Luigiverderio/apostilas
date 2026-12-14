---
tipo: modulo
assunto: clustering
parte: base
modulo: 2
concluido: false
tempo_leitura: 10
tags: [clustering]
anterior: "[[Módulo 1 - O que é clustering]]"
proximo: "[[Módulo 3 - K-means]]"
criado: 2026-12-14
---
# Módulo 2 - Dados, atributos e distância

> ⏱ **Tempo de leitura:** cerca de 10 min

Mapa: [[Apostilas/Clustering/Introdução|Introdução]] · anterior: [[Módulo 1 - O que é clustering]] · próximo: [[Módulo 3 - K-means]]

> [!abstract] Ao final deste módulo, você será capaz de
> representar elementos como vetores de atributos, explicar as principais medidas de distância, entender por que a escala dos dados altera o resultado e saber quando e como normalizar.

## Por que isto importa
No módulo anterior, vimos que clustering agrupa elementos "parecidos". Para um computador, porém, "parecido" não significa nada até ser transformado em um número. Antes de qualquer algoritmo, é preciso responder duas perguntas: como descrever cada elemento com números e como medir quão diferentes dois elementos são. Essas duas decisões costumam influenciar o resultado final mais do que a escolha do algoritmo, e é aqui que a maior parte dos erros práticos acontece.

## Elementos como vetores
Em clustering, cada elemento a ser agrupado, seja um aluno, um cliente ou uma imagem, é chamado de **observação** ou **amostra**. Cada característica medida sobre ele é um **atributo**, também chamado de **variável** ou, no jargão de aprendizado de máquina, **feature**. Os dados costumam ser organizados em uma tabela em que cada linha é uma observação e cada coluna é um atributo.

Se cada aluno é descrito por três atributos, por exemplo número de submissões, tempo médio até acertar e taxa de erros de compilação, então cada aluno pode ser visto como uma lista de três números, como (42, 15.3, 0.21). Em matemática, essa lista se chama **vetor**, e o conjunto de todos os vetores possíveis forma um **espaço de atributos**. Com dois atributos, cada aluno é um ponto em um plano; com três, um ponto no espaço; com vinte, um ponto em um espaço de vinte dimensões, que não conseguimos visualizar mas que se comporta, matematicamente, do mesmo modo.

Essa representação geométrica é a chave para entender clustering. Agrupar elementos parecidos passa a significar encontrar pontos que estão próximos uns dos outros nesse espaço.

> [!termo] Feature
> Cada atributo numérico usado para descrever uma observação. Escolher e construir boas features é chamado de *feature engineering*.

## Medindo a distância
Uma **medida de distância** é uma função que recebe dois vetores e devolve um número que indica quão diferentes eles são: zero para vetores idênticos e valores maiores para vetores mais distantes. Existem várias, e cada uma captura uma noção diferente de diferença.

A mais usada é a **distância euclidiana**, que corresponde à distância em linha reta, a mesma que você mediria com uma régua. Para dois pontos, ela é a raiz quadrada da soma dos quadrados das diferenças em cada atributo. Por elevar as diferenças ao quadrado, ela dá muito peso a atributos em que a diferença é grande.

A **distância de Manhattan** soma as diferenças absolutas em cada atributo, sem elevar ao quadrado. O nome vem da ideia de andar entre dois pontos em uma cidade com ruas em grade, onde não é possível cortar caminho na diagonal. Ela é menos sensível a valores extremos do que a euclidiana.

A **distância do cosseno** ignora o tamanho dos vetores e olha apenas para a direção deles. Dois vetores que apontam na mesma direção têm distância zero, mesmo que um seja muito maior do que o outro. Ela é muito usada em textos, em que importa a proporção entre palavras, e não o tamanho do documento.

> [!example] Exemplo
> Considere dois alunos: o aluno A fez 10 submissões, 8 delas corretas; o aluno B fez 100 submissões, 80 delas corretas. Pela distância euclidiana sobre os vetores (10, 8) e (100, 80), eles são muito diferentes, porque B trabalhou muito mais. Pela distância do cosseno, eles são idênticos, porque a proporção de acertos é a mesma. Qual das duas é "correta" depende do que você quer agrupar: volume de trabalho ou padrão de desempenho.

> [!pense] Pense
> Se você quisesse agrupar músicas pelo estilo, usando como atributos a quantidade de vezes que cada instrumento aparece, faria sentido que uma música longa ficasse "longe" de uma curta só por ter mais notas? Que distância você escolheria?

## O problema da escala
Considere agrupar alunos por dois atributos: o tempo total na plataforma, medido em minutos, que varia entre 0 e 5.000, e a taxa de acerto, que varia entre 0 e 1. Ao calcular a distância euclidiana, uma diferença de 100 minutos contribui com 10.000 para a soma dos quadrados, enquanto a maior diferença possível na taxa de acerto contribui com no máximo 1. Na prática, o algoritmo estaria agrupando apenas pelo tempo, e a taxa de acerto seria ignorada.

Isso não acontece porque o tempo é mais importante, mas apenas porque foi medido em uma unidade que gera números maiores. Se o tempo estivesse em horas, o resultado mudaria. Esse é um dos erros mais frequentes em clustering, e ele é silencioso: o algoritmo roda normalmente e produz grupos, só que grupos que refletem a unidade de medida, e não a estrutura dos dados.

A solução é colocar os atributos em escalas comparáveis antes de calcular distâncias, processo chamado de **normalização** ou **padronização**. A forma mais comum é a **padronização z-score**: de cada valor, subtrai-se a média do atributo e divide-se pelo desvio padrão. Depois disso, todos os atributos ficam com média zero e desvio padrão um, e uma diferença de "um desvio padrão" passa a pesar o mesmo em qualquer atributo. Outra opção é a **normalização min-max**, que reescala cada atributo para o intervalo entre 0 e 1. Ela é simples, mas muito sensível a valores extremos: um único aluno com 50.000 minutos comprime todos os outros perto de zero.

```python
from sklearn.preprocessing import StandardScaler

X_padronizado = StandardScaler().fit_transform(X)
```

Vale notar que padronizar também é uma escolha, e não uma regra automática. Ao padronizar, você está dizendo que todos os atributos devem ter a mesma influência. Se houver uma boa razão para que um atributo pese mais, isso pode ser feito deliberadamente, multiplicando-o por um peso depois da padronização.

> [!atencao] Atenção
> Atributos com distribuição muito assimétrica, como tempo ou contagem de submissões, em que a maioria tem valores baixos e poucos têm valores enormes, costumam se beneficiar de uma transformação logarítmica antes da padronização. Sem isso, os poucos valores extremos dominam a distância.

## Quais atributos usar
Talvez a decisão mais importante de todo o processo seja escolher quais atributos entram na análise, porque o algoritmo só pode encontrar grupos nas dimensões que você lhe der. Se você agrupar alunos apenas por atributos de volume, como número de submissões e tempo na plataforma, vai encontrar grupos de "muito ativo" e "pouco ativo". Se incluir atributos de estratégia, como intervalo entre submissões, pode encontrar grupos de "tentativa e erro" e "pensa antes de submeter".

Uma suposição comum é a de que incluir mais atributos sempre ajuda, já que mais informação pareceria melhor. Na prática, atributos irrelevantes adicionam ruído às distâncias e podem esconder a estrutura que existe nos atributos relevantes. Atributos muito correlacionados entre si, como "número de submissões" e "número de submissões com erro", acabam contando a mesma informação duas vezes e dando a ela peso dobrado. Bons atributos são poucos, interpretáveis e alinhados com a pergunta da pesquisa.

> [!aprofundamento]- Aprofundamento (opcional): a família de distâncias de Minkowski e a distância de Mahalanobis
> As distâncias euclidiana e de Manhattan são casos particulares da **distância de Minkowski** de ordem p, definida como a raiz p-ésima da soma das diferenças absolutas elevadas a p. Com p igual a 1, obtém-se Manhattan; com p igual a 2, euclidiana; e, quando p tende ao infinito, obtém-se a distância de Chebyshev, que considera apenas a maior diferença entre atributos.
>
> A **distância de Mahalanobis** leva em conta a correlação entre os atributos. Ela equivale a transformar os dados de modo que os atributos fiquem descorrelacionados e com variância um e, então, calcular a distância euclidiana. Por isso, resolve ao mesmo tempo o problema de escala e o de atributos redundantes, ao custo de exigir uma boa estimativa da matriz de covariância.

## Como falar sobre isso
Em uma conversa técnica, você vai ouvir perguntas como "você padronizou as features?", "qual métrica de distância você usou?" ou "essas variáveis não estão muito correlacionadas?". Dizer que um atributo "domina a distância" significa que ele, por estar em uma escala maior, está determinando sozinho o agrupamento. A expressão "espaço de features" é usada para falar do espaço geométrico em que os dados vivem, e "pré-processamento" designa todas as transformações feitas antes do algoritmo, como padronização, transformação logarítmica e seleção de atributos.

## Síntese
Para agrupar, cada observação é representada como um vetor de atributos, e a semelhança entre observações é medida por uma distância. A distância euclidiana é a mais comum, a de Manhattan é mais robusta a extremos e a do cosseno compara proporções, ignorando o tamanho. Como as distâncias somam contribuições de todos os atributos, atributos em escalas maiores dominam o resultado, o que torna a padronização uma etapa quase sempre necessária. A escolha dos atributos determina que tipo de grupo pode ser encontrado e deve ser guiada pela pergunta da análise.

## Exercícios mentais
1. Você agrupou cidades por população e por índice de desenvolvimento humano, sem padronizar. Os grupos ficaram "cidades grandes" e "cidades pequenas". O que provavelmente aconteceu?
2. Em que situação a distância do cosseno seria preferível à euclidiana para agrupar alunos?
3. Por que incluir as features "total de submissões", "submissões corretas" e "submissões incorretas" ao mesmo tempo pode distorcer o resultado?

> [!success]- Respostas comentadas
> 1. A população varia em milhões, enquanto o IDH varia entre 0 e 1. Sem padronização, a população dominou a distância e o IDH foi praticamente ignorado.
> 2. Quando o interesse é no perfil proporcional de comportamento, e não no volume. Por exemplo, ao descrever cada aluno pela quantidade de submissões em cada tipo de exercício, o cosseno agruparia alunos com a mesma distribuição de esforço, independentemente de quanto cada um trabalhou no total.
> 3. Porque o total é a soma das outras duas, então a mesma informação entra repetida. O volume de submissões passa a pesar muito mais do que os demais atributos sem que ninguém tenha decidido isso.

## Minhas anotações

---
*Fontes deste módulo:* normalização e viés da distância euclidiana para atributos de faixa maior, atributos irrelevantes: Metz e Monard (ICMC-USP, 2006). Padronização das features antes do k-means: Harvard CS181 e MIT 6.390.

---
> [!tip] Terminou?
> Marque **concluido** nas propriedades no topo da nota.
>
> **Próximo módulo →** [[Módulo 3 - K-means]]
