---
titulo: "Módulo 3: Trabalhando com Branches Locais"
trilha: "git"
nivel: "intermediário"
tempo_estimado: "30 minutos"
pre_requisitos: "Módulo 2"
autor: "Pi Júnior"
revisor: "Equipe Técnica"
atualizado_em: "15/11/2026"
---

# Módulo 3: Trabalhando com Branches Locais
    
## Objetivos de aprendizagem

Ao final do módulo, o trainee será capaz de:

- Explicar por que não devemos trabalhar diretamente na ramificação oficial (`main`).
- Criar e alternar entre ambientes paralelos usando *branches*.

---

## 1. Mapa do conceito

### O que é

Uma *branch* (ramificação) é um clone independente do seu código em um dado instante. O Git permite criar um ambiente paralelo para experimentar novas ideias sem alterar a ramificação principal (`main`). Se abrir o arquivo em uma branch, ele terá um conteúdo; se pular para a outra, os arquivos reverterão perfeitamente para o outro estado.

### Por que importa na Pi Júnior

Regra de Ouro: **Nunca desenvolvemos na main**. A `main` é a versão que entregamos ao cliente. Se está a desenhar um gráfico novo para um dashboard e o cliente pede uma correção de emergência na versão atual, basta trocar de branch, corrigir o erro e voltar, garantindo que o seu código em desenvolvimento não afetou a versão de produção.

### Como se conecta com o resto

- **Vem antes:** Conhecimento de commits e histórico (Módulo 2).
- **Vem depois:** Integração de Códigos e Conflitos (Módulos 4 e 5).

### Vocabulário-chave

| Termo | O que significa (em uma linha) |
|-------|--------------------------------|
| **Branch** | Linha independente de desenvolvimento (ex: `feature/grafico-vendas`). |
| **main** | O nome padrão da ramificação oficial principal, que guarda o código estável. |

---

## 2. Mínimo para começar

### O essencial

- **Listar Branches:** `git branch` (A branch atual aparece marcada com um `*`).
- **Criar nova Branch:** `git switch -c <nome-da-branch>` (Cria e muda automaticamente para o novo ramo).
- **Trocar de Branch:** `git switch <nome-da-branch>` (Alterar de branches).
- **Remover Branch:** `git branch -d <nome-da-branch>` (Apaga quando não for mais necessária).

### Preparação do ambiente

Execute `git branch` em um projeto que tenha pelo menos 1 commit. Você você verá a branch `main`. Se tentar criar sem commits, o Git não deixará porque não existe "história" da qual ramificar.

### Material de apoio na Pi lib

