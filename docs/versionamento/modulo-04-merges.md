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

# Módulo 4: Integrando Códigos (Merge)

## Objetivos de aprendizagem

Ao final do módulo, o trainee será capaz de:

- Unir (merge) ramificações finalizadas de volta à ramificação principal.
- Perceber e verificar a aplicação de um *Fast-Forward* no histórico.

---

## 1. Mapa do conceito

### O que é

Depois de o trabalho numa branch estar maduro e pronto para o cliente, precisamos de trazer essas novidades de volta para o documento oficial. Chamamos a isto **Merge** (união). Se o documento oficial não sofreu outras alterações no entretanto, o Git aplica o *Fast-Forward* (avanço rápido), alinhando a história linearmente.

### Por que importa na Pi Júnior

O *Merge* é a porta final de qualquer entrega. Na equipa, todos trabalham nas suas cópias. É este processo matemático seguro que permite que o resultado dos esforços de cinco programadores durante um mês culminem num único software unificado e coeso.

### Como se conecta com o resto

- **Vem antes:** Criar Branches e fazer Commits.
- **Vem depois:** Conflitos de Merge (quando ficheiros sobrepõem) - Módulo 5.

### Vocabulário-chave

| Termo | O que significa (em uma linha) |
|-------|--------------------------------|
| **git merge** | Comando que incorpora as alterações de uma branch dentro da branch em que se encontra. |
| **Fast-forward** | Quando o histórico não ramificou efetivamente; o Git apenas avança o ponteiro principal para apanhar os commits mais recentes. |

---

## 2. Mínimo para começar

### O essencial

- **Ir para o destino final:** `git switch main` (Primeiro, sempre vá para o local que vai RECEBER o código).
- **Chamar a união:** `git merge <nome-da-branch-filha>` (Puxa e mescla os registos paralelos para cá).
- **Ver a visualização gráfica:** `git log --oneline --graph --decorate` (Mostra como as linhas se uniram).

### Preparação do ambiente

Sempre utilize `git status` para confirmar que se encontra de fato na `main` antes de escrever a palavra `merge`. Fazer o merge no lado errado é confuso de desfazer.

### Referências curadas

| Recurso | Tipo | Idioma | Tempo | O que aproveitar |
|---------|------|--------|-------|------------------|
| [Documentação: Básicos do Merge](https://git-scm.com/book/pt-br/v2/Ramificações-no-Git-O-Básico-de-Ramificação-e-Mesclagem) | documentação | pt | 10 min | Focar exclusivamente na secção de *Fast-forward*. |

### Estou pronto para o desafio?

- [ ] Consigo explicar com minhas palavras o que o mapa do conceito descreve.
- [ ] Sei qual branch deve receber o comando.

---

Aqui está a reformulação do desafio do Módulo 5 para que faça sentido e dê continuidade exata ao que foi construído no novo Módulo 4:

---

## 3. Desafio aberto

### Contexto

Você finalizou e validou a sua nova funcionalidade (a alteração da característica) na sua ramificação isolada, construída no desafio do módulo anterior. Agora, a alteração foi aprovada e o líder técnico deu autorização para integrar o código ao projeto oficial.

### Enunciado

Faça o processo de merge da ramificação `feature/alteracao-caracteristica` de volta à `main`. Como a `main` não recebeu modificações externas enquanto você trabalhava, garanta que seja efetuado um *fast-forward* limpo. Em seguida, mantenha o repositório organizado fazendo a limpeza e apagando a ramificação que já foi integrada.

### Requisitos e restrições

* Deve ser efetuado um log com grafos (`git log --graph --oneline`) para confirmar a junção das linhas.
* A ramificação isolada deve ser deletada localmente após a junção com o comando `git branch -d`.


* Tempo sugerido: 10 minutos.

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

Porque é que é uma boa prática e higiene de projeto eliminar as branches locais após realizar o merge, conforme mencionado pela secção 1.5.4?

### Por que essa pergunta

A equipe acumula centenas de *branches* em poucos meses. Saber a utilidade orgânica das mesmas é vital para evitar poluirmos a área de navegação.

---

## 5. Entregável documentado

### O que entregar

1. O resultado do desafio (código, arquivos ou link), conforme os critérios de pronto.
2. Uma **nota em Markdown** com o modelo abaixo.

**Onde entregar:** no seu fork deste repositório, dentro da pasta exclusiva `entregas/<seu-nome>/versionamento/modulo-04/`, por meio de um **Pull Request** para a `main` com título no padrão `feat(git-m04): entrega <seu-nome>`.

**Nome do arquivo:** `docs/nota-merge-<seu-nome>.md`

### Estrutura de arquivos sugerida

O seu entregável deve seguir a organização de diretórios do repositório/branch:

```text
.
├── docs/                      # Documentação extra, diagramas, esquemas ou notas
│   └── nota-merge-<seu-nome>.md # Nota em Markdown com a reflexão e respostas
├── src/                       # Código-fonte (desafios com código)
│   ├── scraper.py             # Arquivo base utilizado para o merge
│   └── requirements.txt       # Dependências do projeto (se houver)
├── entregaveis/               # Artefatos textuais, relatórios, PDFs ou exports
│   └── .gitkeep
└── README.md                  # Apresentação do projeto/desafio e como executar

```

Observações:

* O `README.md` deve explicar **como executar** o que foi feito, em passos que outra pessoa consiga repetir.
* O `.gitkeep` é um arquivo vazio que serve só para o Git versionar a pasta `entregaveis/` mesmo sem conteúdo (o Git não versiona pastas vazias). Quando a pasta tiver arquivos de verdade, ele pode ser apagado.
* Desafios sem código mantêm a pasta `src/` na estrutura, para que todos os módulos tenham a mesma organização.
* Nomes de arquivos e pastas em minúsculas, sem acentos e sem espaços (use hífen).

### Modelo da nota

```markdown
# Módulo 4 Integrando Códigos (Merge): nota de [Seu Nome]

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

```