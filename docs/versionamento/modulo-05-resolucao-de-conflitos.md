---
titulo: "Resolução de conflitos"
trilha: "git"
nivel: "avançado"
tempo_estimado: "40 minutos"
pre_requisitos: "[Módulo 4](modulo-04-merges.md)"
autor: "Pi Júnior"
revisor: "Equipe Técnica"
atualizado_em: "25/12/2026"
---

# Resolução de conflitos

Ao final, você entende por que um conflito acontece, lê as marcações que o Git coloca no arquivo e resolve sem quebrar o projeto. Vem depois de [Merge](modulo-04-merges.md); o próximo é o [desafio final](modulo-06-exercicio-final.md).

**Tempo:** cerca de 35 min, sem contar a nota e a entrega: 5 nesta página, 15 nas leituras indicadas e 15 no desafio.

## 1. O mapa

Um **conflito** acontece quando duas branches mudam a **mesma linha** do mesmo arquivo. O Git não adivinha qual vale: ele para, marca o trecho e pergunta. A decisão é sempre de uma pessoa.

```mermaid
flowchart TB
    A[A linha era<br/>cor: verde] --> B[Na main<br/>cor: preto]
    A --> C[Na feature/tema-roxo<br/>cor: roxo]
    B --> D{git merge:<br/>qual vale?}
    C --> D
    D --> E[Você decide<br/>e fecha o merge]
```

| Termo | O que é |
|---|---|
| Conflito de merge | O Git parado, esperando você escolher entre duas versões da mesma linha. |
| `HEAD` | A versão da branch em que você está, a que recebe. |

!!! info "Na Pi Júnior"
    Conflito **não é erro nem código corrompido**. É uma pergunta, comum em qualquer trabalho em equipe. Quem sabe disso lê a mensagem e resolve; quem não sabe trava.

## 2. Na prática

**1. O Git avisa.** Ao ver `CONFLICT`, pare e leia:

![Terminal: o merge para com CONFLICT, o git status mostra both modified e lembra do git merge --abort](../assets/git/git-08-conflito.png)

**2. Abra o arquivo.** O Git escreveu as duas versões dentro dele:

![Arquivo com as marcações: a versão da main entre HEAD e os iguais, e a da outra branch entre os iguais e a seta final](../assets/git/git-09-marcadores.png)

No VS Code, as versões aparecem coloridas, com atalhos acima delas:

![VS Code mostrando um conflito, com as opções Accept Current, Incoming e Both Changes](../assets/git/git-10-vscode-conflito.png)

**3. Decida.** Fique com uma versão ou combine as duas, e apague **todas** as marcações (`<<<<<<<`, `=======` e `>>>>>>>`). Salve o arquivo.

**4. Feche o merge:**

![Terminal: git add avisa que resolveu, git commit fecha o merge e o histórico mostra as linhas separando e juntando](../assets/git/git-11-conflito-resolvido.png)

!!! tip "Abriu um editor de texto estranho?"
    O `git commit` sem `-m` abre um editor com a mensagem do merge já pronta. No Ubuntu costuma ser o *nano*: aperte `Ctrl + O`, `Enter` e `Ctrl + X`. Para pular essa tela, use `git commit --no-edit`.

!!! danger "Botão de pânico"
    Ficou confuso? `git merge --abort` cancela o merge e deixa tudo como estava antes.

**Leia:** a seção 4.4 de [Git: Fundamentos, na Pi lib](https://pijunior-ufmg.github.io/pi-lib/tools/git/#44-resolucao-de-conflitos-de-merge); e [Conflitos Básicos de Mesclagem](https://git-scm.com/book/pt-br/v2/Ramificações-no-Git-O-Básico-de-Ramificação-e-Mesclagem#_basic_merge_conflicts), para ver outro exemplo das marcações (15 min).

### Pronto para o desafio?

- [ ] Sei qual versão está acima do `=======` (a minha, `HEAD`) e qual está abaixo (a que chega).

## 3. Desafio: provoque um conflito

Para perder o medo, treine em um ambiente controlado: você vai criar o conflito de propósito.

1. Na `main`, crie `config.py` com `TIMEOUT = 10` e faça o commit.
2. Na branch `feature/timeout-maior`, mude para `TIMEOUT = 30` e faça o commit.
3. Volte à `main`, mude a mesma linha para `TIMEOUT = 15` e faça o commit.
4. Na `main`, rode `git merge feature/timeout-maior`. O conflito vai aparecer.
5. Resolva à mão, mantendo a alteração da funcionalidade nova: `TIMEOUT = 30`.

O commit final não pode ter nenhuma marcação (`<<<<<<<`, `=======`, `>>>>>>>`).

**Tempo sugerido:** 15 min. Abra uma pista por vez, só quando estiver realmente travado.

??? tip "Pista 1: por onde começar"
    Leia com calma o terminal depois do merge: o `git status` mostra o arquivo em vermelho, como *both modified*.

??? tip "Pista 2: um conceito útil"
    Abra o `config.py` no editor e apague as linhas que o Git inseriu, até restar só `TIMEOUT = 30`.

??? tip "Pista 3: um ponto de atenção"
    O Git não fecha o merge sozinho. Rode `git add config.py` e depois `git commit`, sem `-m`, para usar a mensagem pronta.

## 4. Pergunta de pesquisa

Pensando nos projetos de scraping e dashboards, quais são as duas atitudes que mais diminuem a chance de conflitos difíceis? Um conflito longo pode atrasar um projeto inteiro, e prevenir é a melhor política. Responda em 3 a 6 linhas na nota, com as fontes e, se puder, como testou na prática. Para buscar: *como evitar merge conflicts git*, *commit frequente git best practices*.

## 5. Entrega

Faça o desafio em uma pasta de treino **fora** do seu fork, como `~/treino-git-m05/`. A entrega vai em `entregas/<seu-nome>/git/modulo-05/`, com a nota em `docs/nota-m05.md` e, em `entregaveis/`:

- `historico.txt`: saída de `git log --graph --oneline --all` depois de resolver;
- `config-final.txt`: cópia do `config.py` resolvido, sem marcações.

Branch, título do PR, modelo da nota e como é o retorno estão em [como entregar](https://pijunior-ufmg.github.io/pi-lib/tools/como-entregar/). Um exemplo do que contar na nota: "resolvi o conflito, mas esqueci o `git add` e o Git não deixou fazer o commit; percebi lendo o `git status`".

- [ ] O `config.py` tem só `TIMEOUT = 30` e continua sendo Python válido.
- [ ] O `git log --graph --oneline` mostra as linhas se separando e se juntando em um commit de merge.
