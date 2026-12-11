---
titulo: "Módulo 2: O Ciclo de Vida dos Arquivos e Commits"
trilha: "git"
nivel: "iniciante"
tempo_estimado: "30 minutos"
pre_requisitos: "Módulo 1"
autor: "Pi Júnior"
revisor: "Equipe Técnica"
atualizado_em: "15/11/2026"
---

# Módulo 2: O Ciclo de Vida dos Arquivos e Commits
## Objetivos de aprendizagem

Ao final do módulo, o trainee será capaz de:

- Preparar alterações específicas para o registro na *staging area*.
- Registrar histórico permanentemente escrevendo boas mensagens de commit.
- Consultar o registro e ler a árvore de histórico e o seu hash.

---

## 1. Mapa do conceito

### O que é

Para gravar alterações no Git, passamos por duas etapas: primeiro, escolhemos o que vai ser salvo colocando os arquivos na Área de Preparação (*staging area*). É como fazer as malas. Depois, registramos efetivamente as alterações com um *Commit*, que é como fechar e enviar as malas com uma etiqueta de identificação.

### Por que importa na Pi Júnior

Isto evita misturar funcionalidades incompletas com partes que já funcionam. Você pode editar cinco arquivos mas enviar para o histórico apenas dois, criando registros curtos, isolados e que podem ser facilmente compreendidos e revertidos caso o cliente mude de ideia.

### Como se conecta com o resto

- **Vem antes:** Criação do Repositório (Módulo 1).
- **Vem depois:** Trabalhar com Ramificações (Módulo 3).

### Vocabulário-chave

| Termo | O que significa (em uma linha) |
|-------|--------------------------------|
| **Staging Area** | Uma sala de espera de arquivos que vão entrar no próximo commit. |
| **Commit** | Fotografia do projeto com mensagem explicativa e um identificador (hash). |
| **Hash** | Código alfanumérico único que identifica cada commit no histórico. |

---

## 2. Mínimo para começar

### O essencial

- **Ver o que mudou (linhas):** `git diff` (Mostra visualmente com `+` e `-` o código alterado).
- **Preparar:** `git add <nome-do-arquivo>` (Adiciona os arquivos na *staging area*).
- **Registrar:** `git commit -m "Mensagem semântica"` (Registra permanentemente as alterações preparadas).
- **Ler histórico:** `git log --oneline` (Mostra os commits já feitos de forma resumida).

### Preparação do ambiente

Em um repositório já iniciado, crie um arquivo `teste.py` com o texto `print("Olá")`. Execute `git add teste.py` e logo a seguir `git status`. Você você verá que ele passou a verde (Staged / Changes to be committed).

### Material de apoio na Pi lib