!!! info "Leia antes de começar"
    [Git: Fundamentos](https://pijunior-ufmg.github.io/pi-lib/tools/git/): seção 4.3 (operações com branches). O conteúdo de base fica na Pi lib; este módulo só traz o mínimo e o desafio.

### Referências curadas

| Recurso | Tipo | Idioma | Tempo | O que aproveitar |
|---------|------|--------|-------|------------------|
| [Documentação Git: Ramificações](https://git-scm.com/book/pt-br/v2/Ramificações-no-Git-O-Básico-de-Ramificação-e-Mesclagem) | documentação | pt | 15 min | Visualizar mentalmente as "bolas" (commits) separando-se em duas linhas. |

### Estou pronto para o desafio?

- [ ] Consigo explicar com minhas palavras o que o mapa do conceito descreve.
- [ ] Meu ambiente está funcionando (verificação acima).

---

## 3. Desafio aberto

### Contexto

Pediram a você para alterar uma característica do projeto, mas o arquivo base da `main` precisa ficar intocado para apresentações durante esta semana.

### Enunciado

Crie um diretório, inicie o repositório e faça um commit de um arquivo `.md` escrito "Código base". Após isso, você foi encarregado de adicionar uma nova característica ao projeto base. Assim, você deve isolar o desenvolvimento em uma ramificação chamada `feature/alteracao-caracteristica`, editar o arquivo `.md` escrevendo "Característica alterada" e efetuar o commit neste novo espaço temporal (branch). Prove que a alteração desaparece quando volta para a `main`.

### Requisitos e restrições

- Deve criar um arquivo `.md` na `main` com o texto inicial e commitá-lo.
- Criar a ramificação `feature/alteracao-caracteristica` a partir da `main`.
- Modificar o texto do arquivo na branch de feature e registá-lo (commit).
- Alterar novamente para a `main` e listar os commits.

### Pistas

Abra uma pista por vez, só quando estiver realmente travado.

??? tip "Pista 1: por onde começar"

    Faça o primeiro commit na `main` para que o Git tenha uma âncora antes de aplicar o comando `git switch -c`.

??? tip "Pista 2: uma ferramenta ou conceito útil"

    Lembre-se que mudar de branch na linha de comandos altera os arquivos reais no seu disco rígido e no seu editor de código na hora.

### Critérios de pronto

O desafio está concluído quando:

- [ ] Executar `git log` na `feature/alteracao-caracteristica` mostra o novo commit com a sua alteração.
- [ ] Mudar para a `main` reverte instantaneamente o arquivo `.md` para "Código base" no seu tela.

---

## 4. Pergunta de pesquisa

### A pergunta

Por que o Git às vezes não nos deixa mudar de branch (apresentando um erro de *overwrite*) e pede que façamos o *commit* antes de usar o `git switch`?

### Por que essa pergunta

Esta é uma frustração diária. Entender que não podemos pular realidades com alterações "soltas" evita pânico quando a ferramenta bloqueia a navegação.

---

## 5. Entregável documentado

### O que entregar

1. As **evidências** do desafio (veja abaixo).
2. Uma **nota em Markdown** com o modelo abaixo.

**Onde entregar:** no seu fork deste repositório, em `entregas/<seu-nome>/git/modulo-03/`, por meio de um **Pull Request** para a `main`.

- **Branch:** `feat/git-m03-<seu-nome>`
- **Título do PR e dos commits:** `feat(git-m03): descrição curta`
- **Nome da nota:** `docs/nota-m03.md`

### Evidências e estrutura de arquivos

!!! warning "O repositório do exercício fica fora do seu fork"
    O desafio pede `git init` e vários commits. Faça tudo em uma pasta de treino **fora** do fork (ex.: `~/treino-git-m03/`). Se houver uma pasta `.git` dentro de `entregas/`, o PR quebra (vira um submódulo). Para entregar, copie para `entregaveis/` apenas as evidências em texto:

    - `historico.txt`: saída de `git log --graph --oneline --all`
    - `branches.txt`: saída de `git branch`

```text
entregas/<seu-nome>/git/modulo-03/
├── docs/
│   └── nota-m03.md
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
# Módulo 3: Trabalhando com Branches Locais: nota de [Seu Nome]

## Contexto
O que eu precisava resolver, em 2 ou 3 frases. (Ex: Precisava isolar o desenvolvimento de uma nova característica criando uma branch, garantindo que o código na `main` ficasse intacto).

## O que eu fiz
As decisões principais, na ordem em que aconteceram.
Inclua trechos de código ou comandos importantes em blocos com a linguagem indicada (ex: `git switch -c`).

## O que deu errado e como resolvi
Pelo menos um erro, dúvida ou beco sem saída que encontrei, e como saí dele. (Ex: tentei criar a branch antes de fazer o commit inicial e o Git não permitiu).

## Resposta à pergunta de pesquisa
Minha resposta sobre o porquê de o Git às vezes bloquear a mudança de branch pedindo um commit (erro de *overwrite*), com minhas palavras.

**Fontes:**
- [Título da fonte](link)

## Como reproduzir
Passos e comandos exatos para outra pessoa conseguir repetir a criação da branch, alteração do arquivo e retorno para a `main`.

## Dúvidas que ficaram
O que ainda não está claro para mim sobre o uso de branches locais.
````

### Como a nota é avaliada

Veja a rubrica (funciona, entendimento, pesquisa, documentação e autonomia) em "Como a nota é avaliada", no `README.md` do repositório.
