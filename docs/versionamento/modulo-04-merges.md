---
titulo: "Módulo 4: Integrando Códigos e Fast-Forward (Merge)"
trilha: "git"
nivel: "intermediário"
tempo_estimado: "30 minutos"
pre_requisitos: "Módulo 3"
autor: "Pi Júnior"
revisor: "Equipe Técnica"
atualizado_em: "15/11/2026"
---

# Módulo 4: Integrando Códigos e Fast-Forward (Merge)

## Objetivos de aprendizagem

Ao final do módulo, o trainee será capaz de:

- Unir (merge) ramificações finalizadas de volta à ramificação principal.
- Perceber e verificar a aplicação de um *Fast-Forward* no histórico.

---

## 1. Mapa do conceito

### O que é

Depois de o trabalho em uma branch estar maduro e pronto para o cliente, precisamos de trazer essas novidades de volta para o documento oficial. Chamamos a isto **Merge** (união). Se o documento oficial não sofreu outras alterações nesse meio-tempo, o Git aplica o *Fast-Forward* (avanço rápido), alinhando a história linearmente.

### Por que importa na Pi Júnior

O *Merge* é a porta final de qualquer entrega. Na equipe, todos trabalham nas suas cópias. É este processo matemático seguro que permite que o resultado dos esforços de cinco programadores durante um mês culminem em um único software unificado e coeso.

### Como se conecta com o resto

- **Vem antes:** Criar Branches e fazer Commits.
- **Vem depois:** Conflitos de Merge (quando arquivos sobrepõem) - Módulo 5.

### Vocabulário-chave

| Termo | O que significa (em uma linha) |
|-------|--------------------------------|
| **git merge** | Comando que incorpora as alterações de uma branch dentro da branch em que se encontra. |
| **Fast-forward** | Quando o histórico não ramificou efetivamente; o Git apenas avança o ponteiro principal para apanhar os commits mais recentes. |

---

## 2. Mínimo para começar

### O essencial

- **Ir para o destino final:** `git switch main` (Primeiro, sempre vá para o local que vai RECEBER o código).
- **Chamar a união:** `git merge <nome-da-branch-filha>` (Puxa e mescla os registros paralelos para cá).
- **Ver a visualização gráfica:** `git log --oneline --graph --decorate` (Mostra como as linhas se uniram).

### Preparação do ambiente

Sempre utilize `git status` para confirmar que se encontra de fato na `main` antes de escrever a palavra `merge`. Fazer o merge no lado errado é confuso de desfazer.

### Material de apoio na Pi lib

