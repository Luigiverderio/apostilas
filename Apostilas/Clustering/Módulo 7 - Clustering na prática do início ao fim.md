---
tipo: modulo
assunto: clustering
parte: base
modulo: 7
concluido: false
tempo_leitura: 10
tags: [clustering, pratica]
anterior: "[[Módulo 6 - Clustering por densidade com DBSCAN]]"
proximo: "[[Módulo 8 - Modelos de mistura gaussiana]]"
criado: 2026-12-14
---
# Módulo 7 - Clustering na prática do início ao fim

> ⏱ **Tempo de leitura:** cerca de 10 min

Mapa: [[Apostilas/Clustering/Introdução|Introdução]] · anterior: [[Módulo 6 - Clustering por densidade com DBSCAN]] · próximo: [[Módulo 8 - Modelos de mistura gaussiana]]

> [!abstract] Ao final deste módulo, você será capaz de
> conduzir uma análise de clustering completa, da pergunta de pesquisa à apresentação dos resultados, escolhendo o algoritmo adequado e justificando cada decisão.

## Por que isto importa
Os módulos anteriores apresentaram as peças separadamente: representação dos dados, distâncias, algoritmos e avaliação. Em uma análise real, essas peças precisam ser encadeadas em uma ordem que faça sentido, e cada decisão precisa ser registrada e justificada. É essa sequência que um orientador, um revisor ou um colega vai querer ver. Este módulo organiza o processo completo, usando como fio condutor um exemplo próximo da pesquisa educacional: agrupar alunos de uma disciplina introdutória de programação pelo comportamento em uma plataforma de exercícios.

## As etapas de uma análise
A literatura costuma descrever o processo de clustering em cinco etapas: preparação dos dados, escolha da medida de proximidade, execução do algoritmo, avaliação dos resultados e interpretação dos grupos, esta última idealmente com a participação de alguém que conheça o domínio. Na prática, o processo é cíclico: a interpretação frequentemente revela um problema na preparação, e volta-se ao início. O que se segue detalha cada etapa.

## 1. Começar pela pergunta
Toda análise de clustering deveria começar por uma pergunta explícita, porque é ela que define o que significa "parecido". "Existem perfis de estratégia de resolução de exercícios entre os alunos?" leva a atributos diferentes de "existem perfis de engajamento ao longo do semestre?". Sem uma pergunta, a tendência é jogar todos os atributos disponíveis no algoritmo e, depois, tentar inventar uma história para os grupos que aparecerem, o que raramente produz conclusões confiáveis.

A pergunta também define a **unidade de análise**, isto é, o que será agrupado: alunos, submissões, exercícios ou semanas de um aluno. Cada escolha produz uma análise diferente.

## 2. Construir os atributos
Os dados brutos de uma plataforma costumam ser registros de eventos, como cada submissão com data, hora, exercício e resultado. Para agrupar alunos, é preciso resumir esses eventos em atributos por aluno, por exemplo: número médio de submissões até o primeiro acerto, tempo médio entre submissões consecutivas, proporção de submissões com erro de compilação, fração das atividades feitas nas últimas 24 horas antes do prazo.

Cada atributo deve ter uma justificativa ligada à pergunta. Convém também verificar a correlação entre eles: dois atributos com correlação muito alta contam praticamente a mesma coisa e dão peso dobrado a essa informação, como discutido no Módulo 2.

## 3. Pré-processar
Nesta etapa, tratam-se os valores faltantes, as distribuições assimétricas e as escalas. Alunos com pouquíssima atividade podem precisar ser removidos ou analisados à parte, já que seus atributos são estimados a partir de poucos eventos e são pouco confiáveis. Atributos de contagem e de tempo geralmente ficam mais bem comportados após uma transformação logarítmica. Por fim, padroniza-se tudo.

Um cuidado frequentemente esquecido é registrar exatamente o que foi feito. Quantos alunos foram removidos, por quê, quais transformações foram aplicadas a cada atributo. Sem esse registro, a análise não pode ser reproduzida nem avaliada.

