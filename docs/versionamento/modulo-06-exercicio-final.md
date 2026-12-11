---
titulo: "Módulo 6: Desafio Final - O Ciclo Completo do Git"
trilha: "git"
nivel: "avançado"
tempo_estimado: "30 minutos"
pre_requisitos: "Módulos 1 ao 5"
autor: "Pi Júnior"
revisor: "Equipe Técnica"
atualizado_em: "16/11/2026"
---

# Módulo 6: Desafio Final - O Ciclo Completo do Git

## Objetivos de aprendizagem

Ao final do módulo, o trainee será capaz de:

* Consolidar o fluxo de trabalho local completo do Git, desde a inicialização de um repositório até a união de ramificações.


* Proteger dados sensíveis de forma proativa antes da realização do primeiro registro (commit).


* Diagnosticar e resolver conflitos de código de forma autônoma em um cenário de evolução paralela.



---

## 1. Mapa do conceito

### O que é

O "Desafio Final" é a simulação de um dia completo e realista na vida de um programador. Começamos um projeto do zero absoluto, configuramos as proteções invisíveis do repositório, criamos uma versão de base estável e, em seguida, desenvolvemos melhorias em paralelo que acabarão por colidir na linha do tempo. É o teste derradeiro para garantir que o Git trabalha como uma rede de segurança a seu favor, e não contra você.

### Por que importa na Pi Júnior

Nos projetos reais de automação, web scraping ou agentes IA da Pi Júnior, um único programador pode precisar transitar por todas estas fases. Você irá iniciar o repositório, proteger chaves de API e arquivos de bases de dados locais e, ao integrar uma nova funcionalidade escrita em outra branch, precisará lidar com conflitos de configuração na `main` de forma cirúrgica e limpa.

### Como se conecta com o resto

* **Vem antes:** Módulo 1 ao 5.
* **Vem depois:** Trilha do Git Hub.

### Vocabulário-chave

| Termo | O que significa (em uma linha) |
| --- | --- |
| **Repositório (.git)** | O cofre invisível criado pelo `git init` que passa a vigiar o projeto |
| **.gitignore** | A regra de ouro que impede arquivos com senhas e dados pesados de entrarem no histórico |
| **Branch** | Uma dimensão paralela de desenvolvimento onde novas ideias ganham vida sem quebrar a `main` |
| **Merge Conflict** | Um pedido de ajuda do Git para que um humano decida qual de duas alterações simultâneas é a correta |

---

## 2. Mínimo para começar

### O essencial

* **Fundação:** `git init` (Inicia o projeto) e criação do `.gitignore` logo a seguir.


* **Construção Isolada:** `git switch -c <nome>` (Cria um ambiente seguro para novidades).


* **Integração:** `git switch main` seguido de `git merge <nome>` (Puxa a funcionalidade para o código oficial).


* **Triagem:** Remoção manual das setas de conflito (`<<<<<<<`, `=======`, `>>>>>>>`) antes de comitar a decisão final.



### Preparação do ambiente

Crie uma pasta completamente nova e vazia chamada `projeto-final-git` e navegue até ela via terminal. Não execute nenhum comando Git ainda. Apenas certifique-se de que a pasta está vazia e de que o seu editor de código (como o VS Code) está aberto na mesma.
Para conferir que deu certo, o comando `ls` (ou `dir` no Windows) não deve retornar absolutamente nada.

### Material de apoio na Pi lib

