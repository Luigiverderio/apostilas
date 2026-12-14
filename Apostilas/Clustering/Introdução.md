---
tipo: introducao
assunto: clustering
tags: [clustering, machine-learning]
criado: 2026-12-14
---
# Clustering

Clustering, ou agrupamento, é a tarefa de organizar um conjunto de dados em grupos de elementos parecidos entre si, sem que ninguém tenha dito antes quais grupos existem. É uma das técnicas mais usadas de aprendizado de máquina não supervisionado e aparece em segmentação de clientes, análise de comportamento de usuários, biologia, detecção de anomalias e, com frequência, em pesquisa educacional, quando se quer descobrir perfis de alunos a partir dos dados que eles deixam em uma plataforma.

Ao terminar esta apostila, você será capaz de explicar como os principais algoritmos de clustering funcionam, escolher entre eles de acordo com o problema, preparar os dados corretamente, avaliar se os grupos encontrados fazem sentido e discutir com segurança decisões como a escolha do número de clusters, da medida de distância e da forma de validar os resultados. Os trechos de código usam Python com scikit-learn, mas os conceitos não dependem de linguagem.

## Seu progresso
```base
filters:
  and:
    - file.inFolder("Apostilas/Clustering")
    - tipo == "modulo"
views:
  - type: table
    name: Módulos
    order:
      - file.name
      - parte
      - tempo_leitura
      - concluido
    sort:
      - property: modulo
        direction: ASC
```

## Parte 1 · Introdução
- [[Módulo 1 - O que é clustering]]

## Parte 2 · Base
- [[Módulo 2 - Dados, atributos e distância]]
- [[Módulo 3 - K-means]]
- [[Módulo 4 - Quantos clusters e como avaliar]]
- [[Módulo 5 - Clustering hierárquico]]
- [[Módulo 6 - Clustering por densidade com DBSCAN]]
- [[Módulo 7 - Clustering na prática do início ao fim]]

## Parte 3 · Aprofundamento (opcional)
- [[Módulo 8 - Modelos de mistura gaussiana]]
- [[Módulo 9 - Alta dimensão, dados mistos e outros algoritmos]]

## Projeto final
Faça depois de concluir a Parte 2.

**Proposta.** Escolha um conjunto de dados real com pelo menos algumas centenas de observações e uma pergunta clara. Uma opção alinhada à pesquisa educacional é agrupar alunos de uma disciplina de programação pelo comportamento em uma plataforma de exercícios. Outra, de acesso livre, é o conjunto de dados de clientes de atacado do repositório da UCI. Conduza a análise completa descrita no Módulo 7 e escreva um relatório curto.

**Etapas.**
1. Escreva a pergunta e defina a unidade de análise.
2. Construa de 4 a 8 atributos, justificando cada um, e verifique as correlações entre eles.
3. Pré-processe os dados (faltantes, assimetria, padronização) e registre cada decisão.
4. Rode k-means com vários valores de k, um hierárquico de Ward e um DBSCAN ou HDBSCAN.
5. Escolha o número de grupos combinando cotovelo, silhueta, estabilidade em subamostras e interpretabilidade.
6. Valide com uma variável que ficou de fora do clustering.
7. Monte a tabela de perfis por grupo, nas unidades originais, e dê nomes descritivos aos grupos.

**Como saber se deu certo.** Cada grupo pode ser descrito em uma frase, os grupos se mantêm em subamostras, pelo menos dois algoritmos concordam razoavelmente (índice de Rand ajustado acima de 0,5) e o relatório permite que outra pessoa reproduza a análise.

**Para conversar.** Prepare respostas para as perguntas que um especialista faria: por que esses atributos? Por que esse k? Por que esse algoritmo e não outro? Como você sabe que os grupos não são ruído? O que os grupos não dizem?

## Glossário
Clique no termo para ir ao módulo que o apresenta.

