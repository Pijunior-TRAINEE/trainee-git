---
titulo: "Módulo 5: Resolução de Conflitos de Merge"
trilha: "git"
nivel: "avançado"
tempo_estimado: "40 minutos"
pre_requisitos: "Módulo 4"
autor: "Pi Júnior"
revisor: "Equipe Técnica"
atualizado_em: "15/11/2026"
---

# Módulo 5: Resolução de Conflitos de Merge

## Objetivos de aprendizagem

Ao final do módulo, o trainee será capaz de:

- Desmistificar e compreender a raiz de um conflito de código no Git.
- Identificar as marcações injetadas nos ficheiros aquando de um conflito (`<<<` e `>>>`).
- Resolver e finalizar em segurança um evento de conflito manual sem quebrar o sistema.

---

## 1. Mapa do conceito

### O que é

Um conflito acontece se dois programadores (ou duas branches) alterarem exatamente a mesma secção de código do mesmo ficheiro em tempos distintos. Ao fazer o merge, o Git, sendo uma máquina, paralisa e injeta marcações no código a questionar: "Qual destas duas realidades é a correta?". A decisão tem de ser sempre humana.

### Por que importa na Pi Júnior

O medo do conflito (merge conflict) causa pânico e estagnação aos membros mais juniores da equipa. Entender que isto **não é um erro ou código corrompido**, mas apenas um processo de escolha em fila de espera de equipe, é essencial para manter a paz de espírito nos projetos.

### Como se conecta com o resto

- **Vem antes:** Compreensão profunda de Branches e Merges (Módulos 3 e 4).

### Vocabulário-chave

| Termo | O que significa (em uma linha) |
|-------|--------------------------------|
| **Conflito de Merge** | Estado de paragem do Git quando duas linhas divergem sob o mesmo código editado. |
| **HEAD** | A versão da branch em que você se encontra no momento atual (recebedora). |

---

## 2. Mínimo para começar

### O essencial

- **O marcador `<<<<<<< HEAD` e `=======`**: Representa a linha exata de código da SUA versão atual.
- **O marcador `=======` e `>>>>>>> feature`**: Representa a linha equivalente que está a vir do OUTRO trabalho.
- **Apagar e Salvar**: Para resolver o conflito, a sua única tarefa é decidir quem vence (ou combinar), apagar as marcações de setas inseridas pelo Git, guardar o documento, fazer `git add` e registar com o `commit`.
- **Botão de Pânico:** `git merge --abort` (Se tudo ficar muito confuso e quiser cancelar o merge voltando tudo como estava originalmente).

### Preparação do ambiente

Sempre que a mensagem vermelha `CONFLICT (content)` disparar no terminal, pare imediatamente qualquer linha de comandos e abra o seu editor de texto normal (como o VS Code). O Git injetou o conflito visual diretamente dentro do seu código.

### Referências curadas