## 4. Olhar os dados
Antes de rodar qualquer algoritmo, vale olhar os dados. Histogramas de cada atributo mostram assimetrias e valores estranhos. Gráficos de dispersão entre pares de atributos podem revelar grupos visíveis a olho nu. E uma projeção em duas dimensões, como a obtida pela **análise de componentes principais** (PCA), ajuda a ter uma ideia da estrutura geral.

> [!termo] PCA
> Análise de componentes principais. Técnica que encontra novas direções, combinações dos atributos originais, que concentram a maior parte da variação dos dados. Usar as duas primeiras permite visualizar dados de muitas dimensões em um plano.

A PCA serve aqui como ferramenta de visualização. Os grupos que aparecem nela são uma pista, não uma conclusão: a projeção pode esconder separações que existem em outras direções ou criar sobreposições aparentes.

## 5. Escolher e rodar os algoritmos
Não é necessário apostar em um único algoritmo. Uma prática sólida é rodar dois ou três métodos com premissas diferentes e comparar. Uma combinação comum é começar com k-means, pela simplicidade e interpretabilidade, testando vários valores de k; rodar um hierárquico com ligação de Ward para ver o dendrograma e confirmar se o número de grupos sugerido é plausível; e rodar um DBSCAN ou HDBSCAN para verificar se existem grupos de formato irregular ou muitos casos atípicos. Quando métodos diferentes concordam, a confiança no resultado aumenta. Quando discordam, a discordância é informativa e deve ser investigada.

```python
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler, FunctionTransformer
from sklearn.cluster import KMeans
import numpy as np

pipeline = make_pipeline(
    FunctionTransformer(np.log1p),   # suaviza assimetria (atributos não negativos)
    StandardScaler(),
    KMeans(n_clusters=4, n_init=10, random_state=42),
)
rotulos = pipeline.fit_predict(X)
```

> [!pense] Pense
> Você rodou k-means e hierárquico de Ward com quatro grupos, e o índice de Rand ajustado entre os dois resultados foi 0,9. O que isso indica? E se tivesse sido 0,2?

## 6. Avaliar
Aplica-se aqui tudo o que foi visto no Módulo 4: comparar silhuetas entre valores de k, observar o cotovelo, testar a estabilidade rodando o algoritmo em subamostras e, se houver alguma informação externa, como a nota final ou a aprovação, verificar se os grupos se diferenciam nela. Essa informação externa não deve entrar no clustering; ela é usada justamente para validá-lo.

## 7. Interpretar e nomear os grupos
A interpretação é feita comparando o perfil de cada grupo com o perfil geral. Uma tabela com a mediana de cada atributo por grupo, nas unidades originais, costuma ser o artefato mais útil de toda a análise. Gráficos de radar, de caixa por grupo ou de coordenadas paralelas complementam.

Só depois de entender o perfil se dá um nome ao grupo, e esse nome deve ser descritivo e cauteloso. "Alunos com muitas submissões e alta taxa de erro" é melhor do que "alunos que não pensam", porque descreve o que foi medido sem atribuir causas que os dados não mostram.

Um equívoco comum nesta etapa é tratar os grupos como tipos fixos de pessoas. O clustering descreve padrões de comportamento nos dados observados, naquele período e com aqueles atributos. Um aluno classificado como "tentativa e erro" em uma disciplina pode se comportar de outra forma na seguinte. Também é importante lembrar que pertencer a um grupo não explica nada sobre causas: se o grupo de "última hora" tem notas mais baixas, isso é uma associação, não prova de que estudar na última hora causa notas baixas.

Um efeito curioso, e importante, é que relações entre variáveis podem mudar de sentido quando se olha dentro dos grupos. É possível que, na turma toda, mais submissões estejam associadas a notas mais altas, enquanto dentro de cada grupo a associação seja negativa. Esse fenômeno, conhecido como paradoxo de Simpson, mostra que o clustering pode alterar conclusões e precisa ser considerado ao analisar correlações.