!!! info "Leia antes de começar"
    [Git: Fundamentos](https://pijunior-ufmg.github.io/pi-lib/tools/git/): seção 5 (guia prático `pi-scraper`, que percorre o mesmo ciclo). O conteúdo de base fica na Pi lib; este módulo só traz o mínimo e o desafio.

### Referências curadas

| Recurso | Tipo | Idioma | Tempo | O que aproveitar |
| --- | --- | --- | --- | --- |
| Guia Prático - Passo a Passo | documentação interna | pt | 20 min | Rever os módulos anteriores.|

### Estou pronto para o desafio?

* [ ] Consigo explicar com minhas palavras por que nunca devo iniciar um commit sem ter um `.gitignore` bem definido.
* [ ] Lembro-me de como interpretar o estado do projeto lendo o painel do `git status`.


* [ ] Sei onde consultar a documentação caso enfrente a temida tela de *CONFLICT*.



---

## 3. Desafio aberto

### Contexto

O líder técnico pediu a você para estabelecer as fundações do novo robô de coleta de dados da empresa. Você precisa garantir que a base do projeto está blindada contra vazamento de dados, criar a versão inicial do robô, testar um mecanismo de extração avançado em isolamento e, no fim, juntar tudo lidando com uma mudança de última hora que ocorreu no arquivo principal.

### Enunciado

Transforme a sua pasta vazia em um repositório e crie as regras de exclusão para blindar credenciais e bases de dados em CSV. Após registrar o ignorador e criar uma simulação de base de dados para atestar que ela não aparece, crie o código base do projeto em um arquivo `app.py` contendo uma variável `VERSAO = "1.0"` e registre-o.

De seguida, isole o seu ambiente criando uma nova ramificação para testar a "extração avançada". Lá, mude a variável para `VERSAO = "2.0-beta"` e registre o progresso. Antes de fazer a união, volte à base oficial (`main`) e simule uma alteração de urgência, alterando a variável para `VERSAO = "1.1"` (e registrando a alteração).

Por fim, lance a mescla das duas linhas do tempo, lide com o embate de versões garantindo que a versão final sobrevivente seja a `"2.0-beta"` limpa de marcadores, encerre a fusão e destrua a ramificação obsoleta.

### Requisitos e restrições

* Deve existir um `.gitignore` funcional e um arquivo chamado `.env` (ou `dados.csv`) que **não deve** aparecer como rastreável no `git status`.


* O conflito no arquivo `app.py` deve ser provocado intencionalmente por commits paralelos alterando a mesma variável.


* A união (`merge`) não deve conter as marcações injetadas no fechamento do commit final.


* É necessário extrair a árvore final (`git log --graph --oneline`) comprovando a bifurcação e a junção, além da limpeza da branch.
* Tempo sugerido para o desafio: 45 minutos.

### Pistas

Abra uma pista por vez, só quando estiver realmente travado.

??? tip "Pista 1: por onde começar"

    Trate cada fase com calma. Fase 1: `init`, `.gitignore` e `commit`. Fase 2: O arquivo inicial em Python e `commit`. Apenas depois avance para criar branches paralelas.

??? tip "Pista 2: uma ferramenta ou conceito útil"

    Lembre-se que para o conflito acontecer perfeitamente (passo da mescla), a branch oficial (`main`) tem que ter recebido um novo commit na mesma linha do arquivo exato, sem que a outra branch soubesse.

??? tip "Pista 3: um ponto de atenção"

    Após o alerta vermelho de conflito, o Git paralisa as ações. Você precisa abrir o VS Code, apagar as setas inúteis, salvar o arquivo `app.py`, executar o `git add app.py` manualmente e efetuar o `git commit` sem mensagens adicionais para fechar a porta da fusão.

### Critérios de pronto

O desafio está concluído quando:

* [ ] O arquivo secreto (`.env` ou base `.csv`) existe fisicamente no explorador de pastas, mas o `git status` o ignora completamente.


* [ ] A execução do `git log --graph --oneline` exibe uma linha do tempo com uma bifurcação e uma reunião (commit de merge), e o comando `git branch` lista exclusivamente a `main`.


* [ ] O arquivo `app.py` funciona e exibe apenas `VERSAO = "2.0-beta"`.

---

## 4. Pergunta de pesquisa

### A pergunta

Imagine que, por acidente, você enviou (commitou) uma modificação para a `main` que quebrou completamente o projeto e precisa anular esse erro. Por que comandos que reescrevem ou apagam a história à força (como o `git reset`) são extremamente perigosos em repositórios compartilhados, e qual é o comando considerado a "boa prática de mercado" para desfazer uma alteração mantendo o histórico de trabalho intacto?

### Por que essa pergunta

Quando entramos em uma equipe de tecnologia real, reescrever a história do passado não é apenas um problema técnico, é um problema que quebra o código dos computadores de todos os colegas em simultâneo. Aprender a desfazer o erro criando um "commit inverso" é a habilidade que separa programadores juniores dos profissionais seniores.

### Por onde começar (opcional)

* Palavras-chave para buscar: *git revert vs git reset, how to safely undo a commit in shared git repository, best practices for undoing mistakes in git*.

### Como responder

Escreva de 3 a 6 linhas na sua nota (seção 5) contendo:

1. a resposta, com suas palavras;
2. as fontes consultadas (com link);
3. se possível, como você testou a resposta na prática.

---

## 5. Entregável documentado

### O que entregar

1. As **evidências** do desafio (veja abaixo).
2. Uma **nota em Markdown** com o modelo abaixo.

**Onde entregar:** no seu fork deste repositório, em `entregas/<seu-nome>/git/modulo-06/`, por meio de um **Pull Request** para a `main`.

- **Branch:** `feat/git-m06-<seu-nome>`
- **Título do PR e dos commits:** `feat(git-m06): descrição curta`
- **Nome da nota:** `docs/nota-m06.md`

### Evidências e estrutura de arquivos

!!! warning "O repositório do exercício fica fora do seu fork"
    O desafio pede `git init` e vários commits. Faça tudo em uma pasta de treino **fora** do fork (ex.: `~/treino-git-m06/`). Se houver uma pasta `.git` dentro de `entregas/`, o PR quebra (vira um submódulo). Para entregar, copie para `entregaveis/` apenas as evidências em texto:

    - `historico.txt`: saída de `git log --graph --oneline --all`
    - `gitignore.txt`: cópia do seu `.gitignore`
    - `estado.txt`: saída de `git status` provando que CSV e `.env` reais não foram versionados

```text
entregas/<seu-nome>/git/modulo-06/
├── docs/
│   └── nota-m06.md
├── entregaveis/
│   └── (evidências listadas acima)
└── README.md                  # Como reproduzir o exercício, passo a passo
```

!!! danger "Atenção"
    Nenhum CSV ou `.env` real criado durante o desafio pode subir no PR. O sucesso do seu `.gitignore` é provado pela ausência desses arquivos.

Observações:

- O `README.md` deve explicar **como executar** o que foi feito, em passos que outra pessoa consiga repetir.
- Este módulo não tem código: não crie `src/` nem `pyproject.toml`.
- Nomes de arquivos e pastas em minúsculas, sem acentos e sem espaços (use hífen).

### Modelo da nota

````markdown
# Módulo 6: Desafio Final - O Ciclo Completo do Git: nota de [Seu Nome]

## Contexto
O que eu precisava resolver, em 2 ou 3 frases. (Ex: Precisava aplicar todo o ciclo de vida do Git, inicializando o repositório, ignorando chaves, separando funcionalidades em uma branch, e resolvendo propositadamente um conflito de integração final sem perder o histórico do projeto).

## O que eu fiz
As decisões principais, na ordem em que aconteceram.
Inclua trechos de código ou comandos importantes em blocos com a linguagem indicada (ex: `git switch -c feature/...` e a resolução do `git merge`).

## O que deu errado e como resolvi
Pelo menos um erro, dúvida ou beco sem saída que encontrei, e como saí dele. (Ex: ao criar o `.env`, o status continuava acusando mudanças nele, então reparei que tinha esquecido de colocar o asterisco, ou esquecido de o incluir no `.gitignore` antes de fazer o add global).

## Resposta à pergunta de pesquisa
Minha resposta sobre por que é perigoso usar comandos como `git reset` para apagar o histórico em equipes, e qual comando de mercado reverte as alterações com segurança.

**Fontes:**
- [Título da fonte](link)

## Como reproduzir
Passos sequenciais e detalhados para outra pessoa conseguir repetir a inicialização, a criação da ramificação, os commits divergentes, o conflito e a purificação do código.

## Dúvidas que ficaram
O que ainda não está claro para mim sobre o fluxo completo do Git antes de avançarmos para a comunicação com a nuvem (GitHub).
````

### Como a nota é avaliada

Veja a rubrica (funciona, entendimento, pesquisa, documentação e autonomia) em "Como a nota é avaliada", no `README.md` do repositório.
