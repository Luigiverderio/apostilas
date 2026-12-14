---
tipo: introducao
assunto: 
tags: []
criado: {{date}}
---
# <Assunto>

Parágrafo de apresentação: o que é o assunto, onde aparece no mundo real e por que vale a pena estudá-lo.

Parágrafo de objetivo: o que o leitor será capaz de fazer e de discutir com profissionais da área ao terminar a apostila.

## Seu progresso
```base
filters:
  and:
    - file.inFolder("Apostilas/<Assunto>")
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
- [[Módulo 1 - ]]

## Parte 2 · Base
- [[Módulo 2 - ]]

## Parte 3 · Aprofundamento (opcional)
- [[Módulo N - ]]

## Projeto final
**Proposta.** 

**Etapas.**
1. 

**Como saber se deu certo.** 

**Para conversar.** 

## Glossário
Clique no termo para ir ao módulo que o apresenta.

- [[Módulo 1 - |Termo]]

## Fontes consultadas
- 

---
Voltar para [[Início]]
