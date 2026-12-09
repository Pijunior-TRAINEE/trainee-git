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
#Módulo 3: Commits e Histórico
## Objetivos de aprendizagem

Ao final do módulo, o trainee será capaz de:

- Preparar alterações específicas para o registo na *staging area*.
- Registar histórico permanentemente escrevendo boas mensagens de commit.
- Consultar o registo e ler a árvore de histórico e o seu hash.

---

## 1. Mapa do conceito

### O que é

Para gravar alterações no Git, passamos por duas etapas: primeiro, escolhemos o que vai ser guardado colocando os ficheiros na Área de Preparação (*staging area*). É como fazer as malas. Depois, registamos efetivamente as alterações com um *Commit*, que é como fechar e despachar as malas com uma etiqueta de identificação.

### Por que importa na Pi Júnior

Isto evita misturar funcionalidades incompletas com partes que já funcionam. Pode editar cinco ficheiros mas enviar para o histórico apenas dois, criando registos curtos, isolados e que podem ser facilmente compreendidos e revertidos caso o cliente mude de ideias.

### Como se conecta com o resto

- **Vem antes:** Criação do Repositório (Módulo 1).
- **Vem depois:** Trabalhar com Ramificações (Módulo 3).

### Vocabulário-chave

| Termo | O que significa (em uma linha) |
|-------|--------------------------------|
| **Staging Area** | Uma sala de espera de ficheiros que vão entrar no próximo commit. |
| **Commit** | Fotografia do projeto com mensagem explicativa e um identificador (hash). |
| **Hash** | Código alfanumérico único que identifica cada commit no histórico. |

---

## 2. Mínimo para começar

### O essencial

- **Ver o que mudou (linhas):** `git diff` (Mostra visualmente com `+` e `-` o código alterado).
- **Preparar:** `git add <nome-do-arquivo>` (Adiciona os ficheiros na *staging area*).
- **Registar:** `git commit -m "Mensagem semântica"` (Regista permanentemente as alterações preparadas).
- **Ler histórico:** `git log --oneline` (Mostra os commits já feitos de forma resumida).

### Preparação do ambiente

Em um repositório já iniciado, crie um ficheiro `teste.py` com o texto `print("Olá")`. Execute `git add teste.py` e logo a seguir `git status`. Verá que ele passou a verde (Staged / Changes to be committed).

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

Precisa de entregar um histórico de projeto legível para avaliação. Um colega seu misturou o desenvolvimento do ficheiro base com a criação do `.gitignore` num commit gigante sem descrição. 

### Enunciado

Crie um histórico sequencial limpo com exatos três (3) commits, onde cada commit resolve apenas um único aspeto estrutural do projeto e possui uma mensagem que começa com um verbo no presente (imperativo).

### Requisitos e restrições

- Commit 1: Apenas o `.gitignore`.
- Commit 2: Apenas o ficheiro README.md com título do projeto.
- Commit 3: Apenas o ficheiro `scraper.py` inicial.
- O `git log --oneline` deve demonstrar claramente esta hierarquia.
- Tempo sugerido: 30 minutos.

### Pistas

Abra uma pista por vez, só quando estiver realmente travado.

??? tip "Pista 1: por onde começar"

    Crie os três ficheiros de uma vez, mas seja seletivo no momento de usar o `git add`. Adicione um por um e faça o commit individualmente.

??? tip "Pista 2: uma ferramenta ou conceito útil"

    Não use `git add .` se tiver vários ficheiros modificados, caso contrário eles ficarão agrupados num único commit.

### Critérios de pronto

O desafio está concluído quando:

- [ ] O projeto está sem ficheiros não rastreados no `git status`.
- [ ] O `git log` possui três mensagens com verbos de ação.

---

## 4. Pergunta de pesquisa

### A pergunta

Como as mensagens de commit mal redigidas (como "arrumei o bug" ou "mudanças") prejudicam a equipa num cenário real da Pi Júnior onde múltiplos desenvolvedores mantêm o código por meses?

### Por que essa pergunta

Padronizar as comunicações no histórico é a base do trabalho em equipa, exigindo justificação do "porquê" a alteração foi feita e não apenas "o que" foi feito.

---

## 5. Entregável documentado

### O que entregar

1. O resultado do desafio (código, arquivos ou link), conforme os critérios de pronto.
2. Uma **nota em Markdown** com o modelo abaixo.

**Onde entregar:** no seu fork deste repositório, dentro da pasta exclusiva `entregas/<seu-nome>/versionamento/modulo-02/`, por meio de um **Pull Request** para a `main` com título no padrão `feat(git-m02): entrega <seu-nome>`.

**Nome do arquivo:** `docs/nota-historico-<seu-nome>.md`

### Estrutura de arquivos sugerida

O seu entregável deve seguir a organização de diretórios do repositório/branch:

```text
.
├── docs/                      # Documentação extra, diagramas, esquemas ou notas
│   └── nota-historico-<seu-nome>.md # Nota em Markdown com a reflexão e respostas
├── src/                       # Código-fonte (desafios com código)
│   └── scraper.py             # Arquivo base inicial adicionado no 3º commit
├── entregaveis/               # Artefatos textuais, relatórios, PDFs ou exports
│   └── .gitkeep
├── .gitignore                 # Arquivo de ignorados adicionado no 1º commit
└── README.md                  # Apresentação do projeto adicionada no 2º commit

```

Observações:

* O `README.md` deve explicar **como executar** o que foi feito, em passos que outra pessoa consiga repetir.
* O `.gitkeep` é um arquivo vazio que serve só para o Git versionar a pasta `entregaveis/` mesmo sem conteúdo (o Git não versiona pastas vazias). Quando a pasta tiver arquivos de verdade, ele pode ser apagado.
* Desafios sem código mantêm a pasta `src/` na estrutura, para que todos os módulos tenham a mesma organização.
* Nomes de arquivos e pastas em minúsculas, sem acentos e sem espaços (use hífen).

### Modelo da nota

```markdown
# Módulo 2 Commits e Histórico: nota de [Seu Nome]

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

```