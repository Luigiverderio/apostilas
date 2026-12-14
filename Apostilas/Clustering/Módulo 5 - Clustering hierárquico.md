---
tipo: modulo
assunto: clustering
parte: base
modulo: 5
concluido: false
tempo_leitura: 10
tags: [clustering, hierarquico]
anterior: "[[Módulo 4 - Quantos clusters e como avaliar]]"
proximo: "[[Módulo 6 - Clustering por densidade com DBSCAN]]"
criado: 2026-12-14
---
# Módulo 5 - Clustering hierárquico

> ⏱ **Tempo de leitura:** cerca de 10 min

Mapa: [[Apostilas/Clustering/Introdução|Introdução]] · anterior: [[Módulo 4 - Quantos clusters e como avaliar]] · próximo: [[Módulo 6 - Clustering por densidade com DBSCAN]]

> [!abstract] Ao final deste módulo, você será capaz de
> explicar como funciona o clustering hierárquico aglomerativo, ler um dendrograma, comparar os principais critérios de ligação e saber quando preferir esse método ao k-means.

## Por que isto importa
O k-means exige que você diga quantos grupos quer antes de começar. Em muitas situações, porém, a pergunta natural não é "quais são os quatro grupos?", mas "como os elementos se organizam, dos mais parecidos aos mais diferentes?". Pense em uma classificação biológica: espécies se agrupam em gêneros, gêneros em famílias, famílias em ordens. Não existe um único nível certo; a estrutura é uma hierarquia. O clustering hierárquico produz exatamente esse tipo de resultado e permite escolher o nível de detalhe depois de ver a estrutura completa.

## A ideia aglomerativa
A forma mais usada de clustering hierárquico é a **aglomerativa**, que funciona de baixo para cima. No começo, cada observação é um grupo sozinho. A cada passo, o algoritmo encontra os dois grupos mais próximos e os funde em um só. O processo se repete até que todas as observações estejam em um único grupo. O resultado não é uma partição, mas a história completa dessas fusões.

Existe também a abordagem **divisiva**, de cima para baixo, que começa com todas as observações em um grupo e vai dividindo. Ela é bem menos usada na prática, porque escolher a melhor divisão em cada passo é computacionalmente muito mais caro.

## O dendrograma
A história das fusões é representada por um diagrama em forma de árvore chamado **dendrograma**. Na base ficam as observações individuais. Cada fusão aparece como uma linha horizontal ligando dois ramos, e a altura dessa linha indica a distância entre os grupos no momento em que foram fundidos. Fusões baixas juntam elementos muito parecidos; fusões altas juntam grupos bem diferentes.

Para obter uma partição a partir do dendrograma, faz-se um **corte** horizontal em alguma altura. Cada ramo que atravessa a linha de corte vira um cluster. Cortar alto produz poucos grupos grandes; cortar baixo produz muitos grupos pequenos. Uma heurística comum é cortar na região em que há um grande salto vertical entre fusões consecutivas, pois isso indica que, a partir dali, o algoritmo começou a juntar grupos que eram claramente distintos.

> [!termo] Dendrograma
> Diagrama em árvore que registra a ordem e a distância das fusões no clustering hierárquico. Cortá-lo em uma altura produz uma partição.

> [!example] Exemplo
> Ao agrupar 30 alunos pelo padrão de submissões, o dendrograma mostra três grandes ramos que só se unem em alturas muito elevadas. Dentro de um desses ramos, há dois sub-ramos que se unem em uma altura intermediária. Isso sugere que existem três perfis principais e que um deles pode ser subdividido em dois, uma informação que o k-means com k fixo não daria.

Uma interpretação equivocada frequente é ler a proximidade horizontal no dendrograma como semelhança. Duas folhas lado a lado na base podem pertencer a ramos que só se unem no topo da árvore, sendo, portanto, muito diferentes. A ordem horizontal das folhas é parcialmente arbitrária, já que cada fusão pode ser desenhada com qualquer um dos dois ramos à esquerda. O que indica semelhança é a altura em que dois elementos passam a compartilhar um ramo.

## Distância entre grupos: os critérios de ligação
O algoritmo precisa decidir, a cada passo, quais dois grupos estão mais próximos. A distância entre duas observações já foi definida no Módulo 2, mas a distância entre dois grupos de observações pode ser definida de várias maneiras. Essa escolha se chama **critério de ligação** (*linkage*) e muda bastante o resultado.

Na **ligação simples** (*single linkage*), a distância entre dois grupos é a distância entre seus dois membros mais próximos. Ela consegue encontrar grupos de formato alongado ou irregular, mas sofre do chamado **efeito de encadeamento**: uma sequência de pontos intermediários pode ligar dois grupos claramente distintos, como uma ponte, e o resultado acaba sendo um grande grupo alongado.

Na **ligação completa** (*complete linkage*), a distância entre grupos é a distância entre seus dois membros mais afastados. Ela produz grupos compactos e de diâmetro semelhante, mas é sensível a valores extremos.

Na **ligação média** (*average linkage*), a distância entre grupos é a média de todas as distâncias entre um membro de um grupo e um membro do outro. É um meio-termo entre as duas anteriores.

Na **ligação por centroide**, a distância entre grupos é a distância entre seus centroides. É simples, mas tem um defeito: quando um grupo grande se funde com um pequeno, o centroide do novo grupo fica praticamente igual ao do grande, e o pequeno é absorvido sem deixar marca.