## 8. Relatar
Um bom relato de uma análise de clustering informa a pergunta, a unidade de análise, os atributos e sua justificativa, o pré-processamento, os algoritmos e parâmetros testados, os critérios usados para escolher o número de grupos, os resultados de avaliação, o perfil de cada grupo e as limitações. Também informa a semente aleatória e as versões das bibliotecas, para permitir reprodução.

> [!aprofundamento]- Aprofundamento (opcional): clustering como pré-processamento
> O clustering nem sempre é o objetivo final. Os rótulos de grupo, ou as distâncias de cada observação aos centroides, podem ser usados como atributos em um modelo supervisionado. Por exemplo, o grupo de comportamento na primeira semana pode entrar como variável em um modelo que prevê reprovação. Nesse caso, a qualidade do clustering pode ser avaliada pelo ganho de desempenho no modelo final, o que é chamado de avaliação por tarefa posterior (*downstream*). É preciso cuidado para ajustar o clustering apenas nos dados de treino, para que informação dos dados de teste não vaze para o modelo.

## Como falar sobre isso
Em uma conversa técnica, você vai ouvir "qual é a unidade de análise?", "como você construiu as features?", "você comparou com outro algoritmo?", "os clusters são estáveis?" e "como você nomeou os clusters?". A palavra "pipeline" designa a sequência encadeada de transformações e do algoritmo. Dizer que uma análise é "reprodutível" significa que outra pessoa, com os mesmos dados e o mesmo código, obteria o mesmo resultado. Uma frase típica de quem domina o processo é: "os quatro perfis aparecem tanto no k-means quanto no Ward, são estáveis em reamostragem e se diferenciam na taxa de aprovação, que ficou fora do clustering".

## Síntese
Uma análise de clustering começa pela pergunta, que define a unidade de análise e os atributos. Os dados são pré-processados, com tratamento de faltantes, assimetria e escala, e cada decisão é registrada. Antes dos algoritmos, os dados são explorados visualmente. Rodar mais de um método com premissas diferentes aumenta a confiança no resultado. A avaliação combina métricas internas, estabilidade e validação externa com variáveis que ficaram de fora. A interpretação compara perfis de grupo, usa nomes descritivos e evita conclusões causais. O relato final documenta tudo o que for necessário para reprodução.

## Exercícios mentais
1. Por que a nota final dos alunos não deveria ser usada como atributo no clustering, se ela é tão informativa?
2. Um colega nomeou um grupo como "alunos preguiçosos". Que problema você vê nesse nome?
3. Você encontrou quatro grupos com k-means, mas o DBSCAN marcou 30% dos alunos como ruído e encontrou só dois grupos. O que você investigaria?

> [!success]- Respostas comentadas
> 1. Porque ela serviria melhor como validação externa. Se ficar de fora, e os grupos formados apenas pelo comportamento se diferenciarem na nota, isso é evidência de que os grupos captam algo relevante. Se entrar, essa verificação deixa de ser possível.
> 2. O nome atribui uma característica pessoal e uma causa que os dados não mostram. Um nome descritivo, baseado nos atributos medidos, como "baixa atividade e entregas no último dia", é mais preciso e evita conclusões indevidas.
> 3. Se os dados têm muitos casos atípicos que o k-means está forçando em grupos, se os quatro grupos do k-means são de fato regiões densas ou apenas divisões de uma nuvem contínua, e se o eps do DBSCAN está adequado. Comparar os perfis dos dois resultados e testar o HDBSCAN ajudaria a decidir.

## Minhas anotações

---
*Fontes deste módulo:* etapas do processo e papel do especialista: Metz e Monard (ICMC-USP, 2006). Estabilidade, avaliação por tarefa posterior e mudança de conclusões dentro de grupos: MIT 6.390, capítulo de clustering.

---
> [!tip] Terminou?
> Marque **concluido** nas propriedades no topo da nota.
>
> **Próximo módulo →** [[Módulo 8 - Modelos de mistura gaussiana]]
