---
tipo: modulo
assunto: clustering
parte: introducao
modulo: 1
concluido: false
tempo_leitura: 10
tags: [clustering]
anterior: 
proximo: "[[Módulo 2 - Dados, atributos e distância]]"
criado: 2026-12-14
---
# Módulo 1 - O que é clustering

> ⏱ **Tempo de leitura:** cerca de 10 min

Mapa: [[Apostilas/Clustering/Introdução|Introdução]] · próximo: [[Módulo 2 - Dados, atributos e distância]]

> [!abstract] Ao final deste módulo, você será capaz de
> explicar o que é clustering, diferenciá-lo da classificação, reconhecer problemas em que ele é útil e entender por que não existe um "agrupamento correto" único.

## Por que isto importa
Imagine que você recebeu os registros de mil alunos de uma disciplina de programação: quantas vezes cada um submeteu código, quanto tempo levou para acertar os exercícios, quantos erros de compilação cometeu, em que horários estudou. Ninguém rotulou esses alunos como "persistente", "apressado" ou "desengajado". Ainda assim, é razoável suspeitar que existem padrões, isto é, grupos de alunos que se comportam de maneira parecida. A pergunta é como encontrá-los sem decidir de antemão quais são.

É exatamente esse o problema que o clustering resolve. Em vez de partir de categorias conhecidas e ensinar um modelo a reconhecê-las, ele parte apenas dos dados e procura uma estrutura de grupos que já esteja lá. Por isso, costuma ser uma das primeiras ferramentas usadas quando se quer conhecer um conjunto de dados novo.

## Agrupar por semelhança
**Clustering** é a tarefa de dividir um conjunto de elementos em grupos, chamados **clusters**, de forma que elementos do mesmo grupo sejam parecidos entre si e diferentes dos elementos de outros grupos. Essas duas ideias recebem nomes técnicos: deseja-se alta **coesão** (semelhança dentro do grupo) e alta **separação** (diferença entre grupos).

Uma imagem útil é a de alguém organizando uma gaveta cheia de objetos sem nenhuma instrução. Naturalmente, a pessoa junta canetas com canetas, clipes com clipes, moedas com moedas. Ninguém lhe deu as categorias; ela as percebeu observando as características dos objetos. Um algoritmo de clustering faz algo análogo, mas com números: cada elemento é descrito por um conjunto de medidas, e o algoritmo procura elementos cujas medidas sejam próximas.

> [!termo] Cluster
> Grupo de elementos considerados semelhantes entre si segundo algum critério. O plural em português costuma ser "clusters"; em textos acadêmicos também se usa "agrupamentos".

Na literatura, essa ideia aparece em três formulações clássicas, que vale conhecer porque cada uma inspira uma família de algoritmos: um cluster é um conjunto de elementos semelhantes entre si; um cluster é um conjunto de pontos em que a distância entre quaisquer dois membros é menor do que a distância entre um membro e um ponto de fora; e um cluster é uma região conectada de alta densidade, separada de outras por regiões de baixa densidade.

O ponto decisivo nessa definição é a expressão "segundo algum critério". Semelhança não é uma propriedade absoluta dos dados: depende de quais características você escolheu observar e de como mede a diferença entre elas. A mesma gaveta pode ser organizada por tipo de objeto, por cor ou por tamanho, e cada organização é legítima. Essa ideia vai voltar ao longo de toda a apostila.

> [!example] Exemplo
> Uma loja virtual descreve cada cliente pela frequência de compra, pelo valor médio gasto e pelo tempo desde a última compra. Um algoritmo de clustering pode encontrar, por exemplo, um grupo de clientes que compra pouco mas gasta muito, outro que compra com frequência itens baratos e um terceiro que não compra há meses. Esses grupos, chamados de segmentos, orientam campanhas diferentes para cada perfil.

## Supervisionado e não supervisionado
Em aprendizado de máquina, a distinção mais importante para entender o clustering é entre aprendizado supervisionado e não supervisionado.

