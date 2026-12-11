---
titulo: "Módulo 1: Fundamentos, Inicialização e Segurança com .gitignore"
trilha: "git"
nivel: "iniciante"
tempo_estimado: "20 minutos"
pre_requisitos: "Nenhum"
autor: "Pi Júnior"
revisor: "Equipe Técnica"
atualizado_em: "16/11/2026"
---

# Módulo 1: Fundamentos, Inicialização e Segurança com .gitignore

## Objetivos de aprendizagem

Ao final do módulo, o trainee será capaz de:

* Configurar as suas credenciais globais no Git para garantir a autoria correta do trabalho.
* Transformar uma pasta comum em um repositório rastreado pelo Git.
* Criar e configurar regras no arquivo `.gitignore` para proteger senhas, chaves de API e bases de dados locais antes mesmo do primeiro commit.

---

## 1. Mapa do conceito

### O que é

O Git é um sistema de controle de versão que funciona como uma "máquina do tempo" para o seu código, registrando quem fez o quê e quando. Para usá-lo, o primeiro passo é **configurar a sua identidade** (nome e e-mail). Em seguida, usamos a **inicialização** (`git init`) para criar um cofre invisível (a pasta oculta `.git`) que passará a vigiar as alterações do seu projeto. Junto com a inicialização, nasce a **regra de segurança primordial**: o arquivo `.gitignore`, que atua como um escudo, dizendo ao Git quais arquivos ele deve fingir que não existem.

### Por que importa na Pi Júnior

Em projetos de web scraping e automação na Pi Júnior, lidamos constantemente com credenciais de bancos de dados, chaves de APIs e arquivos pesados de extração (como `.csv` ou `.json`). Se você inicializar um repositório e esquecer de criar o `.gitignore` antes de salvar seu código, corre o risco gravíssimo de vazar senhas da empresa ou de clientes na nuvem, ou entupir o repositório com bases de dados gigantes.

### Como se conecta com o resto

* **Vem antes:** Nada (este é o marco zero).
* **Vem depois:** O Ciclo de Vida dos Arquivos e Commits (Módulo 2).

### Vocabulário-chave

| Termo | O que significa (em uma linha) |
| --- | --- |
| **Git Config** | Ferramenta para definir as suas configurações de usuário (nome e e-mail) no Git. |
| **Repositório (.git)** | A pasta oculta criada pelo comando `git init` que armazena todo o histórico de versões do projeto. |
| **.gitignore** | Um arquivo de texto simples onde listamos pastas, arquivos ou extensões que o Git nunca deve rastrear. |
| **Variáveis de Ambiente (.env)** | Arquivos usados para armazenar senhas e chaves localmente de forma segura (e que **sempre** devem ser ignorados). |

---

## 2. Mínimo para começar

### O essencial

* **Identidade:** `git config --global user.name "Seu Nome"` e `git config --global user.email "seu@email.com"`.
* **A faísca inicial:** `git init` (Transforma o diretório atual em um repositório Git).
* **A checagem:** `git status` (Verifica o estado atual do repositório).
* **A proteção:** Criar um arquivo chamado exatamente `.gitignore` na raiz do projeto e listar o que deve ser ocultado.

### Preparação do ambiente

Abra o terminal do seu computador (Git Bash no Windows, ou o terminal integrado do VS Code). Primeiro, verifique se o Git está instalado digitando `git --version`. Se aparecer a versão, ótimo! Em seguida, configure sua identidade com os comandos `git config` (nome e e-mail). Para confirmar que deu certo, digite `git config --list` e procure pelo seu nome e e-mail na lista que aparecer.

### Material de apoio na Pi lib

