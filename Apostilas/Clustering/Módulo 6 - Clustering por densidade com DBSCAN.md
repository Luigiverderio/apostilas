---
tipo: modulo
assunto: clustering
parte: base
modulo: 6
concluido: false
tempo_leitura: 10
tags: [clustering, dbscan]
anterior: "[[Módulo 5 - Clustering hierárquico]]"
proximo: "[[Módulo 7 - Clustering na prática do início ao fim]]"
criado: 2026-12-14
---
# Módulo 6 - Clustering por densidade com DBSCAN

> ⏱ **Tempo de leitura:** cerca de 10 min

Mapa: [[Apostilas/Clustering/Introdução|Introdução]] · anterior: [[Módulo 5 - Clustering hierárquico]] · próximo: [[Módulo 7 - Clustering na prática do início ao fim]]

> [!abstract] Ao final deste módulo, você será capaz de
> explicar a ideia de clustering por densidade, descrever como o DBSCAN classifica pontos em núcleo, borda e ruído, escolher seus parâmetros e reconhecer quando ele é melhor ou pior do que o k-means.

## Por que isto importa
Os métodos vistos até aqui têm duas limitações em comum. Primeiro, tendem a produzir grupos compactos e arredondados, e falham quando os grupos têm formatos curvos ou alongados. Segundo, colocam toda observação em algum grupo, mesmo aquelas que não se parecem com nada, o que distorce os grupos e esconde casos atípicos. Muitos dados reais têm exatamente essas características: regiões densas de formatos irregulares cercadas de pontos esparsos. O clustering por densidade foi criado para esse cenário.

## A ideia de densidade
A intuição é olhar para os dados como um mapa de população visto de cima, à noite. As cidades aparecem como manchas de luz densas, de formatos variados, e entre elas há regiões escuras com casas isoladas. Um cluster, nessa visão, é uma região contínua de alta densidade de pontos, separada de outras por regiões de baixa densidade. O formato da região não importa, e pontos isolados não precisam pertencer a cluster algum.

O **DBSCAN** (*Density-Based Spatial Clustering of Applications with Noise*), proposto por Ester, Kriegel, Sander e Xu em 1996, é o algoritmo mais conhecido dessa família.

## Os dois parâmetros
O DBSCAN depende de dois parâmetros. O primeiro é o **raio**, chamado de **eps** (de épsilon), que define o tamanho da vizinhança de cada ponto: a vizinhança de um ponto é o conjunto de pontos a uma distância menor ou igual a eps. O segundo é o **número mínimo de pontos**, chamado de **min_samples** ou **MinPts**, que define quantos pontos uma vizinhança precisa ter para ser considerada densa.

Repare que o DBSCAN não pede o número de clusters. Ele é uma consequência da densidade dos dados e dos dois parâmetros.

## Núcleo, borda e ruído
Com esses parâmetros, cada ponto é classificado em um de três tipos. Um **ponto núcleo** (*core point*) é aquele que tem pelo menos min_samples pontos na sua vizinhança, contando ele mesmo. Um **ponto de borda** (*border point*) não tem vizinhos suficientes para ser núcleo, mas está na vizinhança de algum ponto núcleo. Um **ponto de ruído** (*noise point*) não é núcleo nem está na vizinhança de nenhum núcleo.

Os clusters são formados conectando pontos núcleo: dois pontos núcleo que estão na vizinhança um do outro pertencem ao mesmo cluster, e essa relação se propaga em cadeia. Assim, um cluster pode se estender por qualquer formato, desde que haja uma sequência contínua de regiões densas. Os pontos de borda são incorporados ao cluster do núcleo vizinho, e os pontos de ruído ficam de fora, recebendo, no scikit-learn, o rótulo −1.

> [!termo] Ruído
> No DBSCAN, ponto que não está em nenhuma região densa e, por isso, não pertence a nenhum cluster. Costuma corresponder a observações atípicas.

> [!example] Exemplo
> Em uma plataforma de exercícios, a maioria dos alunos forma regiões densas no espaço de atributos, correspondentes a perfis de comportamento comuns. Alguns poucos alunos têm comportamentos muito peculiares, como submeter centenas de vezes em poucos minutos. O k-means seria obrigado a colocá-los em algum grupo, puxando o centroide desse grupo. O DBSCAN os marca como ruído, o que preserva os grupos e, de quebra, destaca esses casos para investigação.

> [!pense] Pense
> O que acontece com o resultado se o eps for muito pequeno? E se for muito grande?

## Escolhendo os parâmetros
A escolha de eps é a parte mais delicada. Se ele for pequeno demais, quase nenhum ponto será núcleo, e a maioria dos dados será classificada como ruído. Se for grande demais, regiões que deveriam estar separadas se conectam, e tudo vira um único cluster.

Uma heurística amplamente usada é o **gráfico de k-distâncias**. Para cada ponto, calcula-se a distância até seu k-ésimo vizinho mais próximo, com k igual ao min_samples escolhido. Essas distâncias são ordenadas e colocadas em um gráfico. A curva costuma ser plana por muito tempo, correspondendo aos pontos dentro de regiões densas, e subir bruscamente no final, correspondendo aos pontos isolados. O valor de distância onde ocorre essa subida é um bom candidato para eps.

Para min_samples, uma regra prática é usar pelo menos o número de atributos mais um, sendo comum usar o dobro do número de atributos. Valores maiores tornam o algoritmo mais conservador, exigindo regiões mais densas para formar clusters e marcando mais pontos como ruído.

