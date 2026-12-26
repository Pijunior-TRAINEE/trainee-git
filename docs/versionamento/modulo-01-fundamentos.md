---
titulo: "Fundamentos, inicialização e .gitignore"
trilha: "git"
nivel: "iniciante"
tempo_estimado: "20 minutos"
pre_requisitos: "Nivelamento concluído, com o primeiro Pull Request no pi-treino"
autor: "Pi Júnior"
revisor: "Equipe Técnica"
atualizado_em: "25/12/2026"
---

# Fundamentos, inicialização e .gitignore

Ao final, você confere a sua identidade no Git, transforma uma pasta comum em um repositório e protege senhas e dados com um `.gitignore` antes do primeiro commit. É o primeiro módulo da trilha; o próximo é [O ciclo de vida dos arquivos e commits](modulo-02-commits-e-historico.md).

**Tempo:** cerca de 45 min, sem contar a nota e a entrega: 5 nesta página, 20 nas leituras indicadas e 20 no desafio.

## 1. O mapa

O Git é uma "máquina do tempo" para o seu projeto: registra quem mudou o quê, e quando. Todo projeto começa nesta ordem:

```mermaid
flowchart TB
    A[Pasta comum] -- git init --> B[Repositório<br/>nasce a pasta oculta .git]
    B --> C[.gitignore<br/>o que o Git deve ignorar]
    C --> D[git status<br/>a senha não aparece?]
    D --> E[Só então, o primeiro commit]
```

| Termo | O que é |
|---|---|
| Repositório | Uma pasta que o Git acompanha. O histórico fica na pasta oculta `.git`, criada pelo `git init`, que você roda **uma vez só** por projeto. |
| `git config` | Define o seu nome e o seu e-mail, que assinam cada registro. |
| `.gitignore` | Um arquivo de texto, e não um comando, com a lista do que o Git nunca deve acompanhar: pastas, arquivos ou extensões. |
| `.env` | O arquivo onde ficam senhas e chaves, só no seu computador. **Sempre** entra no `.gitignore`. |

!!! info "Na Pi Júnior"
    Projetos de web scraping e automação lidam com senhas de banco, chaves de API e arquivos pesados (`.csv`, `.json`). Sem o `.gitignore` antes do primeiro registro, você pode vazar senhas da empresa ou de clientes, ou entupir o repositório com bases gigantes.

## 2. Na prática

Você já configurou a sua identidade no nivelamento. Confira, no terminal (no Windows, o do Ubuntu): o seu nome e o seu e-mail precisam aparecer.

```bash
git --version
git config --list
```

Não apareceram? Configure:

```bash
git config --global user.name "Seu Nome"
git config --global user.email "seu.email@exemplo.com"
```

**Crie o repositório e veja a situação.** Neste exemplo, a pasta tem um programa e um arquivo com senha:

![Terminal: git init cria o repositório e git status lista app.py e senha.txt em vermelho](../assets/git/git-01-init-status.png)

**Proteja a senha.** Crie um arquivo chamado exatamente `.gitignore`, com ponto no início e sem extensão, e escreva uma regra por linha:

![Terminal: a regra senha.txt vai para o .gitignore e o git status deixa de mostrar a senha](../assets/git/git-02-gitignore.png)

**Leia:** as seções 3.1 a 3.3 de [Git: Fundamentos, na Pi lib](https://pijunior-ufmg.github.io/pi-lib/tools/git/#31-instalacao-do-git) (instalação, configuração e `.gitignore`); a [Configuração Inicial do Git](https://git-scm.com/book/pt-br/v2/Começando-Configuração-Inicial-do-Git), para a diferença entre configuração global e local (10 min); e [Ignorando Arquivos](https://git-scm.com/book/pt-br/v2/Fundamentos-do-Git-Gravando-Alterações-no-Repositório#_ignoring), para usar o `*` e ignorar uma extensão inteira (10 min).

### Pronto para o desafio?

- [ ] O Git está instalado, e o meu nome e o meu e-mail aparecem em `git config --list`.
- [ ] Sei que o `git init` é rodado uma vez só por projeto.
- [ ] Entendo que o `.gitignore` é um arquivo de texto, e não um comando.

## 3. Desafio: o robô da transparência

Você vai criar a base de um robô que coleta dados do portal de transparência. Ele usa uma senha de banco de dados e gera dezenas de `.csv` gigantes nos testes. O líder técnico pediu a pasta protegida **antes** de qualquer linha de código.

1. Crie a pasta `robo-transparencia` e abra-a no VS Code.
2. Inicie o Git nela.
3. Crie um arquivo `.env` com a linha `SENHA_DO_BANCO=123456` e um arquivo de teste `dados_extraidos.csv`.
4. Crie as regras para o Git ignorar o `.env` e **qualquer** arquivo terminado em `.csv`, inclusive os que ainda não existem.

O `git status` deve mostrar o `.gitignore` em vermelho, como *Untracked file* (isso é o correto), e não pode mostrar o `.env` nem o `.csv`.

**Tempo sugerido:** 20 min. Abra uma pista por vez, só quando estiver realmente travado.

??? tip "Pista 1: por onde começar"
    Depois de criar a pasta, o primeiro comando é o `git init`. Só então crie os arquivos de teste.

??? tip "Pista 2: um conceito útil"
    O nome é exatamente `.gitignore`, com o ponto e sem extensão extra (não é `.gitignore.txt`). Cada regra fica em uma linha.

??? tip "Pista 3: um ponto de atenção"
    Para ignorar toda uma extensão, use o padrão `*.extensão`.

## 4. Pergunta de pesquisa

Você esqueceu o `.gitignore`, registrou um `.env` com senhas reais e só depois o incluiu nas regras. O Git continua acompanhando o arquivo. Por quê? E que comando faz o Git "esquecer" um arquivo que já era acompanhado? Esse é o erro mais comum de quem começa: o `.gitignore` só vale para arquivos **novos**, e saber corrigir isso rápido limita um vazamento. Responda em 3 a 6 linhas na nota, com as fontes e, se puder, como testou na prática. Para buscar: *git ignorar arquivo já comitado*, *git rm cached*, *como remover arquivo do rastreamento do git*.

## 5. Entrega

Faça o desafio em uma pasta de treino **fora** do seu fork, como `~/treino-git-m01/`. A entrega vai em `entregas/<seu-nome>/git/modulo-01/`, com a nota em `docs/nota-m01.md` e, em `entregaveis/`:

- `gitignore.txt`: cópia do seu `.gitignore` final;
- `estado.txt`: saída de `git status`, sem os arquivos sensíveis.

Branch, título do PR, modelo da nota e como é o retorno estão em [como entregar](https://pijunior-ufmg.github.io/pi-lib/tools/como-entregar/). Um exemplo do que contar na nota: "criei o `.gitignore.txt` sem querer e o Git continuava listando o `.env`; resolvi tirando a extensão".

- [ ] `git config --list` mostra o meu nome e o meu e-mail.
- [ ] O `.env` e o `.csv` existem na pasta, mas o `git status` não os enxerga.
- [ ] O `git status` enxerga apenas o `.gitignore`.
