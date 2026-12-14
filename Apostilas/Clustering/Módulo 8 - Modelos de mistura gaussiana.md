---
tipo: modulo
assunto: clustering
parte: aprofundamento
modulo: 8
concluido: false
tempo_leitura: 10
tags: [clustering, gmm, aprofundamento]
anterior: "[[Módulo 7 - Clustering na prática do início ao fim]]"
proximo: "[[Módulo 9 - Alta dimensão, dados mistos e outros algoritmos]]"
criado: 2026-12-14
---
# Módulo 8 - Modelos de mistura gaussiana

> ⏱ **Tempo de leitura:** cerca de 10 min

Mapa: [[Apostilas/Clustering/Introdução|Introdução]] · anterior: [[Módulo 7 - Clustering na prática do início ao fim]] · próximo: [[Módulo 9 - Alta dimensão, dados mistos e outros algoritmos]]

> [!aprofundamento] Módulo de aprofundamento
> Este módulo vai além do essencial. Com a Parte 2 você já consegue conduzir e discutir uma análise de clustering. Aqui, o objetivo é entender a abordagem probabilística, que aparece com frequência em artigos científicos.

> [!abstract] Ao final deste módulo, você será capaz de
> explicar o que é um modelo de mistura gaussiana, como o algoritmo EM o ajusta, qual é a relação com o k-means e como escolher o número de componentes com critérios de informação.

## Por que isto importa
O k-means dá a cada observação um único grupo, sem nenhuma medida de dúvida, e assume grupos esféricos de tamanho semelhante. Em muitos problemas, porém, faz sentido dizer que um aluno está "provavelmente" em um grupo, mas tem características de outro, e os grupos podem ter formatos elípticos, inclinados e de tamanhos bem diferentes. Os modelos de mistura resolvem as duas questões ao tratar o clustering como um problema estatístico: supor como os dados foram gerados e estimar os parâmetros dessa geração. Essa abordagem, chamada de **clustering baseado em modelos**, também oferece uma forma mais fundamentada de escolher o número de grupos.

## A ideia de mistura
Imagine as alturas de todos os estudantes de uma escola. A distribuição dessas alturas não é uma única curva em forma de sino, mas a soma de duas: uma para meninas e outra para meninos, cada uma com sua média e seu desvio padrão, e cada uma pesando conforme a proporção de cada grupo na escola. Se você só tiver as alturas, sem saber o gênero de cada estudante, ainda assim pode tentar descobrir as duas curvas que, somadas, melhor explicam os dados. Depois, para cada altura, pode calcular a probabilidade de ela ter vindo de cada curva.

Um **modelo de mistura gaussiana** (GMM, de *Gaussian Mixture Model*) faz exatamente isso, em qualquer número de dimensões. Ele supõe que os dados foram gerados por K distribuições normais, chamadas de **componentes**. Cada componente tem uma média, que indica onde está o centro do grupo, uma **matriz de covariância**, que indica o formato, a orientação e o espalhamento do grupo, e um **peso**, que indica a proporção dos dados que vem dela.

> [!termo] Matriz de covariância
> Tabela que descreve como os atributos variam e covariam dentro de um grupo. Em duas dimensões, ela determina se a nuvem de pontos é um círculo, uma elipse deitada ou uma elipse inclinada.

## Pertencimento suave
O resultado de um GMM não é um rótulo, mas, para cada observação, uma probabilidade de pertencer a cada componente, chamada de **responsabilidade**. Uma observação no centro de um grupo terá responsabilidade próxima de 1 para ele; uma observação na fronteira pode ter 0,55 para um grupo e 0,45 para outro. Esse é o clustering suave mencionado no Módulo 1. Quando é preciso um rótulo único, atribui-se cada observação ao componente de maior responsabilidade, mas a informação de incerteza continua disponível e pode ser usada, por exemplo, para identificar alunos de perfil ambíguo.

## O algoritmo EM
Os parâmetros do modelo são estimados pelo algoritmo **EM** (*Expectation-Maximization*, ou Expectativa-Maximização), que tem uma estrutura muito parecida com a do k-means. Começa-se com um palpite para as médias, covariâncias e pesos. No **passo E**, calcula-se a responsabilidade de cada componente por cada observação, usando os parâmetros atuais. No **passo M**, reestimam-se os parâmetros de cada componente usando todas as observações, mas ponderadas pela responsabilidade: uma observação com responsabilidade 0,9 conta quase inteira para aquele componente, e uma com 0,1 conta pouco. Os passos se alternam até que a **verossimilhança**, a probabilidade dos dados segundo o modelo, pare de aumentar.

Assim como o k-means, o EM converge para um ótimo local e depende da inicialização. Por isso, é comum inicializá-lo com o resultado de um k-means e rodá-lo várias vezes.

## A relação com o k-means
O k-means pode ser visto como um caso particular do GMM. Se todos os componentes tiverem a mesma covariância esférica, isto é, grupos redondos e do mesmo tamanho, e essa variância for reduzida até quase zero, as responsabilidades deixam de ser suaves: cada observação passa a ter responsabilidade 1 para o componente de média mais próxima e 0 para os demais. Essa é exatamente a regra de atribuição do k-means. Por isso, costuma-se dizer que o k-means é uma versão "rígida" do EM aplicado a um GMM com premissas muito restritivas.