!!! info "Leia antes de começar"
    [Git: Fundamentos](https://pijunior-ufmg.github.io/pi-lib/tools/git/): seção 1 (tipos de merge) e seção 4.3. O conteúdo de base fica na Pi lib; este módulo só traz o mínimo e o desafio.

### Referências curadas

| Recurso | Tipo | Idioma | Tempo | O que aproveitar |
|---------|------|--------|-------|------------------|
| [Documentação: Básicos do Merge](https://git-scm.com/book/pt-br/v2/Ramificações-no-Git-O-Básico-de-Ramificação-e-Mesclagem) | documentação | pt | 10 min | Focar exclusivamente na seção de *Fast-forward*. |

### Estou pronto para o desafio?

- [ ] Consigo explicar com minhas palavras o que o mapa do conceito descreve.
- [ ] Sei qual branch deve receber o comando.

---

## 3. Desafio aberto

### Contexto

Você finalizou e validou a sua nova funcionalidade (a alteração da característica) na sua ramificação isolada, construída no desafio do módulo anterior. Agora, a alteração foi aprovada e o líder técnico deu autorização para integrar o código ao projeto oficial.

### Enunciado

Faça o processo de merge da ramificação `feature/alteracao-caracteristica` de volta à `main`. Como a `main` não recebeu modificações externas enquanto você trabalhava, garanta que seja efetuado um *fast-forward* limpo. Em seguida, mantenha o repositório organizado fazendo a limpeza e apagando a ramificação que já foi integrada.

### Requisitos e restrições

* Deve ser efetuado um log com grafos (`git log --graph --oneline`) para confirmar a junção das linhas.
* A ramificação isolada deve ser deletada localmente após a junção com o comando `git branch -d`.


* Tempo sugerido para o desafio: 10 minutos.

### Pistas

Abra uma pista por vez, só quando estiver realmente travado.

??? tip "Pista 1: por onde começar"

    O erro clássico é esquecer de voltar para a `main` e tentar fazer o merge estando na branch da feature. Certifique-se através do comando `git switch main` antes de dar a ordem de merge.

??? tip "Pista 2: uma ferramenta ou conceito útil"

    Lembre-se que o merge "puxa" as alterações da branch especificada para a branch onde você está posicionado no momento.

### Critérios de pronto

O desafio está concluído quando:

* [ ] O arquivo `.md` na `main` passa a exibir definitivamente o texto "Característica alterada" em vez de "Código base".


* [ ] O branch `feature/alteracao-caracteristica` desaparece completamente ao listar as ramificações com `git branch`.

## 4. Pergunta de pesquisa

### A pergunta

Por que é uma boa prática e higiene de projeto eliminar as branches locais após realizar o merge?

### Por que essa pergunta

A equipe acumula centenas de *branches* em poucos meses. Saber a utilidade orgânica das mesmas é vital para evitar poluirmos a área de navegação.

---

## 5. Entregável documentado

### O que entregar

1. As **evidências** do desafio (veja abaixo).
2. Uma **nota em Markdown** com o modelo abaixo.

**Onde entregar:** no seu fork deste repositório, em `entregas/<seu-nome>/git/modulo-04/`, por meio de um **Pull Request** para a `main`.

- **Branch:** `feat/git-m04-<seu-nome>`
- **Título do PR e dos commits:** `feat(git-m04): descrição curta`
- **Nome da nota:** `docs/nota-m04.md`

### Evidências e estrutura de arquivos

!!! warning "O repositório do exercício fica fora do seu fork"
    O desafio pede `git init` e vários commits. Faça tudo em uma pasta de treino **fora** do fork (ex.: `~/treino-git-m04/`). Se houver uma pasta `.git` dentro de `entregas/`, o PR quebra (vira um submódulo). Para entregar, copie para `entregaveis/` apenas as evidências em texto:

    - `historico.txt`: saída de `git log --graph --oneline --all` após o merge
    - `branches.txt`: saída de `git branch` mostrando que a branch foi removida

```text
entregas/<seu-nome>/git/modulo-04/
├── docs/
│   └── nota-m04.md
├── entregaveis/
│   └── (evidências listadas acima)
└── README.md                  # Como reproduzir o exercício, passo a passo
```

Observações:

- O `README.md` deve explicar **como executar** o que foi feito, em passos que outra pessoa consiga repetir.
- Este módulo não tem código: não crie `src/` nem `pyproject.toml`.
- Nomes de arquivos e pastas em minúsculas, sem acentos e sem espaços (use hífen).

### Modelo da nota

````markdown
# Módulo 4: Integrando Códigos e Fast-Forward (Merge): nota de [Seu Nome]

## Contexto
O que eu precisava resolver, em 2 ou 3 frases. (Ex: Precisava integrar a funcionalidade da branch `feature/coleta-precos` de volta à `main` de forma limpa usando fast-forward).

## O que eu fiz
As decisões principais, na ordem em que aconteceram.
Inclua trechos de código ou comandos importantes em blocos com a linguagem indicada (ex: `git switch main` e `git merge feature/coleta-precos`).

## O que deu errado e como resolvi
Pelo menos um erro, dúvida ou beco sem saída que encontrei, e como saí dele. (Ex: esqueci de mudar para a main antes de fazer o merge e percebi pelo `git status`).

## Resposta à pergunta de pesquisa
Minha resposta sobre por que é uma boa prática eliminar as branches locais após realizar o merge, com minhas palavras.

**Fontes:**
- [Título da fonte](link)

## Como reproduzir
Passos para outra pessoa conseguir repetir meu resultado, desde a troca de branch até a deleção da branch antiga.

## Dúvidas que ficaram
O que ainda não está claro para mim sobre o processo de merge ou fast-forward.
````

### Como a nota é avaliada

Veja a rubrica (funciona, entendimento, pesquisa, documentação e autonomia) em "Como a nota é avaliada", no `README.md` do repositório.
