---
tipo: modulo
assunto: clustering
parte: base
modulo: 4
concluido: false
tempo_leitura: 15
tags: [clustering, avaliacao]
anterior: "[[Módulo 3 - K-means]]"
proximo: "[[Módulo 5 - Clustering hierárquico]]"
criado: 2026-12-14
---
# Módulo 4 - Quantos clusters e como avaliar

> ⏱ **Tempo de leitura:** cerca de 15 min

Mapa: [[Apostilas/Clustering/Introdução|Introdução]] · anterior: [[Módulo 3 - K-means]] · próximo: [[Módulo 5 - Clustering hierárquico]]

> [!abstract] Ao final deste módulo, você será capaz de
> escolher o número de clusters com critérios defensáveis, usar e interpretar as principais métricas de avaliação, distinguir validação interna de externa e verificar se os grupos são estáveis e úteis.

## Por que isto importa
No módulo anterior, vimos que o k-means sempre devolve exatamente k grupos, existam eles ou não. Isso deixa duas perguntas em aberto, e são justamente as que qualquer pessoa experiente fará ao ver um resultado de clustering: por que esse número de grupos, e como você sabe que esses grupos significam alguma coisa? Como não há rótulos para comparar, não existe uma "taxa de acerto" pronta. Avaliar clustering exige combinar vários tipos de evidência, e saber fazer isso é o que separa uma análise séria de uma figura bonita.

## O método do cotovelo
A primeira ideia que costuma surgir é escolher o k que produz a menor inércia. Ela não funciona, porque a inércia sempre diminui quando k aumenta: com mais centroides, cada ponto fica mais perto do seu representante, até o extremo em que cada ponto é o próprio centroide e a inércia vale zero.

O **método do cotovelo** contorna isso observando como a inércia cai. Roda-se o k-means para vários valores de k, por exemplo de 1 a 10, e faz-se um gráfico da inércia em função de k. No começo, cada grupo a mais reduz bastante a inércia, porque separa grupos que estavam misturados. A partir de certo ponto, novos grupos apenas subdividem grupos já coesos, e a queda fica pequena. O ponto em que a curva "dobra", como um cotovelo, sugere um bom valor de k.

Em alguns materiais aparece ainda uma regra de bolso, k ≈ √(n/2), sendo n o número de observações. Ela serve apenas como ponto de partida para um intervalo de busca, nunca como resposta.

O método é intuitivo e muito usado, mas tem um defeito sério: em dados reais, a curva frequentemente é suave e não há um cotovelo claro. Nesse caso, pessoas diferentes apontam cotovelos diferentes no mesmo gráfico. Ele deve ser tratado como uma indicação, nunca como prova.

## O coeficiente de silhueta
O **coeficiente de silhueta** é uma medida que avalia, para cada observação, se ela está bem encaixada no seu grupo. Para isso, calcula dois valores. O primeiro, chamado a, é a distância média entre a observação e os outros membros do seu próprio grupo; mede a coesão. O segundo, chamado b, é a distância média entre a observação e os membros do grupo vizinho mais próximo; mede a separação. A silhueta da observação é dada por (b − a) dividido pelo maior entre a e b.

O resultado sempre fica entre −1 e 1. Valores próximos de 1 indicam que a observação está muito mais perto do próprio grupo do que do vizinho, ou seja, está bem agrupada. Valores próximos de 0 indicam que ela está na fronteira entre dois grupos. Valores negativos indicam que ela está, em média, mais perto de outro grupo do que do seu, o que sugere atribuição errada.

A média das silhuetas de todas as observações resume a qualidade do agrupamento inteiro e pode ser usada para comparar diferentes valores de k: escolhe-se aquele com maior silhueta média. Mais informativo ainda é o **gráfico de silhueta**, que mostra a silhueta de cada observação agrupada por cluster. Ele revela, por exemplo, um cluster com muitos valores negativos ou um cluster muito maior do que os outros.

```python
from sklearn.metrics import silhouette_score

for k in range(2, 9):
    rotulos = KMeans(n_clusters=k, n_init=10, random_state=42).fit_predict(X)
    print(k, silhouette_score(X, rotulos))
```

