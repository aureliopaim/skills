# Guia para agentes

Repositório de skills de uso geral. Não há aplicação, build nem testes automatizados: o produto são os arquivos Markdown e YAML das skills.

## Estrutura

- `.claude/skills/<skill>/`: versão do Claude Code.
- `.agents/skills/<skill>/`: versão do Codex e do Antigravity.

Toda skill existe nas duas pastas. Ao alterar uma, aplique a mesma mudança na outra no mesmo commit.

## Diferenças permitidas entre as versões

| Item | `.claude` | `.agents` |
| --- | --- | --- |
| Modelos a preencher | `templates/` | `assets/` |
| `agents/openai.yaml` | não existe | obrigatório |
| Nomes de ferramentas | `AskUserQuestion`, subagentes `Explore` | `request_user_input`, subagentes do Codex |

Todo o resto deve ser idêntico. Os modelos, incluindo o `PROMPT.md`, e os arquivos de `references/` são iguais nas duas.

## Regras de escrita

- Português do Brasil, com acentuação correta. Tipos de commit, nomes de ferramentas e termos técnicos ficam como são.
- Sem conteúdo de um projeto específico: nada de nomes de produtos, caminhos da máquina, stacks fixas ou comandos que só existem em um repositório. O que varia por projeto vai para um modelo, como o `references/projeto.md`, que continua com os campos `{{…}}` neste repositório.
- O `SKILL.md` começa na primeira linha com `---`, sem linha em branco antes.
- Frontmatter com `name` e `description`. O `name` é igual ao da pasta, em minúsculas com hífens. A `description` diz o que a skill faz e quando usá-la, com até 1024 caracteres e sem `<` ou `>`.
- `agents/openai.yaml`: textos entre aspas, `short_description` com 25 a 64 caracteres e `default_prompt` citando `$nome-da-skill`.
- Arquivos de apoio são citados no `SKILL.md` por caminho relativo à pasta da skill.
- Não crie `README.md` ou changelog dentro da pasta de uma skill. O `README.md` em `planejar-specs` é um modelo gerado pela skill, não documentação.

## Cuidados

- Uma skill pode citar outra pelo nome: o `PROMPT.md` da `planejar-specs` usa a `commit`. Ao renomear uma skill, procure o nome antigo no repositório inteiro.
- Ao incluir, remover ou renomear uma skill, atualize o `README.md` da raiz.

## Validação

Confira a paridade entre as versões. Os três primeiros comandos não devem mostrar nada; o último deve mostrar apenas os nomes de ferramentas e os caminhos `templates/` e `assets/`.

```bash
diff .claude/skills/commit/SKILL.md .agents/skills/commit/SKILL.md
```

```bash
diff -r .claude/skills/planejar-specs/templates .agents/skills/planejar-specs/assets
```

```bash
diff -r .claude/skills/planejar-specs/references .agents/skills/planejar-specs/references
```

```bash
diff .claude/skills/planejar-specs/SKILL.md .agents/skills/planejar-specs/SKILL.md
```

Se o Codex estiver instalado, valide cada pasta de skill com o validador dele (precisa de PyYAML):

```bash
for s in .claude/skills/* .agents/skills/*; do python3 ~/.codex/skills/.system/skill-creator/scripts/quick_validate.py "$s"; done
```

## Git

- Mensagens no padrão Conventional Commits, em português. Use a skill `commit`.
- Adicione arquivos pelo nome. Não use `git add .` nem `git add -A`.
- Não faça push sem pedido explícito.