No **aprendizado supervisionado**, cada exemplo dos dados vem acompanhado da resposta correta, chamada **rótulo**. Um modelo que aprende a dizer se um e-mail é spam foi treinado com milhares de e-mails já marcados como "spam" ou "não spam". A tarefa de atribuir uma categoria conhecida a um elemento novo se chama **classificação**.

No **aprendizado não supervisionado**, não há rótulos. O algoritmo recebe apenas as características dos elementos e precisa descobrir sozinho alguma estrutura. Clustering é o exemplo mais conhecido dessa família.

A confusão entre clustering e classificação é muito comum, porque as duas tarefas terminam com cada elemento associado a um grupo. A diferença está em de onde vêm os grupos. Na classificação, as categorias existem antes do modelo e são definidas por pessoas. No clustering, os grupos são produzidos pelo algoritmo, não têm nome e precisam ser interpretados depois. Um algoritmo de clustering nunca vai lhe dizer "este é o grupo dos alunos desengajados"; ele dirá "estes 140 alunos formam o grupo 2", e caberá a você examinar o grupo 2 e descobrir o que ele tem de particular.

> [!pense] Pense
> Uma escola quer prever quais alunos vão reprovar, usando as notas de turmas anteriores, em que já se sabe quem reprovou. Isso é clustering ou classificação? E se a escola quisesse apenas descobrir se existem tipos diferentes de trajetória de notas ao longo do semestre?

## Para que se usa clustering
As aplicações de clustering costumam cair em quatro finalidades. A primeira é **exploração**: entender a estrutura de um conjunto de dados que você ainda não conhece. A segunda é **segmentação**: dividir uma população em perfis para tratá-los de maneira diferente, como em marketing ou em intervenções pedagógicas. A terceira é **resumo**: substituir milhares de elementos por alguns poucos representantes, o que facilita a análise e a visualização. A quarta é **detecção de anomalias**: elementos que não se encaixam bem em nenhum grupo podem indicar fraudes, falhas ou casos raros que merecem atenção.

Em pesquisa educacional com dados de plataformas de programação, o clustering é usado principalmente para segmentação e exploração. Agrupar alunos por padrões de submissão, por exemplo, pode revelar perfis de estratégia de estudo que não seriam visíveis olhando apenas a nota final.

## Não existe um agrupamento único correto
Uma suposição comum de quem está começando é imaginar que os dados contêm "os clusters verdadeiros" e que o trabalho do algoritmo é encontrá-los, como quem acha um objeto escondido. Na maioria dos problemas reais, não é assim. Diferentes algoritmos, diferentes medidas de distância e diferentes escolhas de características produzem agrupamentos diferentes, e vários deles podem ser úteis. O clustering é melhor entendido como uma lente: ele revela uma estrutura possível, cuja utilidade depende da pergunta que você está fazendo. Por isso, um resultado de clustering sempre precisa ser interpretado e justificado, e nunca deve ser apresentado como uma verdade sobre os dados.

> [!aprofundamento]- Aprofundamento (opcional): o teorema da impossibilidade de Kleinberg
> Em 2002, Jon Kleinberg propôs três propriedades que pareceriam desejáveis em qualquer método de clustering: funcionar igual se todas as distâncias forem multiplicadas pela mesma constante (invariância de escala), ser capaz de produzir qualquer partição possível dependendo dos dados (riqueza) e manter o resultado quando elementos do mesmo grupo ficam mais próximos e elementos de grupos diferentes ficam mais distantes (consistência). Ele demonstrou que nenhum método consegue satisfazer as três ao mesmo tempo. O resultado é uma formalização elegante da ideia deste tópico: todo algoritmo de clustering faz escolhas, e não há um critério universal de agrupamento correto.