O **método de Ward** é diferente: em vez de uma distância entre grupos, ele funde, a cada passo, os dois grupos cuja união provoca o menor aumento na soma dos quadrados intra-cluster, a mesma quantidade que o k-means minimiza. Por isso, costuma produzir grupos compactos e de tamanhos parecidos, semelhantes aos do k-means, e é a escolha padrão em muitas bibliotecas. Assim como o k-means, ele pressupõe distância euclidiana.

Vale notar um detalhe da ligação simples: grupos grandes tendem a se fundir com outros grupos grandes, porque, quanto mais membros um grupo tem, maior a chance de algum deles estar perto de algum membro do outro. Basta uma distância pequena para provocar a fusão. Na ligação completa, ao contrário, todas as distâncias precisam ser pequenas.

> [!example] Exemplo
> Um exemplo clássico usado em aulas de aprendizado de máquina agrupa os senadores dos Estados Unidos pelos votos em 172 projetos de lei. Cada senador é um vetor de votos, a distância é euclidiana e o método é hierárquico com ligação média. Ao cortar o dendrograma no topo, os dois grandes ramos correspondem quase perfeitamente aos dois partidos, embora o algoritmo nunca tenha recebido essa informação.

> [!pense] Pense
> Imagine dois grupos densos e bem separados, ligados por uma fileira fina de pontos. Qual critério de ligação tenderia a fundi-los cedo, e qual tenderia a mantê-los separados?

```python
from scipy.cluster.hierarchy import linkage, dendrogram, fcluster

Z = linkage(X_padronizado, method="ward")
dendrogram(Z)
rotulos = fcluster(Z, t=4, criterion="maxclust")  # corta em 4 grupos
```

## Quando usar
O clustering hierárquico é especialmente útil quando o número de grupos não é conhecido e você quer explorar a estrutura em diferentes níveis, quando a própria hierarquia interessa, como em taxonomias, e quando você quer usar uma medida de distância que não seja a euclidiana, já que as ligações simples, completa e média funcionam com qualquer distância. Outra vantagem é o determinismo: dado o mesmo conjunto de dados e o mesmo critério, o resultado é sempre o mesmo, sem depender de inicialização aleatória.

A principal limitação é o custo. O algoritmo precisa, em geral, da matriz com as distâncias entre todos os pares de observações, que cresce com o quadrado do número de observações. Com 10 mil observações, são 50 milhões de pares; com 100 mil, 5 bilhões. Na prática, o método é viável para até algumas dezenas de milhares de observações. Outra limitação é que as fusões são definitivas: uma junção feita cedo, e que depois se revela ruim, nunca é desfeita.

> [!aprofundamento]- Aprofundamento (opcional): correlação cofenética
> A **distância cofenética** entre duas observações é a altura no dendrograma em que elas passam a pertencer ao mesmo ramo. A **correlação cofenética** mede a correlação entre essas distâncias e as distâncias originais entre todos os pares de observações. Um valor alto, próximo de 1, indica que o dendrograma representa fielmente as distâncias originais; um valor baixo indica que a hierarquia distorceu bastante a estrutura dos dados. Ela é útil para comparar critérios de ligação no mesmo conjunto de dados, embora não seja uma medida da qualidade dos clusters em si. No SciPy, é calculada pela função `cophenet`.

## Como falar sobre isso
Em uma conversa técnica, você vai ouvir "qual linkage você usou?", "onde você cortou o dendrograma?" e "o single linkage encadeou tudo". Dizer que usou "Ward" significa que escolheu o critério que minimiza o aumento de variância a cada fusão. "Hierárquico aglomerativo" é o nome completo do método mais comum. Uma frase típica é: "o dendrograma mostra um salto grande entre três e dois grupos, então cortei em três".

## Síntese
O clustering hierárquico aglomerativo começa com cada observação isolada e funde, a cada passo, os dois grupos mais próximos, até restar um só. O resultado é um dendrograma, em que a altura das fusões indica a distância entre grupos e um corte horizontal produz uma partição. A definição de distância entre grupos, o critério de ligação, altera o resultado: a simples encontra formas irregulares mas encadeia, a completa favorece grupos compactos, a média é intermediária e a de Ward se aproxima do k-means. O método é determinístico, não exige k de antemão e aceita várias distâncias, mas tem custo quadrático em memória e não desfaz fusões.

## Exercícios mentais
1. Em um dendrograma, duas folhas estão lado a lado na base. Isso significa que são as observações mais parecidas entre si?
2. Por que o clustering hierárquico é pouco usado em bases com milhões de observações?
3. Você quer agrupar alunos usando uma distância especial que compara sequências de submissões. Por que o hierárquico com ligação média seria mais adequado do que o k-means?

> [!success]- Respostas comentadas
> 1. Não necessariamente. A ordem horizontal é parcialmente arbitrária. A semelhança é indicada pela altura em que as duas passam a compartilhar um ramo.
> 2. Porque precisa calcular e guardar as distâncias entre todos os pares de observações, o que cresce com o quadrado do tamanho da base e rapidamente ultrapassa a memória disponível.
> 3. Porque o k-means depende de calcular médias, o que só faz sentido em vetores numéricos com distância euclidiana. O hierárquico com ligação média só precisa das distâncias entre pares, que podem ser calculadas por qualquer medida.

## Minhas anotações

---
*Fontes deste módulo:* critérios de ligação, encadeamento e exemplo dos senadores: Harvard CS181. Ligações e corte do dendrograma: Stanford CS276. Custo e ligação por centroide: Metz e Monard (ICMC-USP, 2006).

---
> [!tip] Terminou?
> Marque **concluido** nas propriedades no topo da nota.
>
> **Próximo módulo →** [[Módulo 6 - Clustering por densidade com DBSCAN]]
