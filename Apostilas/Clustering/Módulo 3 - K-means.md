---
tipo: modulo
assunto: clustering
parte: base
modulo: 3
concluido: false
tempo_leitura: 15
tags: [clustering, k-means]
anterior: "[[Módulo 2 - Dados, atributos e distância]]"
proximo: "[[Módulo 4 - Quantos clusters e como avaliar]]"
criado: 2026-12-14
---
# Módulo 3 - K-means

> ⏱ **Tempo de leitura:** cerca de 15 min

Mapa: [[Apostilas/Clustering/Introdução|Introdução]] · anterior: [[Módulo 2 - Dados, atributos e distância]] · próximo: [[Módulo 4 - Quantos clusters e como avaliar]]

> [!abstract] Ao final deste módulo, você será capaz de
> explicar passo a passo como o k-means funciona, o que ele otimiza, por que pode dar resultados diferentes a cada execução e em que tipos de dados ele falha.

## Por que isto importa
O k-means é o algoritmo de clustering mais conhecido e, na prática, o mais usado. Ele é simples, rápido mesmo em bases com milhões de observações e produz resultados fáceis de interpretar. Também é o ponto de partida para entender quase todos os outros métodos, porque suas limitações explicam por que os demais foram criados. Se alguém diz que "fez um clustering" sem especificar, há uma boa chance de ter sido um k-means.

## A ideia central: representantes
O k-means divide os dados em exatamente k grupos, sendo k um número que você escolhe antes de rodar o algoritmo. Cada grupo é representado por um ponto chamado **centroide**, que é simplesmente a média de todas as observações do grupo, atributo por atributo. Se um grupo tem três alunos com 10, 20 e 30 submissões, o centroide desse grupo, nesse atributo, vale 20.

A regra de pertencimento é igualmente simples: cada observação pertence ao grupo cujo centroide está mais próximo dela. O algoritmo, portanto, procura k centroides tais que, quando cada ponto é atribuído ao centroide mais próximo, os pontos fiquem o mais perto possível de seus representantes.

> [!termo] Centroide
> O ponto médio de um cluster, calculado como a média de cada atributo entre as observações do grupo. Não precisa coincidir com nenhuma observação real.

## O algoritmo passo a passo
O k-means resolve esse problema por meio de uma alternância entre dois passos, conhecida como **algoritmo de Lloyd**.

Primeiro, escolhem-se k pontos iniciais como centroides. Em seguida, repete-se o seguinte ciclo. No **passo de atribuição**, cada observação é associada ao centroide mais próximo, formando k grupos. No **passo de atualização**, cada centroide é recalculado como a média das observações que acabaram de ser atribuídas a ele. Como os centroides se moveram, algumas observações podem agora estar mais próximas de outro centroide, e o ciclo recomeça. O processo termina quando as atribuições deixam de mudar, o que se chama **convergência**.

Uma boa forma de visualizar é imaginar k bandeiras fincadas em um campo cheio de pessoas. Cada pessoa caminha até a bandeira mais próxima. Depois, cada bandeira é deslocada para o centro do grupo que se formou em volta dela. Algumas pessoas percebem que agora outra bandeira está mais perto e trocam de grupo. As bandeiras se movem de novo, e assim por diante, até que ninguém precise mais trocar.

> [!example] Exemplo
> Suponha seis alunos descritos apenas pelo número de horas de estudo: 1, 2, 3, 10, 11 e 12, e k igual a 2. Se os centroides iniciais forem 1 e 3, na primeira atribuição o grupo do 1 recebe {1, 2} e o grupo do 3 recebe {3, 10, 11, 12}. Na atualização, os centroides passam a ser 1,5 e 9. Na nova atribuição, o 3 fica mais perto de 1,5 do que de 9, então os grupos viram {1, 2, 3} e {10, 11, 12}. Os centroides se tornam 2 e 11, nenhuma atribuição muda mais, e o algoritmo converge.