!!! info "Leia antes de começar"
    [Git: Fundamentos](https://pijunior-ufmg.github.io/pi-lib/tools/git/): seções 4.1 e 4.2 (ciclo básico e boas mensagens de commit). O conteúdo de base fica na Pi lib; este módulo só traz o mínimo e o desafio.

### Referências curadas

| Recurso | Tipo | Idioma | Tempo | O que aproveitar |
|---------|------|--------|-------|------------------|
| [Boas práticas: Mensagens de Commit](https://cbea.ms/git-commit/) | artigo | en | 15 min | Entender por que usar verbos no presente ("Adiciona", "Remove") é o padrão da indústria. |

### Estou pronto para o desafio?

- [ ] Consigo explicar com minhas palavras o que o mapa do conceito descreve.
- [ ] Meu ambiente está funcionando (verificação acima).
- [ ] Sei onde consultar a documentação oficial quando travar.

---

## 3. Desafio aberto

### Contexto

Você precisa entregar um histórico de projeto legível para avaliação. Um colega seu misturou o desenvolvimento do arquivo base com a criação do `.gitignore` em um commit gigante sem descrição. 

### Enunciado

Crie um histórico sequencial limpo com exatos três (3) commits, onde cada commit resolve apenas um único aspeto estrutural do projeto e possui uma mensagem que começa com um verbo no presente (imperativo).

### Requisitos e restrições

- Commit 1: Apenas o `.gitignore`.
- Commit 2: Apenas o arquivo README.md com título do projeto.
- Commit 3: Apenas o arquivo `scraper.py` inicial.
- O `git log --oneline` deve demonstrar claramente esta hierarquia.
- Tempo sugerido para o desafio: 30 minutos.

### Pistas

Abra uma pista por vez, só quando estiver realmente travado.

??? tip "Pista 1: por onde começar"

    Crie os três arquivos de uma vez, mas seja seletivo no momento de usar o `git add`. Adicione um por um e faça o commit individualmente.

??? tip "Pista 2: uma ferramenta ou conceito útil"

    Não use `git add .` se tiver vários arquivos modificados, caso contrário eles ficarão agrupados em um único commit.

### Critérios de pronto

O desafio está concluído quando:

- [ ] O projeto está sem arquivos não rastreados no `git status`.
- [ ] O `git log` possui três mensagens com verbos de ação.

---

## 4. Pergunta de pesquisa

### A pergunta

Como as mensagens de commit mal redigidas (como "arrumei o bug" ou "mudanças") prejudicam a equipe em um cenário real da Pi Júnior onde múltiplos desenvolvedores mantêm o código por meses?

### Por que essa pergunta

Padronizar as comunicações no histórico é a base do trabalho em equipe, exigindo justificação do "porquê" a alteração foi feita e não apenas "o que" foi feito.

---

## 5. Entregável documentado

### O que entregar

1. As **evidências** do desafio (veja abaixo).
2. Uma **nota em Markdown** com o modelo abaixo.

**Onde entregar:** no seu fork deste repositório, em `entregas/<seu-nome>/git/modulo-02/`, por meio de um **Pull Request** para a `main`.

- **Branch:** `feat/git-m02-<seu-nome>`
- **Título do PR e dos commits:** `feat(git-m02): descrição curta`
- **Nome da nota:** `docs/nota-m02.md`

### Evidências e estrutura de arquivos

!!! warning "O repositório do exercício fica fora do seu fork"
    O desafio pede `git init` e vários commits. Faça tudo em uma pasta de treino **fora** do fork (ex.: `~/treino-git-m02/`). Se houver uma pasta `.git` dentro de `entregas/`, o PR quebra (vira um submódulo). Para entregar, copie para `entregaveis/` apenas as evidências em texto:

    - `historico.txt`: saída de `git log --oneline` com os três commits
    - `estado.txt`: saída de `git status` limpo

```text
entregas/<seu-nome>/git/modulo-02/
├── docs/
│   └── nota-m02.md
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
# Módulo 2: O Ciclo de Vida dos Arquivos e Commits: nota de [Seu Nome]

## Contexto
O que eu precisava resolver, em 2 ou 3 frases. (Ex: Precisava criar um histórico sequencial limpo com exatos três commits separados, registrando o `.gitignore`, o `README.md` e o `scraper.py` de forma individual).

## O que eu fiz
As decisões principais, na ordem em que aconteceram.
Inclua trechos de código ou comandos importantes em blocos com a linguagem indicada (ex: `git add .gitignore` e `git commit -m "..."`).

## O que deu errado e como resolvi
Pelo menos um erro, dúvida ou beco sem saída que encontrei, e como saí dele. (Ex: executei `git add .` por força do hábito e coloquei todos os arquivos na staging area, precisando pesquisar como retirá-los antes de commitar).

## Resposta à pergunta de pesquisa
Minha resposta sobre como as mensagens de commit mal redigidas prejudicam a equipe em projetos longos, com minhas palavras.

**Fontes:**
- [Título da fonte](link)

## Como reproduzir
Passos para outra pessoa conseguir repetir a criação dos três arquivos, a seleção individual para a staging area e a criação dos três commits.

## Dúvidas que ficaram
O que ainda não está claro para mim sobre a staging area ou as mensagens de commit.
````

### Como a nota é avaliada

Veja a rubrica (funciona, entendimento, pesquisa, documentação e autonomia) em "Como a nota é avaliada", no `README.md` do repositório.