Essa relação ajuda a entender quando o GMM é preferível: quando os grupos têm formatos elípticos, orientações diferentes ou tamanhos e dispersões muito distintos, situações em que o k-means falha.

> [!pense] Pense
> Se você ajustar um GMM em que cada componente tem sua própria matriz de covariância completa, com muitos atributos e poucos dados, que problema você espera?

## Tipos de covariância
A flexibilidade do GMM tem custo: cada matriz de covariância completa tem muitos parâmetros a estimar, que crescem com o quadrado do número de atributos. Por isso, as bibliotecas oferecem restrições. No scikit-learn, o parâmetro `covariance_type` aceita `"full"` (cada componente com sua covariância completa, o mais flexível), `"tied"` (todos os componentes compartilham a mesma covariância), `"diag"` (covariâncias diagonais, elipses alinhadas aos eixos) e `"spherical"` (cada componente é uma esfera, com sua própria variância). Com poucos dados ou muitos atributos, as opções mais restritas evitam que o modelo se ajuste ao ruído.

## Escolhendo o número de componentes
Como o GMM é um modelo probabilístico, ele produz uma verossimilhança, e isso permite usar **critérios de informação** para escolher K. O mais usado é o **BIC** (*Bayesian Information Criterion*), que combina a qualidade do ajuste com uma penalidade pelo número de parâmetros. Modelos com mais componentes sempre se ajustam melhor aos dados, mas pagam uma penalidade maior; o BIC escolhe o equilíbrio. Na convenção do scikit-learn, quanto menor o BIC, melhor. O AIC é uma alternativa com penalidade menor, que tende a escolher mais componentes.

```python
from sklearn.mixture import GaussianMixture

for k in range(1, 9):
    gmm = GaussianMixture(n_components=k, covariance_type="full",
                          n_init=5, random_state=42).fit(X)
    print(k, gmm.bic(X))

gmm = GaussianMixture(n_components=3, random_state=42).fit(X)
probabilidades = gmm.predict_proba(X)   # responsabilidades
rotulos = gmm.predict(X)
```

Uma suposição comum é que o BIC revela o "verdadeiro" número de grupos. Ele indica o número de componentes gaussianos que melhor equilibra ajuste e complexidade. Se um grupo real não tiver formato gaussiano, por exemplo um grupo em forma de banana, o BIC pode preferir representá-lo com dois ou três componentes. O número de componentes e o número de grupos com significado nem sempre coincidem.

## Como falar sobre isso
Em uma conversa técnica, você vai ouvir "ajustei um GMM com covariância diagonal", "o BIC foi mínimo em quatro componentes", "olha as responsabilidades desse ponto" e "é clustering baseado em modelo". Dizer que o k-means é um "caso limite do EM" refere-se à relação descrita acima. Em R, o pacote mais usado para isso é o `mclust`, e você pode ouvir referências aos seus modelos por siglas como "VVV" ou "EII", que indicam as restrições de covariância.

## Síntese
Um modelo de mistura gaussiana supõe que os dados vêm de vários componentes normais, cada um com média, covariância e peso. O resultado é um pertencimento suave, expresso em responsabilidades. O algoritmo EM alterna entre calcular responsabilidades e reestimar parâmetros, convergindo para um ótimo local. O k-means é um caso limite do GMM, com covariâncias esféricas iguais e atribuições rígidas. O tipo de covariância controla a flexibilidade e o número de parâmetros. Por ser probabilístico, o GMM permite escolher o número de componentes com o BIC, lembrando que componentes nem sempre correspondem a grupos com significado.

## Exercícios mentais
1. Explique, com a analogia das alturas, por que um GMM é chamado de modelo de "mistura".
2. Um aluno tem responsabilidades 0,51 e 0,49 para dois componentes. O que você faria com essa informação?
3. Por que um GMM com covariância `"full"` consegue separar grupos que o k-means não separa?

> [!success]- Respostas comentadas
> 1. Porque supõe que a distribuição observada é a soma, ou mistura, de várias distribuições mais simples, como as alturas de uma escola, que misturam as distribuições de meninas e de meninos.
> 2. Trataria o aluno como de perfil ambíguo. Em vez de forçá-lo a um grupo, poderia analisá-lo à parte, reportar quantos alunos estão nessa situação ou usar as responsabilidades diretamente como atributos em outra análise.
> 3. Porque cada componente pode ter sua própria forma, orientação e espalhamento, representando grupos elípticos e inclinados, enquanto o k-means trata todos os grupos como esferas do mesmo tamanho e traça fronteiras retas entre centroides.

## Minhas anotações

---
*Fontes deste módulo:* modelo de mistura, passos E e M, escolha de K por BIC/AIC, tipos de covariância e relação-limite com o k-means: Stanford STATS 305C, aula de clustering. K-means como caso especial do EM: Stanford CS276, aula 14.

---
> [!tip] Terminou?
> Marque **concluido** nas propriedades no topo da nota.
>
> **Próximo módulo →** [[Módulo 9 - Alta dimensão, dados mistos e outros algoritmos]]