## O que o k-means otimiza
Por trás desse procedimento existe um critério preciso. O k-means busca minimizar a soma, sobre todas as observações, do quadrado da distância euclidiana entre cada observação e o centroide do seu grupo. Essa quantidade é chamada de **soma dos quadrados intra-cluster** (*within-cluster sum of squares*, ou WCSS) e, no scikit-learn, de **inércia**. Quanto menor a inércia, mais compactos são os grupos.

Cada passo do algoritmo nunca aumenta a inércia: atribuir cada ponto ao centroide mais próximo só pode reduzi-la, e a média é justamente o ponto que minimiza a soma dos quadrados das distâncias a um conjunto. Por isso o algoritmo sempre converge. O problema é que ele converge para um **mínimo local**, isto é, uma solução que não pode ser melhorada por pequenos ajustes, mas que não é necessariamente a melhor possível.

> [!pense] Pense
> Se a inércia sempre diminui quando aumentamos o número de grupos, qual seria o valor da inércia com k igual ao número de observações? Por que esse resultado seria inútil?

## Inicialização e o k-means++
Como o algoritmo chega a um mínimo local, o resultado depende de onde os centroides começam. Uma inicialização ruim, por exemplo dois centroides começando dentro do mesmo grupo natural, pode levar a uma solução em que um grupo real é partido ao meio e dois grupos reais são fundidos.

Duas práticas resolvem quase todo o problema. A primeira é o **k-means++**, um método de inicialização que escolhe o primeiro centroide ao acaso e, para os seguintes, favorece pontos distantes dos centroides já escolhidos. Isso espalha os pontos iniciais pelos dados e torna soluções ruins muito menos prováveis. A segunda é rodar o algoritmo várias vezes, com inicializações diferentes, e ficar com o resultado de menor inércia. No scikit-learn, as duas coisas já são o padrão.

```python
from sklearn.cluster import KMeans

modelo = KMeans(n_clusters=4, init="k-means++", n_init=10, random_state=42)
rotulos = modelo.fit_predict(X_padronizado)
centroides = modelo.cluster_centers_
print(modelo.inertia_)
```

O parâmetro `random_state` fixa a semente aleatória, de modo que a mesma execução produza sempre o mesmo resultado. Isso é importante para que uma análise possa ser reproduzida por outras pessoas.

## Onde o k-means funciona e onde falha
Como cada ponto vai para o centroide mais próximo, as fronteiras entre os grupos do k-means são sempre retas, a meio caminho entre dois centroides. Isso faz com que o algoritmo funcione bem quando os grupos são aproximadamente esféricos, de tamanhos parecidos e com dispersão semelhante. Fora dessas condições, ele produz resultados enganosos sem dar nenhum aviso.

Se os grupos forem alongados, o k-means tende a cortá-los ao meio. Se tiverem formatos curvos, como duas luas encaixadas ou um anel em volta de um círculo, ele não consegue separá-los, porque nenhuma fronteira reta resolve esse problema. Se um grupo for muito maior ou muito mais disperso do que outro, a fronteira se desloca e parte do grupo grande é atribuída ao pequeno. Além disso, como o centroide é uma média, valores extremos o puxam com força: um único aluno com dez vezes mais submissões do que os outros pode arrastar um centroide inteiro para longe do seu grupo.

Uma suposição frequente é que, se o k-means devolveu quatro grupos, é porque havia quatro grupos nos dados. O k-means sempre devolve exatamente k grupos, mesmo em dados completamente aleatórios, sem estrutura alguma. Ele não testa se os grupos existem; apenas divide o espaço da melhor forma que encontra. Verificar se a divisão faz sentido é um trabalho à parte, tema do próximo módulo.