- [[Módulo 8 - Modelos de mistura gaussiana|AIC e BIC]]
- [[Módulo 5 - Clustering hierárquico|Aglomerativo]]
- [[Módulo 1 - O que é clustering|Aprendizado não supervisionado]]
- [[Módulo 2 - Dados, atributos e distância|Atributo (feature)]]
- [[Módulo 3 - K-means|Centroide]]
- [[Módulo 4 - Quantos clusters e como avaliar|Coeficiente de silhueta]]
- [[Módulo 1 - O que é clustering|Coesão e separação]]
- [[Módulo 3 - K-means|Convergência]]
- [[Módulo 5 - Clustering hierárquico|Critério de ligação (linkage)]]
- [[Módulo 4 - Quantos clusters e como avaliar|Critérios interno, externo e relativo]]
- [[Módulo 1 - O que é clustering|Cluster]]
- [[Módulo 9 - Alta dimensão, dados mistos e outros algoritmos|Clustering espectral]]
- [[Módulo 1 - O que é clustering|Clustering rígido e suave]]
- [[Módulo 6 - Clustering por densidade com DBSCAN|DBSCAN]]
- [[Módulo 5 - Clustering hierárquico|Dendrograma]]
- [[Módulo 2 - Dados, atributos e distância|Distância do cosseno]]
- [[Módulo 2 - Dados, atributos e distância|Distância euclidiana]]
- [[Módulo 9 - Alta dimensão, dados mistos e outros algoritmos|Distância de Gower]]
- [[Módulo 2 - Dados, atributos e distância|Distância de Manhattan]]
- [[Módulo 5 - Clustering hierárquico|Efeito de encadeamento]]
- [[Módulo 9 - Alta dimensão, dados mistos e outros algoritmos|Embeddings]]
- [[Módulo 6 - Clustering por densidade com DBSCAN|Eps e min_samples]]
- [[Módulo 4 - Quantos clusters e como avaliar|Estabilidade]]
- [[Módulo 8 - Modelos de mistura gaussiana|EM (Expectation-Maximization)]]
- [[Módulo 6 - Clustering por densidade com DBSCAN|HDBSCAN]]
- [[Módulo 4 - Quantos clusters e como avaliar|Índice de Rand ajustado (ARI)]]
- [[Módulo 3 - K-means|Inércia (WCSS)]]
- [[Módulo 3 - K-means|K-means]]
- [[Módulo 3 - K-means|K-means++]]
- [[Módulo 3 - K-means|K-medoids]]
- [[Módulo 9 - Alta dimensão, dados mistos e outros algoritmos|K-modes e k-prototypes]]
- [[Módulo 9 - Alta dimensão, dados mistos e outros algoritmos|Maldição da dimensionalidade]]
- [[Módulo 8 - Modelos de mistura gaussiana|Matriz de covariância]]
- [[Módulo 4 - Quantos clusters e como avaliar|Método do cotovelo]]
- [[Módulo 5 - Clustering hierárquico|Método de Ward]]
- [[Módulo 3 - K-means|Mínimo local]]
- [[Módulo 8 - Modelos de mistura gaussiana|Modelo de mistura gaussiana (GMM)]]
- [[Módulo 2 - Dados, atributos e distância|Normalização e padronização (z-score)]]
- [[Módulo 7 - Clustering na prática do início ao fim|Paradoxo de Simpson]]
- [[Módulo 7 - Clustering na prática do início ao fim|PCA]]
- [[Módulo 7 - Clustering na prática do início ao fim|Pipeline]]
- [[Módulo 6 - Clustering por densidade com DBSCAN|Ponto núcleo, de borda e ruído]]
- [[Módulo 4 - Quantos clusters e como avaliar|Pureza]]
- [[Módulo 8 - Modelos de mistura gaussiana|Responsabilidade]]
- [[Módulo 9 - Alta dimensão, dados mistos e outros algoritmos|t-SNE e UMAP]]
- [[Módulo 7 - Clustering na prática do início ao fim|Unidade de análise]]
- [[Módulo 2 - Dados, atributos e distância|Vetor e espaço de atributos]]

## Fontes consultadas
- Stanford CS229, notas sobre k-means: https://cs229.stanford.edu/notes2022fall/kmeans.pdf
- Stanford CS276, aula 14 (clustering): https://web.stanford.edu/class/cs276/handouts/lecture14-clustering.pdf
- Stanford STATS 305C, clustering e modelos de mistura: https://web.stanford.edu/class/stats305c/lectures/Clustering.html
- Harvard CS181, aula 13 (clustering): https://harvard-ml-courses.github.io/cs181-web-2021/files/lecture13_slides.pdf
- Cluster analysis: basic concepts, slides adaptados de UIUC CS412 (Jiawei Han): https://ysu1989.github.io/courses/sp20/cse5243/Clustering-BasicConcepts.pdf
- MIT 6.390, capítulo de clustering: https://introml.mit.edu/_static/fall24/LectureNotes/chapter_Clustering.pdf
- Metz, J.; Monard, M. C. *Estudo e análise das diversas representações e estruturas de dados utilizadas nos algoritmos de clustering hierárquico*. Relatório Técnico 269, ICMC-USP, 2006: https://web.icmc.usp.br/SCATUSU/RT/Relatorios_Tecnicos/BIBLIOTECA_113_RT_269.pdf

---
Voltar para [[Início]]