## Tipos de algoritmo
Existem dezenas de algoritmos de clustering, mas quase todos pertencem a algumas poucas famílias, que você vai estudar nos próximos módulos. Os **algoritmos por partição**, como o k-means, dividem os dados em um número fixo de grupos, escolhido de antemão. Os **algoritmos hierárquicos** constroem uma árvore de agrupamentos, do mais fino ao mais grosso, e permitem escolher depois o nível de detalhe. Os **algoritmos por densidade**, como o DBSCAN, definem clusters como regiões onde há muitos pontos próximos, separadas por regiões vazias, e conseguem marcar pontos isolados como ruído. Por fim, os **algoritmos baseados em modelos**, como as misturas gaussianas, supõem que os dados foram gerados por uma combinação de distribuições de probabilidade e tentam descobrir quais.

Outra distinção útil é entre **clustering rígido** (*hard clustering*), em que cada elemento pertence a exatamente um grupo, e **clustering suave** (*soft clustering*), em que cada elemento tem um grau de pertencimento a cada grupo, como "70% no grupo A e 30% no grupo B".

## Como falar sobre isso
Em conversas técnicas, é comum ouvir "rodei um k-means com k igual a quatro", "os clusters ficaram bem separados", "esse ponto é um outlier, não caiu em cluster nenhum" ou "precisamos interpretar os clusters". Dizer que uma análise é "não supervisionada" significa que não havia rótulos. Quando alguém pergunta "como você validou os clusters?", está perguntando que evidência você tem de que os grupos fazem sentido, assunto do Módulo 4. E se alguém disser "isso é classificação, não clustering", provavelmente está apontando que os grupos já eram conhecidos antes da análise.

## Síntese
Clustering é a tarefa de agrupar elementos semelhantes sem conhecer os grupos de antemão, o que o coloca no campo do aprendizado não supervisionado e o diferencia da classificação. Ele serve para explorar dados, segmentar populações, resumir informação e encontrar anomalias. Como a noção de semelhança depende das características escolhidas e da forma de medi-las, não existe um agrupamento único correto, e todo resultado precisa ser interpretado. Os algoritmos se dividem em famílias, por partição, hierárquicos, por densidade e baseados em modelos, que serão estudadas a seguir.

## Exercícios mentais
1. Explique a diferença entre clustering e classificação para alguém que nunca estudou aprendizado de máquina, usando um exemplo do cotidiano.
2. Por que dizer "o algoritmo encontrou os três tipos de aluno que existem na turma" é uma afirmação arriscada?
3. Em que situação um clustering suave seria mais adequado do que um rígido?

> [!success]- Respostas comentadas
> 1. Na classificação, alguém já definiu as categorias e o modelo aprende a reconhecê-las, como separar e-mails em "spam" e "não spam" a partir de exemplos marcados. No clustering, ninguém define as categorias: o algoritmo junta o que é parecido, como alguém organizando uma gaveta sem instrução, e depois uma pessoa interpreta os grupos.
> 2. Porque o resultado depende das características usadas, da medida de distância e do algoritmo. Outras escolhas poderiam produzir dois ou cinco grupos igualmente defensáveis. O correto é dizer que, com aquelas escolhas, emergiram três perfis, e justificar por que eles são úteis.
> 3. Quando os elementos podem legitimamente compartilhar características de mais de um grupo, como um aluno que se comporta como "persistente" em algumas semanas e como "desengajado" em outras. Forçá-lo a um só grupo esconderia essa ambiguidade.

## Minhas anotações

---
*Fontes deste módulo:* definição, aprendizado não supervisionado e as três formulações clássicas de cluster: Stanford CS229 (k-means), Harvard CS181 (aula 13) e Metz e Monard (ICMC-USP, 2006). Rígido e suave, plano e hierárquico: Stanford CS276, aula 14.

---
> [!tip] Terminou?
> Marque **concluido** nas propriedades no topo da nota.
>
> **Próximo módulo →** [[Módulo 2 - Dados, atributos e distância]]
