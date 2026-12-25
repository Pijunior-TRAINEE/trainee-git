---
titulo: "Desafio final: o ciclo completo do Git"
trilha: "git"
nivel: "avançado"
tempo_estimado: "45 minutos"
pre_requisitos: "Módulos 1 a 5"
autor: "Pi Júnior"
revisor: "Equipe Técnica"
atualizado_em: "25/12/2026"
---

# Desafio final: o ciclo completo do Git

Ao final, você percorre sozinho o ciclo inteiro: iniciar um projeto, proteger os dados sensíveis, evoluir em paralelo e resolver um conflito. Vem depois dos módulos 1 a 5; a próxima trilha é a de [GitHub](https://pijunior-trainee.github.io/trainee-github/).

**Tempo:** cerca de 1h10, sem contar a nota e a entrega: 5 nesta página, 20 nas leituras indicadas e 45 no desafio.

## 1. O mapa

É a simulação de um dia de trabalho. Você começa do zero, protege o repositório, cria uma versão estável e desenvolve melhorias em paralelo que vão se chocar.

```mermaid
flowchart TB
    A[Pasta vazia<br/>git init] --> B[.gitignore<br/>e primeiro commit]
    B --> C[app.py<br/>VERSAO = 1.0]
    C --> D[Na branch<br/>VERSAO = 2.0-beta]
    C --> E[Na main, urgência<br/>VERSAO = 1.1]
    D --> F{Merge:<br/>conflito}
    E --> F
    F --> G[Resolver, fechar o merge<br/>e apagar a branch]
```

| Peça | Onde rever |
|---|---|
| Iniciar o repositório e proteger com `.gitignore` | [módulo 1](modulo-01-fundamentos.md) |
| Preparar, registrar e ler o histórico | [módulo 2](modulo-02-commits-e-historico.md) |
| Criar a branch e trocar entre elas | [módulo 3](modulo-03-branches.md) |
| Juntar na `main` e apagar a branch | [módulo 4](modulo-04-merges.md) |
| Ler e tirar as marcações do conflito | [módulo 5](modulo-05-resolucao-de-conflitos.md) |

!!! info "Na Pi Júnior"
    Em projetos de automação, web scraping ou agentes de IA, a mesma pessoa passa por todas essas fases: inicia o repositório, protege chaves e bases locais e lida com conflitos na `main` ao integrar uma função nova.

**Para começar,** crie uma pasta nova e vazia chamada `projeto-final-git`, entre nela pelo terminal e abra-a no VS Code. Não rode nenhum comando do Git ainda. Para conferir, `ls` não deve mostrar nada.

**Leia:** a seção 5 de [Git: Fundamentos, na Pi lib](https://pijunior-ufmg.github.io/pi-lib/tools/git/#5-casos-de-uso-e-exemplos), o guia prático `pi-scraper`, que percorre o mesmo ciclo (20 min).

### Pronto para o desafio?

- [ ] Sei explicar por que não faço o primeiro commit sem um `.gitignore`.
- [ ] Sei ler a situação do projeto no `git status`.
- [ ] Sei onde consultar a documentação se aparecer um `CONFLICT`.

## 2. Desafio: a base do novo robô

O líder técnico pediu a você as fundações do novo robô de coleta de dados. A base precisa estar protegida contra vazamentos, e uma mudança de última hora no arquivo principal vai bater com a sua melhoria.

1. **Proteja.** Transforme a pasta em repositório, crie o `.gitignore` para credenciais e bases em `.csv` e faça o commit dele. Crie um `.env` (ou um `dados.csv`) de teste e confirme que ele não aparece no `git status`.
2. **Crie a base.** No `app.py`, escreva `VERSAO = "1.0"` e faça o commit.
3. **Evolua em paralelo.** Crie uma branch para testar a "extração avançada", mude para `VERSAO = "2.0-beta"` e faça o commit.
4. **Simule a urgência.** Volte à `main`, mude a mesma linha para `VERSAO = "1.1"` e faça o commit.
5. **Junte e resolva.** Faça o merge, resolva o conflito deixando `VERSAO = "2.0-beta"`, sem marcações, e feche o merge.
6. **Limpe.** Apague a branch e guarde o histórico de `git log --graph --oneline`.

No fim, o seu histórico tem este desenho, com as linhas que se separam e se juntam (o exemplo é do módulo 5):

![Terminal: conflito resolvido, commit de merge e o desenho das linhas no git log](../assets/git/git-11-conflito-resolvido.png)

**Tempo sugerido:** 45 min. Abra uma pista por vez, só quando estiver realmente travado.

??? tip "Pista 1: por onde começar"
    Uma fase por vez. Primeiro `init`, `.gitignore` e commit; depois o `app.py` e outro commit. Só então crie a branch.

??? tip "Pista 2: um conceito útil"
    Para o conflito acontecer, a `main` precisa receber um commit novo na **mesma linha** do mesmo arquivo depois que a branch foi criada.

??? tip "Pista 3: um ponto de atenção"
    No conflito, o Git fica parado esperando você. Abra o `app.py`, apague as marcações, salve, rode `git add app.py` e feche com `git commit`, sem `-m`.

## 3. Pergunta de pesquisa

Você registrou na `main` uma mudança que quebrou o projeto e precisa desfazer. Por que comandos que reescrevem a história, como o `git reset`, são perigosos em repositórios compartilhados? E qual comando desfaz a alteração mantendo o histórico? Reescrever o passado quebra o repositório no computador de todos os colegas ao mesmo tempo; desfazer com um "commit inverso" é o jeito seguro. Responda em 3 a 6 linhas na nota, com as fontes e, se puder, como testou na prática. Para buscar: *git revert vs git reset*, *how to safely undo a commit in shared git repository*, *best practices for undoing mistakes in git*.

## 4. Entrega

A pasta `projeto-final-git` fica **fora** do seu fork. A entrega vai em `entregas/<seu-nome>/git/modulo-06/`, com a nota em `docs/nota-m06.md` e, em `entregaveis/`:

- `historico.txt`: saída de `git log --graph --oneline --all`;
- `gitignore.txt`: cópia do seu `.gitignore`;
- `estado.txt`: saída de `git status`, provando que o `.csv` e o `.env` não foram registrados.

!!! danger "Atenção"
    Nenhum `.csv` ou `.env` do desafio pode subir no PR. A ausência deles é a prova de que o seu `.gitignore` funciona.

Branch, título do PR, modelo da nota e como é o retorno estão em [como entregar](https://pijunior-ufmg.github.io/pi-lib/tools/como-entregar/). Um exemplo do que contar na nota: "o `.env` continuava aparecendo no `git status`; a regra estava escrita errada no `.gitignore`; corrigi antes do commit".

- [ ] O arquivo secreto existe na pasta, mas o `git status` o ignora.
- [ ] O `git log --graph --oneline` mostra as linhas se separando e se juntando, e o `git branch` lista só a `main`.
- [ ] O `app.py` funciona e tem apenas `VERSAO = "2.0-beta"`.
