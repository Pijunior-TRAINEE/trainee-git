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

Uma *branch* (ramificação) é um clone independente do seu código num dado instante. O Git permite criar um ambiente paralelo para experimentar novas ideias sem alterar a ramificação principal (`main`). Se abrir o ficheiro numa branch, ele terá um conteúdo; se saltar para a outra, os ficheiros reverterão perfeitamente para o outro estado.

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

Execute `git branch` num projeto que tenha pelo menos 1 commit. Verá a branch `main`. Se tentar criar sem commits, o Git não deixará porque não existe "história" da qual ramificar.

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

Foi-lhe pedido para alterar uma característica do projeto, mas o arquivo base da `main` precisa ficar intocado para apresentações durante esta semana.

### Enunciado

Crie um diretório, inicie o repositório e faça um commit de um arquivo `.md` escrito "Código base". Após isso, você foi encarregado de adicionar uma nova característica ao projeto base. Assim, você deve isolar o desenvolvimento numa ramificação chamada `feature/alteracao-caracteristica`, editar o arquivo `.md` escrevendo "Característica alterada" e efetuar o commit neste novo espaço temporal (branch). Prove que a alteração desaparece quando volta para a `main`.

### Requisitos e restrições

- Deve criar um ficheiro `.md` na `main` com o texto inicial e commitá-lo.
- Criar a ramificação `feature/alteracao-caracteristica` a partir da `main`.
- Modificar o texto do arquivo na branch de feature e registá-lo (commit).
- Alterar novamente para a `main` e listar os commits.

### Pistas

Abra uma pista por vez, só quando estiver realmente travado.

??? tip "Pista 1: por onde começar"

    Faça o primeiro commit na `main` para que o Git tenha uma âncora antes de aplicar o comando `git switch -c`.

??? tip "Pista 2: uma ferramenta ou conceito útil"

    Lembre-se que mudar de branch na linha de comandos altera os ficheiros reais no seu disco rígido e no seu editor de código na hora.

### Critérios de pronto

O desafio está concluído quando:

- [ ] Executar `git log` na `feature/alteracao-caracteristica` mostra o novo commit com a sua alteração.
- [ ] Mudar para a `main` reverte instantaneamente o arquivo `.md` para "Código base" no seu ecrã.

---

## 4. Pergunta de pesquisa

### A pergunta

Porque é que o Git por vezes não nos deixa mudar de branch (apresentando um erro de *overwrite*) e pede que façamos o *commit* antes de usar o `git switch`?

### Por que essa pergunta

Esta é uma frustração diária. Entender que não podemos saltar realidades com alterações "soltas" evita pânico quando a ferramenta bloqueia a navegação.

---

## 5. Entregável documentado

Aqui está a Seção 5 para o **Módulo 4** formatada exatamente com o template oficial que enviou anteriormente:

```markdown
## 5. Entregável documentado
### O que entregar

1. O resultado do desafio (código, arquivos ou link), conforme os critérios de pronto.
2. Uma **nota em Markdown** com o modelo abaixo.

**Onde entregar:** no seu fork deste repositório, dentro da pasta exclusiva `entregas/<seu-nome>/versionamento/modulo-03/`, por meio de um **Pull Request** para a `main` com título no padrão `feat(git-m03): entrega <seu-nome>`.

**Nome do arquivo:** `docs/nota-branches-<seu-nome>.md`

### Estrutura de arquivos sugerida

O seu entregável deve seguir a organização de diretórios do repositório/branch:

```text
.
├── docs/                      # Documentação extra, diagramas, esquemas ou notas
│   └── nota-branches-<seu-nome>.md # Nota em Markdown com a reflexão e respostas
├── src/                       # Código-fonte (desafios com código)
│   └── arquivo.md             # Arquivo base criado durante o desafio
├── entregaveis/               # Artefatos textuais, relatórios, PDFs ou exports
│   └── .gitkeep
└── README.md                  # Apresentação do projeto/desafio e como executar

```

Observações:

* O `README.md` deve explicar **como executar** o que foi feito, em passos que outra pessoa consiga repetir.
* O `.gitkeep` é um arquivo vazio que serve só para o Git versionar a pasta `entregaveis/` mesmo sem conteúdo (o Git não versiona pastas vazias). Quando a pasta tiver arquivos de verdade, ele pode ser apagado.
* Desafios sem código mantêm a pasta `src/` na estrutura, para que todos os módulos tenham a mesma organização. (Neste caso, o `arquivo.md` do desafio fica dentro dela).
* Nomes de arquivos e pastas em minúsculas, sem acentos e sem espaços (use hífen).

### Modelo da nota

```markdown
# Módulo 3 Trabalhando com Branches Locais: nota de [Seu Nome]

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

```

```

```