!!! info "Leia antes de começar"
    [Git: Fundamentos](https://pijunior-ufmg.github.io/pi-lib/tools/git/): seções 3.1 a 3.3 (instalação, configuração e `.gitignore`). O conteúdo de base fica na Pi lib; este módulo só traz o mínimo e o desafio.

### Referências curadas

| Recurso | Tipo | Idioma | Tempo | O que aproveitar |
| --- | --- | --- | --- | --- |
| [Configuração Inicial do Git](https://git-scm.com/book/pt-br/v2/Começando-Configuração-Inicial-do-Git) | doc oficial | pt | 10 min | Entender a diferença entre a configuração global e local. |
| [Ignorando Arquivos](https://git-scm.com/book/pt-br/v2/Fundamentos-do-Git-Gravando-Alterações-no-Repositório#_ignoring) | doc oficial | pt | 10 min | Ver como usar o asterisco `*` para ignorar todos os arquivos de uma mesma extensão. |

### Estou pronto para o desafio?

* [ ] Meu Git está instalado e meu nome e e-mail estão configurados.
* [ ] Sei que o comando `git init` deve ser executado apenas uma vez por projeto.
* [ ] Entendo que o `.gitignore` não é um comando, mas sim um arquivo de texto.

---

## 3. Desafio aberto

### Contexto

Você foi designado para criar a base do projeto de um novo robô que fará o scraping do portal de transparência. Como de costume, esse robô precisará de uma senha de banco de dados para salvar as informações extraídas, e gerará dezenas de arquivos `.csv` gigantes durante os testes locais. O líder técnico pediu que você prepare a pasta do projeto garantindo a segurança máxima dos dados antes de escrever qualquer linha de código.

### Enunciado

Crie uma nova pasta no seu computador chamada `robo-transparencia` e abra-a no seu editor de código (ex: VS Code).
Inicie o rastreamento do Git nessa pasta.
Em seguida, crie um arquivo chamado `.env` e escreva dentro dele `SENHA_DO_BANCO=123456`. Crie também um arquivo de teste chamado `dados_extraidos.csv`.
Por fim, crie o arquivo de regras do Git de forma que ele fique completamente cego para o arquivo `.env` e para **qualquer** arquivo que termine com a extensão `.csv`.

### Requisitos e restrições

* Ao executar o comando `git status`, o arquivo `.gitignore` deve aparecer como "Untracked file" (vermelho), o que é correto.
* Ao executar o comando `git status`, os arquivos `.env` e `dados_extraidos.csv` **não podem** aparecer de jeito nenhum.
* A regra do `.csv` no `.gitignore` deve usar curinga (asterisco), garantindo que futuros arquivos `.csv` também sejam ignorados automaticamente.
* Tempo sugerido para o desafio: 20 minutos.

### Pistas

Abra uma pista por vez, só quando estiver realmente travado.

??? tip "Pista 1: por onde começar"

    Depois de criar a pasta, o primeiríssimo comando no terminal deve ser o `git init`. Só depois crie os arquivos de teste.

??? tip "Pista 2: uma ferramenta ou conceito útil"

    O arquivo deve se chamar EXATAMENTE `.gitignore` (com o ponto no início e sem nenhuma extensão extra, não é `.gitignore.txt`). Dentro dele, cada regra vai em uma linha separada.

??? tip "Pista 3: um ponto de atenção"

    Para ignorar qualquer arquivo de uma extensão específica, independentemente do nome, utilizamos o padrão `*.extensão` dentro do `.gitignore`.

### Critérios de pronto

O desafio está concluído quando:

* [ ] O comando `git config --list` exibe o seu nome e e-mail.
* [ ] O arquivo `.env` e o arquivo `.csv` existem na pasta física, mas o `git status` não os enxerga.
* [ ] O `git status` enxerga apenas o `.gitignore`.

---

## 4. Pergunta de pesquisa

### A pergunta

Imagine que você esqueceu de criar o `.gitignore` e acabou enviando (comitando) o arquivo `.env` com senhas reais para o histórico do Git. Logo em seguida, você percebeu o erro, adicionou o `.env` ao `.gitignore` e salvou. No entanto, o Git continuou rastreando as mudanças no arquivo `.env`.

Por que isso acontece? Qual é o comando que você deve executar no terminal para forçar o Git a "esquecer" um arquivo que já havia sido rastreado antes do `.gitignore` ser configurado?

### Por que essa pergunta

Esse é o erro número um de desenvolvedores juniores (e até seniores desatentos). O `.gitignore` só previne que *novos* arquivos entrem no radar do Git. Saber remover arquivos do cache/rastreamento do Git após um erro é vital para remediar vazamentos de dados de forma rápida e profissional.

### Por onde começar (opcional)

* Palavras-chave para buscar: *git ignorar arquivo já comitado, git rm cached, como remover arquivo do rastreamento do git*.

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

**Onde entregar:** no seu fork deste repositório, em `entregas/<seu-nome>/git/modulo-01/`, por meio de um **Pull Request** para a `main`.

- **Branch:** `feat/git-m01-<seu-nome>`
- **Título do PR e dos commits:** `feat(git-m01): descrição curta`
- **Nome da nota:** `docs/nota-m01.md`

### Evidências e estrutura de arquivos

!!! warning "O repositório do exercício fica fora do seu fork"
    O desafio pede `git init` e vários commits. Faça tudo em uma pasta de treino **fora** do fork (ex.: `~/treino-git-m01/`). Se houver uma pasta `.git` dentro de `entregas/`, o PR quebra (vira um submódulo). Para entregar, copie para `entregaveis/` apenas as evidências em texto:

    - `gitignore.txt`: cópia do seu `.gitignore` final
    - `estado.txt`: saída de `git status` mostrando que os arquivos sensíveis não aparecem

```text
entregas/<seu-nome>/git/modulo-01/
├── docs/
│   └── nota-m01.md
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
# Módulo 1: Fundamentos, Inicialização e Segurança com .gitignore: nota de [Seu Nome]

## Contexto
O que eu precisava resolver, em 2 ou 3 frases. (Ex: Precisava configurar o meu usuário no Git, iniciar um repositório local e proteger arquivos sensíveis criando regras de ignorar para que credenciais não subissem para o histórico).

## O que eu fiz
As decisões principais, na ordem em que aconteceram.
Inclua trechos de código ou comandos importantes em blocos com a linguagem indicada (ex: os comandos `git config` que você usou e o conteúdo do seu `.gitignore`).

## O que deu errado e como resolvi
Pelo menos um erro, dúvida ou beco sem saída que encontrei, e como saí dele. (Ex: criei o `.gitignore` como `.gitignore.txt` sem querer e o Git continuava listando o `.env`. Resolvi renomeando o arquivo para remover a extensão .txt).

## Resposta à pergunta de pesquisa
Minha resposta sobre por que o Git continua rastreando arquivos recém-adicionados ao `.gitignore` caso já tenham sido "comitados" antes, e qual comando (ex: `git rm --cached`) resolve o problema.

**Fontes:**
- [Título da fonte](link)

## Como reproduzir
Passos para outra pessoa conseguir repetir a inicialização da pasta, a criação dos arquivos de teste sensíveis e a configuração das regras de bloqueio.

## Dúvidas que ficaram
O que ainda não está claro para mim sobre as configurações iniciais ou sobre como o Git enxerga os arquivos do sistema operacional.
````

### Como a nota é avaliada

Veja a rubrica (funciona, entendimento, pesquisa, documentação e autonomia) em "Como a nota é avaliada", no `README.md` do repositório.
