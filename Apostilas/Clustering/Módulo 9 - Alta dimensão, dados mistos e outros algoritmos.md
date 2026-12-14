---
tipo: modulo
assunto: clustering
parte: aprofundamento
modulo: 9
concluido: false
tempo_leitura: 10
tags: [clustering, aprofundamento]
anterior: "[[Módulo 8 - Modelos de mistura gaussiana]]"
proximo: 
criado: 2026-12-14
---
# Módulo 9 - Alta dimensão, dados mistos e outros algoritmos

> ⏱ **Tempo de leitura:** cerca de 10 min

Mapa: [[Apostilas/Clustering/Introdução|Introdução]] · anterior: [[Módulo 8 - Modelos de mistura gaussiana]]

> [!aprofundamento] Módulo de aprofundamento
> Este módulo trata de situações mais difíceis que aparecem em dados reais e apresenta algoritmos menos comuns, mas que você vai encontrar em artigos e conversas técnicas.

> [!abstract] Ao final deste módulo, você será capaz de
> explicar por que o clustering fica difícil com muitos atributos, usar redução de dimensionalidade com os devidos cuidados, lidar com atributos categóricos e reconhecer o clustering espectral e outros métodos.

## Por que isto importa
Os exemplos dos módulos anteriores usavam poucos atributos numéricos. Dados reais raramente são tão comportados. É comum ter dezenas ou centenas de atributos, misturar números com categorias, como curso, turno ou linguagem de programação, e encontrar estruturas que nenhum dos algoritmos básicos captura bem. Saber reconhecer essas situações e as ferramentas certas para cada uma é o que permite discutir análises mais sofisticadas.

## A maldição da dimensionalidade
Com muitos atributos, acontece algo contraintuitivo: as distâncias entre pontos ficam todas parecidas. Em espaços de alta dimensão, a diferença entre a distância de um ponto ao seu vizinho mais próximo e ao seu vizinho mais distante, proporcionalmente, tende a diminuir. Se todos os pontos estão aproximadamente à mesma distância uns dos outros, a ideia de "vizinho próximo", base de quase todo clustering, perde o sentido. Esse fenômeno faz parte do que se chama **maldição da dimensionalidade**.

Uma forma intuitiva de entender é pensar que cada atributo adiciona um pouco de diferença aleatória entre quaisquer dois pontos. Com poucos atributos, as diferenças reais, de estrutura, se destacam. Com centenas de atributos, a soma das pequenas diferenças de ruído acaba dominando, e todos os pares de pontos parecem igualmente distantes. Isso é especialmente grave quando muitos atributos são irrelevantes para a estrutura de grupos.

> [!termo] Maldição da dimensionalidade
> Conjunto de fenômenos que tornam a análise difícil em espaços com muitas dimensões, entre eles a concentração das distâncias, que faz todos os pontos parecerem igualmente distantes.

## Reduzir antes de agrupar
A resposta mais comum é reduzir o número de dimensões antes do clustering. A **PCA**, apresentada no Módulo 7, encontra as direções de maior variação e permite manter apenas as primeiras, que costumam concentrar a estrutura e descartar parte do ruído. Uma prática comum é manter componentes suficientes para explicar algo como 80% a 95% da variância e agrupar nesse espaço reduzido.

Técnicas não lineares, como o **t-SNE** e o **UMAP**, produzem visualizações em duas dimensões muito mais impressionantes, em que grupos aparecem bem separados. Elas exigem cautela. O t-SNE preserva vizinhanças locais, mas distorce distâncias globais: o tamanho aparente de um grupo e a distância entre grupos no gráfico não têm significado confiável, e o resultado muda bastante com seus parâmetros. Um equívoco frequente é rodar um t-SNE, ver ilhas separadas e concluir que os grupos existem, ou, pior, aplicar k-means sobre as coordenadas do t-SNE e tratar o resultado como clustering dos dados originais. O UMAP preserva melhor a estrutura global e é às vezes usado como etapa de redução antes de um HDBSCAN, mas as mesmas precauções sobre interpretação valem.

> [!pense] Pense
> Por que grupos bem separados em um gráfico de t-SNE não são, por si só, evidência de que os grupos existem nos dados originais?

## Atributos categóricos e dados mistos
O k-means calcula médias, o que não faz sentido para categorias: não existe a média entre "Python" e "Java". Para dados categóricos, há três caminhos principais.

O primeiro é transformar cada categoria em uma coluna binária, a chamada **codificação one-hot**, e usar uma distância apropriada. Isso funciona com poucas categorias, mas cria muitas colunas e pode distorcer distâncias.

O segundo é usar algoritmos adaptados. O **k-modes** substitui a média pela moda e a distância euclidiana por uma contagem de atributos diferentes, a chamada distância de correspondência simples. O **k-prototypes** combina k-means para os atributos numéricos e k-modes para os categóricos, com um peso que equilibra as duas partes.

