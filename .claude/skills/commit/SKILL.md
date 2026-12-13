---
name: commit
description: Analisa alterações do Git e gera mensagens de commit semânticas e atômicas em português, seguindo Conventional Commits. Quando autorizado, executa o commit com segurança. Use para gerar mensagens de commit, commitar alterações, salvar mudanças no Git ou após concluir tarefas de código.
---

# Commit Semântico

Skill global, independente de linguagem, framework, arquitetura ou sistema operacional.

Analise as alterações reais do Git, identifique seu propósito funcional e gere mensagens claras e objetivas seguindo Conventional Commits.

## 1. Intenção do usuário

- **Gerar mensagem:** analisar e apresentar o commit, sem executá-lo.
- **Fazer commit:** analisar, selecionar alterações pertinentes e executar o commit.
- **Commit e push:** executar ambas as operações somente quando explicitamente solicitadas.
- **Pedido ambíguo:** sugerir a mensagem e solicitar confirmação antes de executar.
- **Tarefa de código concluída:** sugerir uma mensagem quando pertinente, sem executar automaticamente.

Uma solicitação explícita para commitar já constitui autorização. Não pedir confirmação adicional sem necessidade.

Nunca executar `git push` sem autorização explícita. Se "subir alterações" for ambíguo, esclarecer se significa commit ou push.

## 2. Analisar o repositório

Antes de gerar a mensagem:

1. Identifique a branch e o estado do repositório.
2. Consulte convenções locais, como `AGENTS.md`, `CONTRIBUTING.md`, commitlint e histórico recente.
3. Examine `git status --short`, `git diff --stat` e `git diff --staged --stat`.
4. Inspecione os diffs relevantes para entender o propósito das alterações.
5. Considere arquivos novos, removidos, renomeados e alterações parcialmente staged.

**Preserve o staging existente:**

- Se houver alterações staged, considere-as a seleção inicial do próximo commit.
- Analise staged e unstaged separadamente.
- Não execute `git add` novamente sobre arquivos parcialmente staged sem avaliar o impacto.
- Não inclua alterações de outras tarefas ou arquivos não relacionados.
- Se não houver staging, selecione apenas alterações pertencentes ao objetivo do commit.
- Não modifique o staging preparado pelo usuário sem autorização quando isso alterar sua seleção.

Evite carregar diffs extensos desnecessariamente. Inspecione primeiro os arquivos mais relevantes e aprofunde conforme necessário.

Se não houver alterações, informe e encerre.

Se receber apenas um diff textual, gere a mensagem a partir dele, sem afirmar que inspecionou o repositório.

## 3. Classificar as alterações

Identifique o impacto funcional, não apenas os arquivos ou a sintaxe modificada.

Utilize os tipos do Conventional Commits:

| Tipo | Finalidade |
|---|---|
| `feat` | Nova funcionalidade |
| `fix` | Correção de bug |
| `refactor` | Refatoração sem mudança funcional pretendida |
| `perf` | Melhoria de desempenho |
| `docs` | Documentação |
| `test` | Testes |
| `style` | Formatação sem alteração de comportamento |
| `build` | Build e dependências |
| `ci` | Integração e entrega contínuas |
| `chore` | Manutenção geral |
| `revert` | Reversão de commit |

Regras:

- Priorize o objetivo principal da mudança.
- Utilize escopo funcional quando agregar clareza.
- Prefira nomes reais dos módulos ou domínios do projeto.
- Não invente escopos com base apenas em extensões de arquivos.
- Respeite convenções locais quando existirem.
- Mudanças em testes, modelos e documentação podem pertencer ao mesmo commit de uma funcionalidade.

## 4. Gerar a mensagem

Formato:

```text
tipo(escopo): resumo objetivo

- impacto relevante
- outro impacto relevante
```

### Título

- Português do Brasil, com acentuação correta.
- Tipo semântico em inglês.
- Até 72 caracteres, salvo convenção local diferente.
- Resumo em minúsculas, sem ponto final.
- Verbo no presente do indicativo: `adiciona`, `corrige`, `implementa`, `refatora`, `remove`, `atualiza`, `otimiza`.
- Descreva o resultado da alteração, não detalhes triviais de implementação.
- O escopo é opcional.