> [!aprofundamento]- Aprofundamento (opcional): complexidade e variantes
> Encontrar a partição que minimiza exatamente a inércia é um problema NP-difícil, o que significa que não se conhece algoritmo eficiente para resolvê-lo em geral. O algoritmo de Lloyd é uma heurística: cada iteração custa proporcionalmente a n·k·d, sendo n o número de observações, k o número de grupos e d o número de atributos, e na prática poucas dezenas de iterações bastam.
>
> Entre as variantes, o **mini-batch k-means** atualiza os centroides usando pequenas amostras aleatórias a cada passo, o que o torna muito mais rápido em bases enormes, com pequena perda de qualidade. O **k-medoids** (algoritmo PAM) usa como representante uma observação real do grupo, o medoide, em vez da média. Isso o torna mais robusto a valores extremos e permite usar qualquer medida de distância, não apenas a euclidiana, ao custo de ser bem mais lento.

## Interpretando o resultado
Depois de rodar o k-means, o centroide de cada grupo é a principal ferramenta de interpretação. Como ele é a média dos atributos do grupo, basta compará-lo com a média geral para descrever o grupo. Um centroide com valor alto em submissões e baixo em taxa de acerto sugere um perfil de tentativa e erro; um com poucas submissões e alta taxa de acerto sugere alguém que pensa antes de submeter. Se os dados foram padronizados, o centroide estará em desvios padrão, e convém traduzi-lo de volta para as unidades originais antes de apresentar o resultado.

## Como falar sobre isso
Em uma conversa técnica, você vai ouvir "qual k você usou?", "você fixou a seed?", "rodou com quantas inicializações?" e "a inércia caiu bastante de três para quatro clusters". Dizer que o k-means "assume clusters esféricos" significa que ele funciona bem apenas quando os grupos têm formato aproximadamente redondo e tamanho semelhante. Quando alguém comenta que "o k-means partiu o cluster ao meio", geralmente está descrevendo um grupo alongado ou muito grande que o algoritmo não conseguiu representar com um único centroide.

## Síntese
O k-means representa cada grupo por um centroide, a média de suas observações, e atribui cada ponto ao centroide mais próximo. Ele alterna entre atribuir pontos e recalcular centroides até convergir, minimizando a inércia, a soma dos quadrados das distâncias aos centroides. Como chega a um mínimo local, depende da inicialização, problema que o k-means++ e as múltiplas execuções resolvem na prática. O algoritmo é rápido e interpretável, mas supõe grupos esféricos e de tamanho semelhante, é sensível a valores extremos e sempre devolve k grupos, existam eles ou não.

## Exercícios mentais
1. Por que o k-means pode produzir resultados diferentes em duas execuções sobre os mesmos dados?
2. Você roda um k-means com k igual a 3 em dados gerados totalmente ao acaso. O que acontece?
3. Seus dados têm um grupo grande e compacto e um grupo pequeno e muito disperso. Que problema você espera ver com o k-means?

> [!success]- Respostas comentadas
> 1. Porque os centroides iniciais são escolhidos com aleatoriedade e o algoritmo converge para um mínimo local que depende desse ponto de partida. Fixar a semente e usar várias inicializações reduz o problema.
> 2. Ele devolve três grupos normalmente, com centroides e fronteiras, mesmo sem nenhuma estrutura real. Por isso, o resultado precisa ser avaliado antes de ser interpretado.
> 3. A fronteira entre os grupos fica a meio caminho entre os centroides, sem considerar a dispersão de cada um. Pontos da periferia do grupo disperso que estejam mais perto do centroide do grupo compacto serão atribuídos a ele, distorcendo os dois grupos.

## Minhas anotações

---
*Fontes deste módulo:* algoritmo, convergência para mínimo local e limitações quanto a tamanho, formato e sobreposição: Stanford CS229 e CS276. Fronteiras lineares e k-medoids: Harvard CS181. Complexidade e k-means++: slides adaptados de UIUC CS412 (Jiawei Han) e MIT 6.390.

---
> [!tip] Terminou?
> Marque **concluido** nas propriedades no topo da nota.
>
> **Próximo módulo →** [[Módulo 4 - Quantos clusters e como avaliar]]