| Recurso | Tipo | Idioma | Tempo | O que aproveitar |
|---------|------|--------|-------|------------------|
| [Documentação Oficial: Conflitos Básicos](https://git-scm.com/book/pt-br/v2/Ramificações-no-Git-O-Básico-de-Ramificação-e-Mesclagem#_basic_merge_conflicts) | documentação | pt | 15 min | Entender visualmente como o git injeta os caracteres na linha afetada. |

### Estou pronto para o desafio?

- [ ] Entendo como interpretar as secções do topo (HEAD) e as de baixo (Feature) durante o aviso visual.

---

## 3. Desafio aberto

### Contexto

Para perder o medo, é necessário combater num ambiente controlado. Vamos provocar intencionalmente um embate de códigos num ficheiro de parametrização.

### Enunciado

Estando na branch inicial (`main`), crie e comite um ficheiro `config.py` com uma variável numérica de limite de tempo (`TIMEOUT = 10`). Em um ambiente paralelo (branch `feature/timeout-maior`), modifique este número (`TIMEOUT = 30`). Volte à base original (`main`) e crie uma mudança divergente no mesmo ficheiro e na mesma linha (`TIMEOUT = 15`). Faça a união (merge) da branch de funcionalidade na `main` e, em seguida, corrija manualmente o conflito gerado para manter a alteração da nova funcionalidade.

### Requisitos e restrições

* Variável inicial no ficheiro `config.py` na branch base `main`: `TIMEOUT = 10`.
* Modificação feita na branch `feature/timeout-maior`: `TIMEOUT = 30` (com commit isolado nesta branch).
* Modificação na base `main`: `TIMEOUT = 15` (com commit local feito na mesma linha).
* A união (`git merge feature/timeout-maior`) disparará o alerta de conflito. O resultado purificado no ficheiro deve conter o limite `TIMEOUT = 30`.
* Todas as anotações visuais da fusão devem ser suprimidas. É estritamente proibido efetuar o registo final (commit) possuindo as setas direcionais e os marcadores da triagem (`<<<<<<<`, `=======`, `>>>>>>>`).
* Tempo sugerido: 15 minutos.

### Pistas

Abra uma pista por vez, só quando estiver realmente travado.

??? tip "Pista 1: por onde começar"

    Leia com calma o estado do terminal após a tentativa de merge: o `git status` exibirá o ficheiro em letras encarnadas indicando "*both modified*".

??? tip "Pista 2: uma ferramenta ou conceito útil"

    Abra o ficheiro `config.py` no seu editor. Apague manualmente as linhas intrusas inseridas pelo Git, restando apenas e exclusivamente a formatação que dita `TIMEOUT = 30`.

??? tip "Pista 3: um ponto de atenção"

    O Git não faz o fecho automático após a triagem manual. É obrigatório dar a ordem final avisando a máquina da resolução: execute `git add config.py` e, logo a seguir, apenas `git commit` (sem usar `-m`, permitindo que o Git abra o editor de texto com a mensagem padrão de merge).

### Critérios de pronto

O desafio está concluído quando:

* [ ] O ficheiro `config.py` não quebrar a sintaxe do Python e apresentar apenas a diretriz correta (`TIMEOUT = 30`).
* [ ] O mapa sequencial com gráficos (`git log --graph --oneline`) registar o instante de bifurcação e a sua mescla posterior (commit de merge não linear).

---

## 4. Pergunta de pesquisa

### A pergunta

Considerando o guia de boas práticas dos nossos projetos de Scraping e Dashboards, cite as duas atitudes e rotinas mais cruciais que um programador local pode adotar para diminuir as chances de chocar-se contra outros conflitos severos?

### Por que essa pergunta

Conflitos de merge longos podem atrasar um projeto inteiro. A melhor política na programação cooperativa assenta sempre em abordagens preventivas.

### Por onde começar 

- Palavras-chave: como evitar merge conflicts git, commit frequente git best practices.

---

## 5. Entregável documentado

### O que entregar

1. O resultado do desafio (código, arquivos ou link), conforme os critérios de pronto.
2. Uma **nota em Markdown** com o modelo abaixo.

**Onde entregar:** no seu fork deste repositório, dentro da pasta exclusiva `entregas/<seu-nome>/versionamento/modulo-05/`, por meio de um **Pull Request** para a `main` com título no padrão `feat(git-m05): entrega <seu-nome>`.

**Nome do arquivo:** `docs/nota-resolucao-conflitos-<seu-nome>.md`

### Estrutura de arquivos sugerida

O seu entregável deve seguir a organização de diretórios do repositório/branch:

```text
.
├── docs/                                  # Documentação extra, diagramas, esquemas ou notas
│   └── nota-resolucao-conflitos-<seu-nome>.md # Nota em Markdown com a reflexão e respostas
├── src/                                   # Código-fonte (desafios com código)
│   └── config.py                          # Arquivo Python onde ocorreu o conflito e a resolução
├── entregaveis/                           # Artefatos textuais, relatórios, PDFs ou exports
│   └── .gitkeep
└── README.md                              # Apresentação do projeto/desafio e como executar

```

Observações:

* O `README.md` deve explicar **como executar** o que foi feito, em passos que outra pessoa consiga repetir.
* O `.gitkeep` é um arquivo vazio que serve só para o Git versionar a pasta `entregaveis/` mesmo sem conteúdo (o Git não versiona pastas vazias). Quando a pasta tiver arquivos de verdade, ele pode ser apagado.
* Desafios sem código mantêm a pasta `src/` na estrutura, para que todos os módulos tenham a mesma organização.
* Nomes de arquivos e pastas em minúsculas, sem acentos e sem espaços (use hífen).

### Modelo da nota

```markdown
# Módulo 5 Resolução de Conflitos de Merge: nota de [Seu Nome]

## Contexto
O que eu precisava resolver, em 2 ou 3 frases. (Ex: Precisava provocar um conflito intencional no arquivo `config.py` editando a variável de timeout em duas branches diferentes, para então resolvê-lo manualmente de forma segura).

## O que eu fiz
As decisões principais, na ordem em que aconteceram.
Inclua trechos de código ou comandos importantes em blocos com a linguagem indicada (ex: `git merge feature/timeout-maior` e a edição do código apagando as marcações `<<<<<<< HEAD`).

## O que deu errado e como resolvi
Pelo menos um erro, dúvida ou beco sem saída que encontrei, e como saí dele. (Ex: resolvi o conflito no código, mas esqueci de executar `git add config.py` e o Git não deixou fazer o commit de fechamento. Percebi o erro lendo o `git status`).

## Resposta à pergunta de pesquisa
Minha resposta sobre quais são as duas atitudes e rotinas mais cruciais que um programador pode adotar para diminuir as chances de chocar-se contra outros conflitos severos, com minhas palavras.

**Fontes:**
- [Título da fonte](link)

## Como reproduzir
Passos para outra pessoa conseguir repetir a criação do conflito (com os commits paralelos na mesma linha) e os comandos exatos de resolução e commit de merge.

## Dúvidas que ficaram
O que ainda não está claro para mim sobre a leitura de grafos, resolução de conflitos ou trabalho em equipe.

```