> [!termo] Coeficiente de silhueta
> Medida entre −1 e 1 que compara a distância de uma observação ao próprio grupo com a distância ao grupo vizinho. Quanto maior, melhor a observação está agrupada.

> [!pense] Pense
> Por que o coeficiente de silhueta não pode ser calculado para k igual a 1?

## Outras métricas internas
Métricas que avaliam o agrupamento usando apenas os próprios dados, sem informação externa, são chamadas de **métricas de validação interna**. Além da silhueta, duas são comuns. O **índice de Calinski-Harabasz** compara a dispersão entre os grupos com a dispersão dentro deles; quanto maior, melhor. O **índice de Davies-Bouldin** mede, para cada grupo, a semelhança com o grupo mais parecido com ele; quanto menor, melhor.

Em textos em português, você também vai encontrar a divisão dos critérios de validação em três tipos: **internos**, que avaliam o agrupamento só com os próprios dados; **externos**, que comparam com uma referência conhecida; e **relativos**, que comparam vários agrupamentos entre si, por exemplo com diferentes valores de k ou algoritmos, escolhendo o melhor segundo algum índice.

Todas essas métricas compartilham uma limitação que é fácil esquecer: elas medem o quanto os grupos são compactos e separados segundo uma ideia geométrica particular, que favorece grupos esféricos. Um agrupamento correto de formatos curvos, como o que o DBSCAN encontra, pode ter silhueta baixa, enquanto um agrupamento sem sentido de dados esféricos pode ter silhueta alta. Métricas internas ajudam a comparar opções, mas não dizem se os grupos têm significado.

## Validação externa
Às vezes existe alguma informação conhecida que não foi usada no clustering, como a turma de cada aluno, a nota final ou uma classificação feita por especialistas. Comparar os grupos encontrados com essa informação é chamado de **validação externa**.

A métrica mais usada para isso é o **índice de Rand ajustado** (ARI). Ele compara duas formas de dividir os mesmos elementos, verificando, para cada par de elementos, se as duas divisões concordam em colocá-los juntos ou separados, e corrige o resultado pelo que seria esperado ao acaso. Vale 1 quando as divisões são idênticas e fica em torno de 0 quando a concordância não é maior do que a de uma divisão aleatória. Uma propriedade importante é que ele não se importa com os nomes dos grupos: se o algoritmo chamou de "grupo 2" o que a referência chama de "grupo A", isso não afeta o resultado.

Outra medida externa intuitiva é a **pureza**: para cada cluster, conta-se quantos elementos pertencem à classe mais frequente nele, e soma-se isso sobre todos os clusters, dividindo pelo total. O problema é que ela favorece agrupamentos com muitos grupos: se cada elemento for um cluster sozinho, a pureza é máxima. Por isso, deve ser usada junto com outras medidas.

Em pesquisa, uma forma comum de validação externa é verificar se os grupos se diferenciam em uma variável que não entrou na análise. Se os grupos de alunos foram formados apenas a partir do comportamento na plataforma e, depois, mostram taxas de aprovação muito diferentes, isso é evidência de que capturaram algo relevante.

## Estabilidade
Um bom agrupamento deveria ser **estável**, isto é, não mudar muito quando os dados mudam um pouco. Se você roda o clustering em uma amostra de 80% dos alunos e depois em outra amostra de 80%, os grupos encontrados deveriam ser parecidos. Se mudam completamente, é provável que o algoritmo esteja dividindo ruído, e não estrutura.

A forma prática de testar isso é repetir o clustering em várias subamostras ou com pequenas perturbações e comparar os resultados entre si usando o ARI nas observações em comum. Estabilidade alta não prova que os grupos são significativos, mas instabilidade alta é um forte sinal de alerta.

## Interpretabilidade e utilidade
O critério final, e muitas vezes o mais importante, é se os grupos podem ser descritos de forma clara e se essa descrição é útil para a pergunta da pesquisa. Isso se faz olhando para os perfis de cada grupo: médias ou medianas dos atributos, distribuições, exemplos típicos. Se cada grupo puder ser resumido em uma frase coerente, como "alunos que submetem muito e erram muito, concentrados na véspera do prazo", e essa descrição ajudar a responder a pergunta, o agrupamento cumpriu seu papel.

