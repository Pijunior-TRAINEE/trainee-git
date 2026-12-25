---
titulo: "O ciclo de vida dos arquivos e commits"
trilha: "git"
nivel: "iniciante"
tempo_estimado: "30 minutos"
pre_requisitos: "[Módulo 1](modulo-01-fundamentos.md)"
autor: "Pi Júnior"
revisor: "Equipe Técnica"
atualizado_em: "25/12/2026"
---

# O ciclo de vida dos arquivos e commits

Ao final, você escolhe o que entra em cada registro, escreve boas mensagens de commit e lê o histórico do projeto. Vem depois de [Fundamentos](modulo-01-fundamentos.md); o próximo é [Branches](modulo-03-branches.md).

**Tempo:** cerca de 50 min, sem contar a nota e a entrega: 5 nesta página, 15 nas leituras indicadas e 30 no desafio.

## 1. O mapa

Salvar no Git tem duas etapas, como fazer uma mala: primeiro você escolhe o que vai dentro, depois fecha e coloca a etiqueta.

```mermaid
flowchart TB
    A[Sua pasta<br/>arquivos que você editou] -- git add --> B[Staging area<br/>a mala aberta: o que vai entrar]
    B -- git commit --> C[Histórico<br/>a mala fechada, com etiqueta e código]
```

| Termo | O que é |
|---|---|
| Staging area | A sala de espera dos arquivos que vão entrar no próximo commit. |
| Commit | Uma fotografia do projeto, com uma mensagem e um código. |
| Hash | O código único que identifica cada commit no histórico. |

!!! info "Na Pi Júnior"
    Você pode editar cinco arquivos e registrar só dois. Registros curtos e separados não misturam o que está incompleto com o que já funciona, e são fáceis de entender e de desfazer se o cliente mudar de ideia.

## 2. Na prática

**Escolha o que entra.** O `git status` mostra as duas situações pela cor:

![Terminal: depois do git add, o .gitignore aparece em verde e o app.py continua em vermelho](../assets/git/git-03-staging.png)

**Registre e veja o histórico:**

![Terminal: dois commits com mensagem e o git log --oneline com o hash de cada um](../assets/git/git-05-commit-log.png)

**Confira o que mudou** antes de preparar um arquivo já registrado:

![Terminal: git diff mostra em vermelho, com sinal de menos, a linha que saiu e em verde, com sinal de mais, a que entrou](../assets/git/git-04-diff.png)

| Quero | Comando |
|---|---|
| Ver as linhas que mudei | `git diff` |
| Preparar um arquivo | `git add <arquivo>` |
| Registrar o que preparei | `git commit -m "mensagem"` |
| Ver o histórico resumido | `git log --oneline` |

!!! tip "Como escrever a mensagem"
    Use um verbo no presente que diga o que o commit faz: "Adiciona", "Remove", "Corrige". Nas entregas do trainee, a mensagem ganha um tipo na frente, como em `feat(git-m02): adiciona a nota`; o verbo vem logo depois.

| Evite | Prefira | Por quê |
|---|---|---|
| "arrumei o bug" | `fix: corrige a leitura de datas vazias` | Diz qual erro foi corrigido |
| "mudanças" | `feat: adiciona o filtro por cidade` | Diz o que o projeto passou a fazer |
| "tudo pronto" | três commits, um por assunto | Dá para desfazer um sem perder os outros |

**Teste:** em um repositório já iniciado, crie `teste.py` com `print("Olá")`, rode `git add teste.py` e depois `git status`. O arquivo deve aparecer em verde, em *Changes to be committed*.

**Leia:** as seções 4.1 e 4.2 de [Git: Fundamentos, na Pi lib](https://pijunior-ufmg.github.io/pi-lib/tools/git/#41-ciclo-basico-de-trabalho) (ciclo básico e mensagens); e [How to Write a Git Commit Message](https://cbea.ms/git-commit/), para entender por que o verbo no presente é o padrão (15 min, em inglês).

### Pronto para o desafio?

- [ ] Consigo explicar com minhas palavras a diferença entre preparar e registrar.
- [ ] O teste acima funcionou.
- [ ] Sei onde consultar a documentação oficial quando travar.

## 3. Desafio: um histórico que dá para ler

Um colega misturou o arquivo base e o `.gitignore` em um commit gigante, sem descrição. Você vai fazer o contrário: um histórico com **exatamente três commits**, cada um resolvendo um único ponto, com mensagem que usa um verbo no presente.

1. Primeiro commit: apenas o `.gitignore`.
2. Segundo commit: apenas o `README.md`, com o título do projeto.
3. Terceiro commit: apenas o arquivo `scraper.py` inicial.

**Tempo sugerido:** 30 min. Abra uma pista por vez, só quando estiver realmente travado.

??? tip "Pista 1: por onde começar"
    Crie os três arquivos de uma vez, mas seja seletivo no `git add`: prepare um, faça o commit, e só então passe ao próximo.

??? tip "Pista 2: um ponto de atenção"
    Não use `git add .` com vários arquivos alterados: eles iriam juntos para o mesmo commit.

## 4. Pergunta de pesquisa

Como mensagens mal escritas ("arrumei o bug", "mudanças") prejudicam uma equipe da Pi Júnior em que várias pessoas mantêm o mesmo código por meses? A mensagem é a comunicação do time no histórico: ela precisa dizer o **porquê** da mudança, e não só o que mudou. Responda em 3 a 6 linhas na nota, com as fontes e, se puder, como testou na prática.

## 5. Entrega

Faça o desafio em uma pasta de treino **fora** do seu fork, como `~/treino-git-m02/`. A entrega vai em `entregas/<seu-nome>/git/modulo-02/`, com a nota em `docs/nota-m02.md` e, em `entregaveis/`:

- `historico.txt`: saída de `git log --oneline`, com os três commits;
- `estado.txt`: saída de `git status` limpo.

Branch, título do PR, modelo da nota e como é o retorno estão em [como entregar](https://pijunior-ufmg.github.io/pi-lib/tools/como-entregar/). Um exemplo do que contar na nota: "usei `git add .` por hábito, e todos os arquivos entraram juntos; vi os três em verde no `git status` e pesquisei como tirá-los antes do commit".

- [ ] O `git status` não mostra arquivos fora do controle do Git.
- [ ] O `git log --oneline` mostra três commits, um por assunto, com verbos de ação.
