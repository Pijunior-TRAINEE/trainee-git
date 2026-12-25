---
titulo: "Merge: juntar o trabalho à main"
trilha: "git"
nivel: "intermediário"
tempo_estimado: "30 minutos"
pre_requisitos: "[Módulo 3](modulo-03-branches.md)"
autor: "Pi Júnior"
revisor: "Equipe Técnica"
atualizado_em: "25/12/2026"
---

# Merge: juntar o trabalho à main

Ao final, você junta uma branch pronta à `main` e reconhece um *fast-forward* no histórico. Vem depois de [Branches](modulo-03-branches.md); o próximo é [Resolução de conflitos](modulo-05-resolucao-de-conflitos.md).

**Tempo:** cerca de 25 min, sem contar a nota e a entrega: 5 nesta página, 10 nas leituras indicadas e 10 no desafio.

## 1. O mapa

Quando o trabalho na branch está pronto, o **merge** traz as novidades para a linha oficial. Se a `main` não mudou nesse meio-tempo, o Git não precisa misturar nada: ele só avança a `main` até o último commit. É o **fast-forward** (avanço rápido), e o histórico continua em linha reta.

```mermaid
flowchart TB
    subgraph A[Antes]
        direction TB
        a1[tema azul<br/>main está aqui] --> a2[tema verde<br/>feature está aqui]
    end
    subgraph B[Depois do merge]
        direction TB
        b1[tema azul] --> b2[tema verde<br/>main e feature estão aqui]
    end
    A --> B
```

| Termo | O que é |
|---|---|
| `git merge` | Traz as alterações de outra branch para a branch **em que você está**. |
| Fast-forward | A `main` não mudou desde a separação, então o Git só avança o ponteiro dela até os commits mais novos. |

!!! info "Na Pi Júnior"
    O merge é a última porta de uma entrega. Cada pessoa trabalha na sua cópia, e é ele que transforma o esforço de cinco pessoas durante um mês em um único programa.

## 2. Na prática

Vá para a branch que **recebe**, confira onde está e só então chame o merge:

![Terminal: git switch main, git merge com Fast-forward, branch apagada e histórico em linha reta](../assets/git/git-07-fast-forward.png)

| Quero | Comando |
|---|---|
| Ir para quem recebe | `git switch main` |
| Confirmar onde estou | `git status` |
| Trazer a branch | `git merge <nome-da-branch>` |
| Ver as linhas se unindo | `git log --oneline --graph --decorate` |
| Apagar a branch já integrada | `git branch -d <nome-da-branch>` |

!!! warning "Confira antes de escrever merge"
    Rode `git status` e leia `On branch main`. Fazer o merge do lado errado é confuso de desfazer.

O erro mais comum é esquecer o `git switch main`. O Git não reclama, só não faz nada:

![Terminal: git merge responde Already up to date, e o git status mostra que a pessoa está na branch](../assets/git/git-12-merge-lado-errado.png)

**Leia:** a seção 1 (tipos de merge) e a seção 4.3 de [Git: Fundamentos, na Pi lib](https://pijunior-ufmg.github.io/pi-lib/tools/git/#branches-e-tipos-de-merge); e a parte de *fast-forward* em [O Básico de Ramificação e Mesclagem](https://git-scm.com/book/pt-br/v2/Ramificações-no-Git-O-Básico-de-Ramificação-e-Mesclagem) (10 min).

### Pronto para o desafio?

- [ ] Consigo explicar com minhas palavras o que é um fast-forward.
- [ ] Sei em qual branch preciso estar ao rodar o `git merge`.

## 3. Desafio: a alteração foi aprovada

O líder técnico aprovou a alteração que você fez no [módulo 3](modulo-03-branches.md). Continue na mesma pasta:

1. Faça o merge da `feature/alteracao-caracteristica` na `main`. Como a `main` não mudou, deve acontecer um *fast-forward*.
2. Confirme a junção com `git log --graph --oneline`.
3. Apague a branch integrada com `git branch -d`.

**Tempo sugerido:** 10 min. Abra uma pista por vez, só quando estiver realmente travado.

??? tip "Pista 1: por onde começar"
    O erro clássico é rodar o merge ainda dentro da feature. Vá para a `main` antes.

??? tip "Pista 2: um conceito útil"
    O merge "puxa": ele traz a branch que você citou para a branch onde você está.

## 4. Pergunta de pesquisa

Por que é boa prática apagar as branches locais depois do merge? Uma equipe acumula centenas de branches em poucos meses, e saber para que cada uma serve evita se perder entre elas. Responda em 3 a 6 linhas na nota, com as fontes e, se puder, como testou na prática.

## 5. Entrega

A entrega vai em `entregas/<seu-nome>/git/modulo-04/`, com a nota em `docs/nota-m04.md` e, em `entregaveis/`:

- `historico.txt`: saída de `git log --graph --oneline --all` depois do merge;
- `branches.txt`: saída de `git branch`, sem a branch apagada.

Branch, título do PR, modelo da nota e como é o retorno estão em [como entregar](https://pijunior-ufmg.github.io/pi-lib/tools/como-entregar/). Um exemplo do que contar na nota: "rodei o merge sem voltar para a `main`, e nada aconteceu; o `git status` mostrou que eu ainda estava na branch". A pasta de treino continua **fora** do seu fork.

- [ ] Na `main`, o arquivo `.md` mostra "Característica alterada" em vez de "Código base".
- [ ] A `feature/alteracao-caracteristica` não aparece mais no `git branch`.
