---
titulo: "Branches: trabalhar sem mexer na versão oficial"
trilha: "git"
nivel: "intermediário"
tempo_estimado: "30 minutos"
pre_requisitos: "[Módulo 2](modulo-02-commits-e-historico.md)"
autor: "Pi Júnior"
revisor: "Equipe Técnica"
atualizado_em: "25/12/2026"
---

# Branches: trabalhar sem mexer na versão oficial

Ao final, você explica por que não se trabalha direto na `main` e cria, troca e apaga branches. Vem depois de [Commits](modulo-02-commits-e-historico.md); o próximo é [Merge](modulo-04-merges.md).

**Tempo:** cerca de 50 min, sem contar a nota e a entrega: 5 nesta página, 15 nas leituras indicadas e 30 no desafio.

## 1. O mapa

Uma **branch** é uma linha de trabalho separada. Você experimenta nela sem tocar na `main`, a linha oficial. Ao trocar de branch, os arquivos da pasta mudam de verdade para o estado daquela linha.

```mermaid
flowchart TB
    A[tema azul] -- fica na main --> B[main<br/>continua azul]
    A -- git switch -c --> C[feature/tema-verde<br/>muda para verde]
```

| Termo | O que é |
|---|---|
| Branch | Linha independente de desenvolvimento, como `feature/grafico-vendas`. |
| `main` | A branch principal, que guarda o código estável. |

!!! warning "Regra de ouro da Pi Júnior: nunca desenvolvemos na main"
    A `main` é a versão que o cliente recebe. Se você está fazendo um gráfico novo e o cliente pede uma correção urgente, basta trocar de branch, corrigir e voltar. O que está pela metade não afeta a versão oficial.

## 2. Na prática

Criar uma branch, mudar um arquivo nela e voltar para a `main`:

![Terminal: git switch -c cria a branch, o arquivo fica verde nela e continua azul na main](../assets/git/git-06-branches.png)

| Quero | Comando |
|---|---|
| Ver as branches (a atual tem um `*`) | `git branch` |
| Criar uma branch e entrar nela | `git switch -c <nome>` |
| Trocar de branch | `git switch <nome>` |
| Apagar uma branch que não uso mais | `git branch -d <nome>` |

**Teste:** rode `git branch` em um projeto com pelo menos um commit. Deve aparecer `* main`. Sem nenhum commit a lista vem vazia, porque ainda não há história de onde ramificar: faça o primeiro commit na `main` antes de criar outra branch.

**Leia:** a seção 4.3 de [Git: Fundamentos, na Pi lib](https://pijunior-ufmg.github.io/pi-lib/tools/git/#43-operacoes-com-branches); e [O Básico de Ramificação e Mesclagem](https://git-scm.com/book/pt-br/v2/Ramificações-no-Git-O-Básico-de-Ramificação-e-Mesclagem), prestando atenção nos desenhos em que os commits se separam em duas linhas (15 min).

### Pronto para o desafio?

- [ ] Consigo explicar com minhas palavras o que é uma branch.
- [ ] O teste acima mostrou `* main`.

## 3. Desafio: a mudança que não aparece na main

Pediram uma alteração no projeto, mas o arquivo da `main` precisa ficar intocado, porque será apresentado durante a semana.

1. Crie uma pasta, inicie o repositório e faça um commit na `main` com um arquivo `.md` que diga "Código base".
2. A partir da `main`, crie a branch `feature/alteracao-caracteristica`.
3. Nela, troque o texto por "Característica alterada" e faça o commit.
4. Volte para a `main`, liste os commits e prove que a alteração sumiu do arquivo.

Guarde esta pasta: o próximo módulo continua a partir dela.

**Tempo sugerido:** 30 min. Abra uma pista por vez, só quando estiver realmente travado.

??? tip "Pista 1: por onde começar"
    Faça o primeiro commit na `main` antes do `git switch -c`: a branch precisa de um ponto de partida.

??? tip "Pista 2: um conceito útil"
    Trocar de branch muda na hora os arquivos do seu disco e do seu editor. Deixe o arquivo aberto no VS Code e observe.

## 4. Pergunta de pesquisa

Cedo ou tarde, esta mensagem aparece:

![Terminal: o git switch é recusado porque o tema.txt tem alterações que seriam sobrescritas](../assets/git/git-13-troca-bloqueada.png)

Por que o Git às vezes não deixa trocar de branch, com um erro de *overwrite*, e pede um commit antes do `git switch`? Essa trava aparece no dia a dia; entender que não dá para trocar de linha com alterações soltas evita o pânico. Responda em 3 a 6 linhas na nota, com as fontes e, se puder, como testou na prática.

## 5. Entrega

Faça o desafio em uma pasta de treino **fora** do seu fork, como `~/treino-git-m03/`. A entrega vai em `entregas/<seu-nome>/git/modulo-03/`, com a nota em `docs/nota-m03.md` e, em `entregaveis/`:

- `historico.txt`: saída de `git log --graph --oneline --all`;
- `branches.txt`: saída de `git branch`.

Branch, título do PR, modelo da nota e como é o retorno estão em [como entregar](https://pijunior-ufmg.github.io/pi-lib/tools/como-entregar/). Um exemplo do que contar na nota: "criei a branch antes do primeiro commit, e a `main` sumiu da lista; vi no `git branch`; recomecei com um commit na `main`".

- [ ] Na `feature/alteracao-caracteristica`, o `git log` mostra o commit com a alteração.
- [ ] De volta à `main`, o arquivo `.md` mostra "Código base" na hora.