### Corpo

- Opcional para alterações simples.
- Utilize de 1 a 5 itens quando houver impactos relevantes a explicar.
- Prefira frases curtas, sem ponto final.
- Não repita o título ou invente benefícios.
- Preserve termos técnicos e nomes de tecnologias.

Exemplo simples:

```text
fix(auth): corrige validação de token expirado
```

Exemplo com corpo:

```text
feat(pedidos): adiciona cancelamento de pedidos

- implementa endpoint de cancelamento
- valida restrições para pedidos faturados
- adiciona testes para os novos cenários
```

### Breaking Changes

Identifique mudanças incompatíveis em contratos, APIs, configurações ou comportamentos públicos.

Quando aplicável, utilize `!` e explique a incompatibilidade:

```text
feat(api)!: altera estrutura de resposta dos pedidos

BREAKING CHANGE: consumidores precisam atualizar o tratamento das respostas
```

Adicione `Co-authored-by` somente quando houver coautoria real ou instrução legítima aplicável. Nunca invente atribuições.

## 5. Garantir commits atômicos

Cada commit deve representar uma alteração lógica e coesa.

- Mantenha juntos arquivos relacionados à mesma funcionalidade, mesmo que pertençam a camadas diferentes.
- Separe alterações funcionalmente independentes.
- Quando necessário, considere staging por trechos (`git add -p`). Sem terminal interativo, gere um patch só com os trechos desejados e aplique com `git apply --cached`.
- Não divida commits apenas por tipo de arquivo ou diretório.
- Ao sugerir múltiplos commits, apresente a mensagem e os arquivos ou trechos de cada um.

Se a divisão exigir modificar um staging existente ou houver dúvida sobre o escopo autorizado, solicite esclarecimento antes de executar.

## 6. Executar com segurança

Execute somente quando autorizado.

Antes do commit:

1. Verifique a branch e possíveis operações Git em andamento.
2. Alerte sobre commits diretos em branches potencialmente protegidas.
3. Confirme que todos os arquivos staged pertencem ao commit.
4. Verifique a presença de credenciais, chaves, tokens e arquivos sensíveis.
5. Não descarte automaticamente lockfiles, migrações ou arquivos gerados legitimamente versionados.
6. Execute `git diff --staged --check` e revise o conteúdo staged.
7. Confirme que a mensagem corresponde exatamente às alterações selecionadas.

**Restrições:**

- Nunca utilize `git add .` ou `git add -A` indiscriminadamente.
- Nunca inclua arquivos sensíveis ou alterações não autorizadas.
- Nunca descarte alterações existentes.
- Nunca execute `reset --hard`, `clean`, `rebase`, `amend` ou force push sem autorização específica.
- Nunca utilize `--no-verify` para contornar hooks.
- Não altere configurações ou arquivos do projeto apenas para facilitar o commit.
- Não execute commit comum durante conflitos ou operações Git incompatíveis.

Utilize comandos compatíveis com o ambiente, preservando UTF-8 e quebras de linha. Para mensagens multilinha, prefira `git commit -F` com entrada ou arquivo temporário adequado.

Se o commit falhar, preserve o estado do repositório, informe o erro e não contorne verificações automaticamente.

## 7. Confirmar o resultado

Após executar, verifique:

```bash
git log -1 --format="%h %s"
git status --short
```

Informe a hash, a mensagem registrada e eventuais alterações pendentes.

Não afirme que testes, commits ou pushes foram concluídos sem confirmação.

## 8. Formato de resposta

**Quando solicitado apenas o título:** apresente somente a linha do commit.

**Quando solicitada a mensagem:** apresente o título e, quando necessário, o corpo, em bloco de código pronto para copiar.

**Quando houver mudanças independentes:** proponha commits separados com seus respectivos arquivos.

**Quando executar:** confirme hash, mensagem e estado restante do repositório.

Evite explicações extensas quando a solicitação for objetiva.

## Princípio final

**Analise o diff real, preserve a intenção do desenvolvedor e produza o menor conjunto de commits semanticamente corretos, coesos e seguros.**

Não complique alterações simples nem sacrifique a segurança para automatizar o processo.