Uma suposição comum é que existe um k correto que as métricas vão revelar. Na prática, as métricas frequentemente discordam entre si, e a escolha final combina vários critérios: cotovelo, silhueta, estabilidade e, sobretudo, interpretabilidade. Escolher quatro grupos porque três misturam perfis claramente diferentes e cinco criam um grupo que não se distingue de outro é uma justificativa perfeitamente legítima, desde que seja explicitada.

> [!aprofundamento]- Aprofundamento (opcional): estatística de gap e testes de tendência de agrupamento
> A **estatística de gap**, proposta por Tibshirani, Walther e Hastie em 2001, formaliza o método do cotovelo. Ela compara a inércia obtida nos dados reais com a inércia média obtida em conjuntos de dados aleatórios sem estrutura, gerados no mesmo intervalo dos dados. O k escolhido é aquele em que a diferença entre as duas, o gap, é grande o suficiente, segundo uma regra que leva em conta a variabilidade das simulações.
>
> Antes mesmo de escolher k, pode-se perguntar se os dados têm alguma tendência a formar grupos. A **estatística de Hopkins** compara as distâncias entre pontos reais e seus vizinhos com as distâncias entre pontos gerados aleatoriamente e seus vizinhos nos dados. Valores próximos de 0,5 indicam dados sem estrutura; valores próximos de 1 indicam tendência forte a agrupamento (a convenção pode estar invertida dependendo da implementação, então convém conferir a documentação).

## Como falar sobre isso
Em uma conversa técnica, você vai ouvir "como você escolheu o k?", "qual foi a silhueta?", "você testou a estabilidade?" e "os clusters são interpretáveis?". Dizer que fez "validação interna" significa que usou métricas como silhueta ou Davies-Bouldin; "validação externa" significa que comparou com alguma informação independente, como notas ou rótulos de especialistas. Uma frase típica de quem domina o assunto é: "a silhueta sugeria três, mas o quatro separava um perfil que importa para a pergunta, e os quatro grupos se mostraram estáveis em reamostragens".

## Síntese
Como o clustering não tem rótulos, avaliá-lo exige combinar evidências. O método do cotovelo observa onde a queda da inércia desacelera, mas costuma ser ambíguo. O coeficiente de silhueta compara coesão e separação de cada observação e permite comparar valores de k. Métricas internas favorecem grupos esféricos e não garantem significado. A validação externa, com o índice de Rand ajustado ou com variáveis que não entraram na análise, verifica se os grupos se relacionam com algo conhecido. A estabilidade testa se os grupos sobrevivem a pequenas mudanças nos dados. E a interpretabilidade decide se o resultado é útil. Uma boa justificativa de k cita mais de um desses critérios.

## Exercícios mentais
1. Por que escolher o k com a menor inércia é um erro?
2. Um agrupamento tem silhueta média de 0,15. O que isso sugere, e o que você investigaria em seguida?
3. Um colega diz que seus clusters de alunos estão validados porque a silhueta é 0,6. Que pergunta você faria a ele?

> [!success]- Respostas comentadas
> 1. Porque a inércia sempre diminui com mais grupos, chegando a zero quando cada ponto é seu próprio grupo. Esse critério escolheria sempre o maior k testado.
> 2. Sugere estrutura fraca: muitas observações estão perto da fronteira entre grupos. Vale olhar o gráfico de silhueta por cluster, testar outros valores de k, outros algoritmos e outros atributos, e verificar se os dados têm tendência real a formar grupos.
> 3. Se os grupos foram verificados de alguma outra forma: se são estáveis em subamostras, se se diferenciam em variáveis que não entraram na análise e se podem ser interpretados de modo útil para a pergunta. Uma silhueta alta indica grupos geometricamente bem separados, não grupos com significado.

## Minhas anotações

---
*Fontes deste módulo:* critérios interno, externo e relativo: Metz e Monard (ICMC-USP, 2006). Pureza e índice de Rand: Stanford CS276. Estabilidade e interpretabilidade: MIT 6.390. Regra √(n/2) e silhueta: slides adaptados de UIUC CS412.

---
> [!tip] Terminou?
> Marque **concluido** nas propriedades no topo da nota.
>
> **Próximo módulo →** [[Módulo 5 - Clustering hierárquico]]
