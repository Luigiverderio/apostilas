# CLAUDE.md — Vault de apostilas

Esta pasta é uma vault do Obsidian com apostilas do Luigi. Ao criar ou editar uma apostila, siga estas regras. Se a skill `criar-apostila` estiver disponível, use-a; ela tem o processo completo.

## Objetivo de toda apostila
Apostila completa: ao terminar de ler, o Luigi consegue conversar com pessoas técnicas no assunto. Vai da introdução até a base para fazer qualquer coisa, e depois o aprofundamento.

## Antes de escrever: pesquisa obrigatória
1. Busque na internet PDFs e notas de aula atuais de universidades consolidadas (ex.: Stanford, Harvard, MIT, Illinois/UIUC, USP, Unicamp).
2. Leia e extraia o conteúdo (definições, algoritmos, exemplos, cuidados, terminologia em português).
3. Só depois escreva. Cite as fontes no fim de cada módulo (*Fontes deste módulo:*) e liste todas em "Fontes consultadas" na Introdução. Nunca invente fonte; se um PDF exigir login, não cite.

## Estrutura (pasta `Apostilas/<Assunto>/`)
- `Introdução.md` (template `_templates/Introdução.md`): apresentação em 2 parágrafos, bloco `base` de progresso, lista de módulos por parte, **Projeto final**, **Glossário** e **Fontes consultadas**.
- `Módulo N - <Nome do módulo>.md` (template `_templates/Módulo.md`), de 6 a 10 módulos:
  - Parte 1 · Introdução, Parte 2 · Base (essencial), Parte 3 · Aprofundamento (opcional).
  - Nomes específicos (o Obsidian resolve links pelo nome; evite nomes que se repitam entre apostilas).
- Não colocar "como ler" dentro das apostilas: isso fica só em `Como ler as apostilas.md` na raiz.
- Adicionar a apostila em `Início.md` com `[[Apostilas/<Assunto>/Introdução|<Assunto>]]`.

## Propriedades do módulo
`tipo: modulo`, `assunto`, `parte` (`introducao` | `base` | `aprofundamento`), `modulo` (número), `concluido: false` (checkbox), `tempo_leitura` (minutos, número), `tags`, `anterior`, `proximo`, `criado`.

## Escrita
- Prosa profissional e correta, em parágrafos. Nada de esqueleto de tópicos.
- Termos técnicos em **negrito** na primeira vez, definidos logo em seguida em linguagem simples (caixa `[!termo]` para os principais).
- Problemas complexos: primeiro uma analogia simples, depois a precisão técnica.
- Exemplos concretos (`[!example]`) e exercícios mentais no meio do texto (`[!pense]`).
- Equívocos: sem seção fixa de erros. Quando fizer sentido, um parágrafo no próprio texto sobre o que as pessoas costumam pensar errado ou presumir.
- Aprofundamento sempre marcado: caixa `> [!aprofundamento]- Aprofundamento (opcional): <tema>`; módulos da Parte 3 começam com uma caixa `[!aprofundamento]` avisando que são opcionais.
- Código só quando ajuda, curto.

## Seções de cada módulo (nesta ordem)
Linha `> ⏱ **Tempo de leitura:** cerca de N min` logo abaixo do título (N = palavras ÷ 180, arredondado para cima em múltiplos de 5) → Navegação → caixa "Ao final deste módulo, você será capaz de" → Por que isto importa → seções de conteúdo → Como falar sobre isso (vocabulário e frases típicas de profissionais) → Síntese (um parágrafo) → Exercícios mentais (3) → Respostas comentadas (`[!success]-`, fechada) → Minhas anotações → Fontes deste módulo → caixa final `[!tip] Terminou?` com lembrete de marcar **concluido** e link **Próximo módulo →** (no último, link de volta à Introdução).

## Glossário (na Introdução)
Lista em ordem alfabética, cada termo é um link para o módulo que o apresenta: `- [[Módulo 3 - K-means|Centroide]]`. Serve de revisão final.

## Onde gravar
A vault fica no computador do Luigi em `C:\Users\luigi\Desktop\Acadêmico\Apostilas`. Grave lá direto; não mande zip. Responda sempre em português.
