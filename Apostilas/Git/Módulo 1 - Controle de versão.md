---
tipo: modulo
assunto: git
parte: introducao
modulo: 1
concluido: false
tempo_leitura: 10
tags: [git]
anterior: 
proximo: 
criado: 2026-12-14
---
# Módulo 1 - Controle de versão

> ⏱ **Tempo de leitura:** cerca de 10 min

Mapa: [[Apostilas/Git/Introdução|Introdução]]

> [!abstract] Ao final deste módulo, você será capaz de
> explicar o que é controle de versão, que problema ele resolve e por que o Git se tornou o padrão da indústria.

## Por que isto importa
Quase todo mundo já passou por uma pasta cheia de arquivos chamados `relatorio_final.docx`, `relatorio_final_v2.docx` e `relatorio_final_agora_vai.docx`. Essa é uma tentativa improvisada de guardar a história de um trabalho: cada cópia representa um momento, e o nome tenta dizer o que mudou. O método funciona enquanto o projeto é pequeno e há uma só pessoa envolvida. Quando o trabalho cresce, ou quando várias pessoas editam os mesmos arquivos, ele desmorona: ninguém sabe qual é a versão correta, mudanças se perdem e desfazer um erro vira uma investigação.

Em software, esse problema é muito mais grave. Um sistema pode ter milhares de arquivos alterados todos os dias por dezenas de pessoas, e uma única linha errada pode derrubar um serviço inteiro. Foi para resolver isso que surgiram as ferramentas de controle de versão.

## O que é controle de versão
**Controle de versão** é a prática de registrar, de forma organizada, cada alteração feita em um conjunto de arquivos ao longo do tempo, de modo que seja possível saber o que mudou, quando, por quem e por quê, e voltar a qualquer estado anterior.

A analogia mais útil é a de um álbum de fotografias. Em vez de guardar cópias inteiras do projeto a cada mudança, a pessoa decide em quais momentos vale a pena "tirar uma foto" do estado atual e escreve uma legenda explicando o que aconteceu desde a foto anterior. O conjunto dessas fotos, em ordem, forma o **histórico** do projeto.

> [!termo] Commit
> Cada "foto" registrada no histórico. Um commit guarda o estado dos arquivos, o autor, a data e uma mensagem que descreve a alteração.

Essa ideia simples traz três benefícios que justificam todo o resto. O primeiro é a **reversibilidade**: se algo quebrou, é possível voltar a um commit em que tudo funcionava. O segundo é a **rastreabilidade**: diante de um problema, é possível descobrir exatamente qual alteração o introduziu. O terceiro é a **colaboração**: várias pessoas podem trabalhar em paralelo e depois combinar seus trabalhos de forma controlada.

> [!example] Exemplo
> Uma aplicação começa a calcular errado a média dos alunos. Consultando o histórico, a equipe vê que a última versão correta foi a de terça-feira e que, na quarta, um commit com a mensagem "ajusta arredondamento" alterou a função de média. Em poucos minutos, o problema está localizado e pode ser desfeito sem afetar o resto do sistema.

> [!pense] Pense
> Se você trabalhasse em um projeto com outras quatro pessoas sem nenhum controle de versão, como faria para juntar as alterações de todos no fim da semana? Quais problemas você imagina que surgiriam?

## Centralizado e distribuído
As primeiras ferramentas populares de controle de versão eram **centralizadas**: existia um único servidor com o histórico completo, e cada pessoa trabalhava conectada a ele. Se o servidor ficasse fora do ar, ninguém conseguia registrar alterações; se ele fosse perdido, o histórico ia junto.

O Git, criado em 2005 por Linus Torvalds para o desenvolvimento do kernel do Linux, é um sistema **distribuído**. Cada pessoa que trabalha no projeto tem, no próprio computador, uma cópia completa do histórico. Isso permite registrar commits sem internet, torna o trabalho muito mais rápido e faz com que cada cópia funcione, na prática, como um backup.

> [!termo] Repositório
> O diretório do projeto junto com todo o seu histórico de versões. No Git, cada pessoa tem um repositório completo na própria máquina.

É comum, no início, tratar **Git** e **GitHub** como a mesma coisa, mas são coisas diferentes. Git é a ferramenta que registra o histórico e roda no seu computador. GitHub é um serviço na internet que hospeda repositórios Git e acrescenta recursos de colaboração, como a revisão de código. É possível usar Git sem GitHub, e existem alternativas a ele, como GitLab e Bitbucket. Pela mesma razão, ter um projeto no Git não equivale a ter backup: um repositório que existe só no seu computador desaparece junto com ele.

> [!aprofundamento]- Aprofundamento (opcional): como o Git guarda as versões
> Apesar da analogia das fotografias, o Git não copia o projeto inteiro a cada commit. Ele armazena o conteúdo de cada arquivo uma única vez, identificado por um código calculado a partir do próprio conteúdo (um *hash*). Quando um arquivo não muda entre dois commits, o novo commit simplesmente aponta para o mesmo conteúdo já guardado. Por isso o histórico ocupa pouco espaço mesmo após milhares de commits. Esse modelo, chamado de armazenamento endereçado por conteúdo, será detalhado no Módulo 8.

## Como falar sobre isso
Em conversas técnicas, você vai ouvir frases como "faz um commit disso", "qual commit quebrou o build?", "isso está no histórico" ou "clona o repositório". Dizer que algo foi "versionado" significa que está sob controle de versão. Quando alguém pergunta "está no Git?", geralmente quer saber se a alteração já foi registrada em um commit e compartilhada com a equipe.

## Síntese
Controle de versão é o registro organizado da evolução de um projeto, feito por meio de commits que capturam o estado dos arquivos em momentos escolhidos. Ele permite desfazer erros, rastrear a origem de problemas e colaborar em paralelo. O Git é um sistema distribuído, em que cada pessoa tem o histórico completo, e se tornou o padrão da indústria. O GitHub, por sua vez, é um serviço que hospeda repositórios Git, não o Git em si.

## Exercícios mentais
1. Explique, sem usar a palavra "versão", o que é um commit.
2. Por que um sistema distribuído continua funcionando se o servidor principal sair do ar?
3. Um colega diz: "não preciso de backup, meu projeto está no Git". Em que situação ele está errado?

> [!success]- Respostas comentadas
> 1. É um registro do estado dos arquivos em um momento escolhido, acompanhado de autor, data e uma mensagem que explica a mudança.
> 2. Porque cada pessoa tem uma cópia completa do histórico. É possível continuar registrando commits localmente e sincronizar quando o servidor voltar.
> 3. Se o repositório existir apenas no computador dele. Um defeito no disco apagaria o projeto e todo o histórico. Ter o repositório também em um serviço remoto resolve isso.

## Minhas anotações

---
> [!tip] Terminou?
> Marque **concluido** nas propriedades no topo da nota.
>
> **Próximo módulo →** Módulo 2 *(ainda não escrito)*
