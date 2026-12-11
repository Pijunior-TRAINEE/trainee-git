# Trainee Git: Versionamento de Código

Bem-vindo ao trainee de Versionamento de Código (Git) da diretoria de Projetos da Pi Júnior. O objetivo não é formar você como um dicionário ambulante de comandos do terminal, e sim ajudar você a ser uma pessoa investigativa, autodidata e inovadora, que procura e aprende fluxos de trabalho e ferramentas novas por conta própria.

## Como cada módulo funciona

Todo módulo tem o mesmo formato, desenhado para você aprender a aprender e não apenas a seguir um manual de instruções cego:

1. **Mapa do conceito:** o que é e por que importa nos projetos da Pi Júnior.
2. **Mínimo para começar:** só o essencial, com referências curadas e comandos base.
3. **Desafio aberto:** enunciado com pistas, sem solução passo a passo.
4. **Pergunta de pesquisa:** um ponto avançado a ser descoberto de forma independente.
5. **Entregável documentado:** uma nota curta de aprendizado, versionada no repositório e entregue por Pull Request.

## Escada de ajuda

É perfeitamente normal (e esperado) que você trave em mensagens de erro do Git ou conflitos de merge. Ao travar, percorra a escada na ordem e registre suas dúvidas:

1. Documentação oficial da ferramenta (ex: `git --help` ou o site oficial).
2. Busca na web (StackOverflow, fóruns) com a mensagem de erro exata.
3. IA como tutor, explicitando o que você já fez, qual erro apareceu e por quê.
4. Colegas de turma.
5. Mentor designado.

## Material de apoio na Pi lib

O conteúdo de base usado nas trilhas (Git, GitHub, Python, lógica, `uv`, Docker, MkDocs, entre outros) fica na
[**Pi lib**](https://pijunior-ufmg.github.io/pi-lib/), a base de conhecimento da Pi Júnior. Cada módulo indica,
em "Material de apoio na Pi lib", o que ler antes de começar o desafio.

## Como entregar

Cada módulo rende um **entregável que você mesmo cria**: não há arquivo pronto para baixar. A entrega vai para uma pasta
própria dentro de `entregas/`, no seu fork do repositório:

```text
entregas/<seu-nome>/git/modulo-0X/
├── docs/nota-m0X.md          # sua nota de aprendizado (você cria)
├── src/                      # código ou notebooks, se o desafio tiver
├── entregaveis/              # evidências, artefatos, prints ou exports
├── pyproject.toml            # dependências com uv, se houver código Python
└── README.md                 # como reproduzir a entrega
```

- **Branch:** `feat/git-m0X-<seu-nome>`
- **Commits e título do PR:** `feat(git-m0X): descrição curta`
- **Nunca edite** os arquivos de `docs/` e nunca crie `.git` dentro da sua pasta de entrega.
- O passo a passo de Fork, commit e Pull Request está no `README.md` do repositório.

## Por onde começar

- [Versionamento de Código (Git)](versionamento/index.md)