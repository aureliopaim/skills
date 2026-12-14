# skills

Skills de uso geral para agentes de código, em duas versões: uma para o Claude Code e outra para o Codex e o Antigravity. O conteúdo é em português do Brasil e não depende de linguagem, framework ou projeto.

## Skills disponíveis

| Skill | O que faz | Claude Code | Codex / Antigravity |
| --- | --- | --- | --- |
| `commit` | Analisa as alterações do Git, gera mensagens semânticas (Conventional Commits) e, quando autorizada, faz o commit. Push só com pedido explícito. | [SKILL.md](.claude/skills/commit/SKILL.md) | [SKILL.md](.agents/skills/commit/SKILL.md) |
| `criar-specs` | Planeja uma funcionalidade ou refatoração como specs numeradas (Spec-Driven Development), com um prompt único para executar cada uma numa sessão nova e um prompt de orquestração para executar todas. Não implementa código. | [SKILL.md](.claude/skills/criar-specs/SKILL.md) | [SKILL.md](.agents/skills/criar-specs/SKILL.md) |

## Estrutura

```
.claude/skills/<skill>/     # versão do Claude Code
.agents/skills/<skill>/     # versão do Codex e do Antigravity
```

## Instalação

Rode os comandos na raiz deste repositório. Eles sobrescrevem arquivos de mesmo nome já instalados.

### Para todos os seus projetos

Claude Code:

```bash
mkdir -p ~/.claude/skills && cp -R .claude/skills/commit .claude/skills/criar-specs ~/.claude/skills/
```

Codex:

```bash
mkdir -p ~/.agents/skills && cp -R .agents/skills/commit .agents/skills/criar-specs ~/.agents/skills/
```

### Para um projeto específico

Copie as pastas para `.claude/skills/` ou `.agents/skills/` na raiz do projeto e versione junto com o código.

Na `criar-specs` de um projeto, preencha o `references/projeto.md` com as regras e os comandos de validação dele e apague a nota **Modelo**. Sem isso, a skill descobre essas informações no repositório a cada uso.

## Uso

| Agente | Chamada explícita |
| --- | --- |
| Claude Code | `/commit`, `/criar-specs` |
| Codex | `$commit`, `$criar-specs` |

As skills também são acionadas pelo pedido em linguagem natural, por exemplo "faz o commit" ou "cria as specs dessa feature".

### Fluxo da `criar-specs`

1. Peça o planejamento de uma feature, a partir de um pedido ou de um arquivo de plano.
2. A skill explora o código, faz as perguntas necessárias e gera a pasta da feature com um `README.md`, as specs `NN-*.md`, um `PROMPT.md` e um `ORQUESTRACAO.md`.
3. Para executar, abra uma sessão nova com o conteúdo do `PROMPT.md`, trocando só o número em `SPEC = 01`.
4. Para executar todas em sequência, entregue o conteúdo do `ORQUESTRACAO.md` a um agente. Ele abre uma sessão limpa por spec. Ajuste nas primeiras linhas a CLI executora, o modelo e o nível de raciocínio (o da última spec é separado).

O prompt de execução usa a skill `commit` para commitar, quando ela está instalada.

## Como contribuir

As regras para alterar as skills estão no [AGENTS.md](AGENTS.md).