O terceiro é usar uma distância que lida com tipos mistos, como a **distância de Gower**. Ela calcula, para cada atributo, uma diferença entre 0 e 1 adequada ao seu tipo: diferença absoluta dividida pela amplitude para numéricos e 0 ou 1 para categóricos, conforme os valores sejam iguais ou não. Em seguida, tira a média dessas diferenças. Como produz apenas uma matriz de distâncias, deve ser combinada com algoritmos que aceitam distâncias arbitrárias, como o hierárquico com ligação média ou o k-medoids.

## Clustering espectral
O **clustering espectral** aborda o problema a partir de um grafo. Cada observação é um vértice, e observações parecidas são ligadas por arestas com peso proporcional à semelhança, frequentemente conectando cada ponto apenas aos seus vizinhos mais próximos. A pergunta passa a ser como cortar esse grafo em pedaços, de modo que haja muitas ligações dentro de cada pedaço e poucas entre eles.

A solução usa álgebra linear: calcula-se uma matriz derivada do grafo, chamada **laplaciano**, e seus autovetores fornecem uma nova representação dos pontos, na qual grupos conectados ficam bem separados. Por fim, aplica-se o k-means nessa nova representação. O resultado é um método capaz de encontrar grupos de formatos complexos, como anéis concêntricos, que o k-means sozinho não separa. O custo é computacional, pois o cálculo dos autovetores é caro para bases grandes, além da necessidade de escolher como construir o grafo.

## Outros métodos que você vai ouvir falar
Os **métodos baseados em grade**, como STING e CLIQUE, dividem o espaço em células e agrupam células densas, o que os torna rápidos em bases muito grandes. O **BIRCH** resume os dados em uma estrutura em árvore que cabe na memória, permitindo agrupar bases que não caberiam inteiras. O **Mean Shift** desloca cada ponto em direção à região de maior densidade ao seu redor e agrupa os pontos que convergem para o mesmo pico, sem exigir o número de grupos. Os **mapas auto-organizáveis** (SOM) são redes neurais que projetam os dados em uma grade, preservando vizinhanças. E, em dados como imagens e textos, é cada vez mais comum agrupar não os dados brutos, mas **representações aprendidas** por redes neurais, chamadas de *embeddings*, nas quais distâncias refletem melhor a semelhança de significado.

## Como falar sobre isso
Em uma conversa técnica, você vai ouvir "isso sofre com a maldição da dimensionalidade", "rodei PCA antes do clustering", "não interpreta distância no t-SNE", "usei Gower porque tem variável categórica" e "espectral pega estrutura não convexa". Dizer que agrupou "no espaço de embeddings" significa que aplicou o clustering sobre representações produzidas por um modelo, e não sobre os atributos originais.

## Síntese
Com muitos atributos, as distâncias se concentram e perdem poder de discriminação, o que exige reduzir dimensões ou selecionar atributos antes de agrupar. A PCA é a escolha mais segura para essa redução; t-SNE e UMAP servem principalmente para visualização e exigem cautela na interpretação. Para atributos categóricos ou mistos, há codificação one-hot, algoritmos adaptados como k-modes e k-prototypes, e a distância de Gower combinada com algoritmos que aceitam qualquer distância. O clustering espectral usa um grafo de similaridade e autovetores para encontrar grupos de formatos complexos. Métodos de grade, BIRCH, Mean Shift, SOM e clustering sobre embeddings completam o repertório.

## Exercícios mentais
1. Explique a maldição da dimensionalidade para alguém que entende o k-means, sem usar fórmulas.
2. Seus dados têm idade, nota, curso e turno. Que abordagem você usaria para agrupá-los, e por quê?
3. Em que situação o clustering espectral seria preferível ao DBSCAN, se ambos encontram formatos arbitrários?

> [!success]- Respostas comentadas
> 1. O k-means depende de saber qual centroide está mais perto de cada ponto. Com centenas de atributos, o ruído acumulado em cada um faz todos os pontos ficarem a distâncias parecidas de todos os centroides, então a escolha do "mais perto" passa a ser quase arbitrária.
> 2. Como há atributos numéricos e categóricos, usaria a distância de Gower com clustering hierárquico de ligação média ou k-medoids, ou então o k-prototypes. O k-means comum não serve, porque não há média de curso ou turno.
> 3. Quando os grupos têm densidades diferentes entre si, situação em que um único eps do DBSCAN não funciona, mas a estrutura de conectividade entre vizinhos ainda separa bem os grupos. Também quando se sabe o número de grupos e não se quer lidar com pontos de ruído.

## Minhas anotações

---
*Fontes deste módulo:* categorias de algoritmos (grade, densidade, SOM, sobreposição) e coeficiente de correspondência para atributos qualitativos: Metz e Monard (ICMC-USP, 2006). BIRCH e métodos para grandes bases: slides de cluster analysis adaptados de UIUC CS412 (Jiawei Han). Representações aprendidas: MIT 6.390.

---
> [!tip] Terminou?
> Marque **concluido** nas propriedades no topo da nota.
>
> **Fim da apostila →** volte à [[Apostilas/Clustering/Introdução|Introdução]] para o projeto final e o glossário.
