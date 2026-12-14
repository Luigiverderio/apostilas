---
tipo: introducao
assunto: git
tags: [git]
criado: 2026-12-14
---
# Git

Git é a ferramenta de controle de versão mais usada no desenvolvimento de software. Praticamente toda equipe de programação, de projetos pessoais a grandes empresas, usa Git para registrar a evolução do código e coordenar o trabalho de várias pessoas ao mesmo tempo.

Ao terminar esta apostila, você será capaz de versionar seus próprios projetos, colaborar em um repositório compartilhado e acompanhar com segurança uma conversa técnica sobre commits, branches, merges e pull requests.

> Esta pasta é um **exemplo** curto do formato. Apenas o Módulo 1 está escrito.

## Seu progresso
```base
filters:
  and:
    - file.inFolder("Apostilas/Git")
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
- [[Módulo 1 - Controle de versão]]

## Parte 2 · Base
- Módulo 2 - Repositório, commit e histórico *(planejado)*
- Módulo 3 - Branches *(planejado)*
- Módulo 4 - Merge e conflitos *(planejado)*
- Módulo 5 - Repositórios remotos e GitHub *(planejado)*
- Módulo 6 - Fluxo de trabalho em equipe e pull requests *(planejado)*

## Parte 3 · Aprofundamento (opcional)
- Módulo 7 - Rebase e reescrita de histórico *(planejado)*
- Módulo 8 - Como o Git funciona por dentro *(planejado)*

## Projeto final
**Proposta.** Crie um repositório para um projeto pessoal pequeno, publique-o no GitHub e simule um fluxo de equipe: abra uma branch, faça alterações, crie um pull request, provoque e resolva um conflito e faça o merge.

**Como saber se deu certo.** O histórico conta a história do projeto só pelas mensagens de commit, e o conflito foi resolvido sem perder nenhuma das duas alterações.

**Para conversar.** Por que você usou uma branch em vez de alterar direto a principal? O que causou o conflito e como você decidiu o que manter?

## Glossário
Clique no termo para ir ao módulo que o apresenta.

- [[Módulo 1 - Controle de versão|Commit]]
- [[Módulo 1 - Controle de versão|Controle de versão]]
- [[Módulo 1 - Controle de versão|Distribuído e centralizado]]
- [[Módulo 1 - Controle de versão|GitHub]]
- [[Módulo 1 - Controle de versão|Histórico]]
- [[Módulo 1 - Controle de versão|Repositório]]

---
Voltar para [[Início]]