```python
from sklearn.cluster import DBSCAN
from sklearn.neighbors import NearestNeighbors
import numpy as np

k = 8
dist, _ = NearestNeighbors(n_neighbors=k).fit(X).kneighbors(X)
k_dist = np.sort(dist[:, -1])   # olhar o gráfico e escolher eps no "joelho"

rotulos = DBSCAN(eps=0.5, min_samples=k).fit_predict(X)
print((rotulos == -1).sum(), "pontos de ruído")
```

Como o DBSCAN usa um raio fixo, ele é tão sensível à escala dos atributos quanto o k-means. A padronização discutida no Módulo 2 continua indispensável.

## Pontos fortes e limitações
O DBSCAN encontra clusters de formatos arbitrários, não exige o número de grupos e identifica ruído de forma natural. É também relativamente eficiente quando se usam estruturas de busca de vizinhos.

Sua limitação central é que ele usa um único valor de eps para todo o conjunto de dados, e portanto uma única noção de "denso". Se os dados tiverem um cluster muito denso e outro mais espalhado, nenhum valor de eps funciona bem para os dois: um valor pequeno fragmenta ou descarta o cluster espalhado, e um valor grande funde o cluster denso com o que estiver por perto. Além disso, como todas as distâncias tendem a ficar parecidas em espaços com muitos atributos, o DBSCAN perde eficácia em alta dimensão, problema tratado no Módulo 9.

Uma suposição comum é que muitos pontos de ruído indicam um resultado ruim. Às vezes indicam, quando eps está pequeno demais. Mas, em dados reais, uma fração considerável de observações pode de fato não pertencer a nenhum padrão claro, e reconhecer isso é mais honesto do que forçá-las em um grupo. A proporção de ruído deve ser reportada e discutida, não escondida.

> [!aprofundamento]- Aprofundamento (opcional): OPTICS e HDBSCAN
> O **OPTICS** (1999) contorna a escolha de um eps único: em vez de produzir uma partição, ele ordena os pontos de modo que pontos de uma mesma região densa fiquem próximos na ordem e registra, para cada um, uma "distância de alcance". O gráfico resultante, chamado de gráfico de alcançabilidade, mostra vales que correspondem a clusters em diferentes densidades.
>
> O **HDBSCAN** (Campello, Moulavi e Sander, 2013) combina a ideia do DBSCAN com o clustering hierárquico. Ele, essencialmente, considera todos os valores possíveis de eps, constrói uma hierarquia de clusters e escolhe os clusters mais estáveis ao longo dessa hierarquia. O resultado é um método que lida com densidades variadas e exige basicamente um parâmetro, o tamanho mínimo de cluster. Ele está disponível no scikit-learn desde a versão 1.3 e é, hoje, frequentemente preferido ao DBSCAN em aplicações práticas.

## Como falar sobre isso
Em uma conversa técnica, você vai ouvir "qual eps você usou?", "quanto deu de ruído?", "o DBSCAN juntou tudo num cluster só" e "tentou HDBSCAN?". Dizer que um método é "baseado em densidade" significa que ele define clusters como regiões densas separadas por regiões esparsas. Quando alguém diz que "o k-means não pega clusters não convexos", está falando de grupos com formatos curvos ou côncavos, que são justamente o ponto forte do DBSCAN.

## Síntese
O clustering por densidade define clusters como regiões contínuas com muitos pontos próximos, separadas por regiões esparsas. O DBSCAN implementa essa ideia com dois parâmetros: o raio eps e o número mínimo de pontos. Pontos com vizinhança densa são núcleos, pontos próximos a núcleos são bordas, e os demais são ruído. Clusters são formados conectando núcleos vizinhos, o que permite formatos arbitrários. O método não exige k e identifica atípicos, mas depende de uma única noção de densidade, é sensível à escala e perde eficácia em alta dimensão. O gráfico de k-distâncias ajuda a escolher eps, e o HDBSCAN resolve o problema das densidades variadas.

## Exercícios mentais
1. Por que o DBSCAN consegue separar dois grupos em formato de lua encaixados, enquanto o k-means não consegue?
2. Você roda o DBSCAN e obtém um único cluster com todos os pontos. Que parâmetro você ajustaria, e em que direção?
3. Em que situação o fato de o DBSCAN marcar pontos como ruído seria uma desvantagem?

> [!success]- Respostas comentadas
> 1. Porque o DBSCAN segue a continuidade da densidade: enquanto houver pontos núcleo conectados ao longo de cada lua, ela forma um cluster, qualquer que seja o formato. O k-means só traça fronteiras retas entre centroides, e nenhuma fronteira reta separa as duas luas.
> 2. Reduziria o eps, já que um raio grande demais conecta regiões que deveriam estar separadas. Também poderia aumentar o min_samples.
> 3. Quando todas as observações precisam obrigatoriamente receber um grupo, por exemplo para direcionar cada aluno a uma intervenção. Nesse caso, seria preciso tratar os pontos de ruído à parte, por exemplo atribuindo-os ao cluster mais próximo depois.

## Minhas anotações

---
*Fontes deste módulo:* pontos núcleo, borda e ruído, complexidade com índice espacial e sensibilidade a densidades variadas: slides adaptados de UIUC CS412 (Jiawei Han).

---
> [!tip] Terminou?
> Marque **concluido** nas propriedades no topo da nota.
>
> **Próximo módulo →** [[Módulo 7 - Clustering na prática do início ao fim]]
