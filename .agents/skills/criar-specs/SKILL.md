---
name: criar-specs
description: "Planeja uma funcionalidade ou refatoração em qualquer projeto como specs de implementação numeradas no estilo Spec-Driven Development: README da feature (o quê e por quê, requisitos, ordem e status de execução), fatias NN-*.md (plano técnico, tarefas e critérios de aceite) um PROMPT.md único para executar cada spec numa sessão nova trocando só o número e um ORQUESTRACAO.md para um agente executar todas em sequência. Use para criar ou revisar specs, especificar uma feature, transformar um plano em specs, fazer SDD ou gerar o prompt de execução ou de orquestração. Não use para implementar código; a execução de uma spec existente segue o PROMPT.md do próprio pacote."
---

# Criar specs (SDD)

Gera a especificação de uma feature para ser implementada depois, uma fatia por sessão. **Esta skill não implementa código**, não aplica migrações e não faz commit, push ou publicação, salvo pedido explícito do usuário.

Entrada: o slug da feature (`exportacao-pedidos`) ou o caminho de um plano/pedido. Saída em `<pasta>` = `<dir-specs>/<feature>/`:

```
<dir-specs>/<feature>/
├── plano.md          # entrada, se já existir (não apagar)
├── README.md         # spec da feature: o quê e por quê, ordem e status de execução
├── 01-<slug>.md      # fatias de implementação, na ordem de execução
├── 02-<slug>.md
├── ...
├── PROMPT.md         # prompt de execução único; o usuário só troca "SPEC = NN"
└── ORQUESTRACAO.md   # prompt para um agente executar todas as specs, uma sessão por spec
```

`<dir-specs>` segue a convenção que o projeto já tiver (`spec/`, `specs/`, `docs/specs/`…); sem convenção, use `spec/`. Em repositórios com sistemas independentes que mantêm specs próprias, use a pasta do sistema responsável. Nomes de pasta e de arquivo em minúsculas, separados por hífen, com dois dígitos nas fatias.

Arquivos de apoio desta skill (caminhos relativos a esta pasta):

- `assets/README.md`, `assets/spec-NN.md`, `assets/PROMPT.md` e `assets/ORQUESTRACAO.md`: modelos a preencher.
- `references/boas-praticas.md`: princípios de Spec Kit e Anthropic. Leia antes da fase 4 se não estiver seguro do formato.
- `references/projeto.md`: constituição do projeto (invariantes, áreas e comandos de validação). Na instalação global é um modelo; ao copiar a skill para um projeto, preencha-o.

**Ferramentas no Codex:**

- Perguntas: se houver ferramenta de perguntas estruturadas na sessão (ex.: `request_user_input` no modo Plan), use-a. Senão, faça perguntas numeradas no chat, cada uma com as opções e a recomendada primeiro, e espere a resposta antes de seguir.
- Varredura ampla: subagentes do Codex, se estiverem habilitados; senão, na própria sessão.

## Fluxo

Siga as fases em ordem. Cada uma corresponde a um comando do GitHub Spec Kit.

### 1. Constituição

Leia, quando existirem: `AGENTS.md` (e `AGENTS.override.md`) da raiz e das pastas afetadas, `CLAUDE.md`, `README.md`, `CONTRIBUTING.md`, a documentação de arquitetura e `references/projeto.md`.

- Se `references/projeto.md` estiver preenchido (sem a nota **Modelo** no topo), use-o como resumo; se divergir dos guias do projeto, valem os guias.
- Se ainda for o modelo, extraia do repositório as mesmas informações: invariantes (isolamento de dados, segredos, contratos, banco, deploy), áreas e stack, e comandos de validação por área (scripts de `package.json`, `Makefile`, `.sln`/`.csproj`, `pyproject.toml`, pipelines de CI). Use só comandos que existem; o que não encontrar fica "não definido" e, se a validação depender disso, vira pergunta na fase 3. Não edite a skill.
- Em projeto novo, sem código ou documentação, registre isso como situação de partida, sem inventar baseline.

Esses são os princípios que nenhuma spec pode violar. Se a feature exigir quebrar algum, isso vira pergunta na fase 3, não decisão silenciosa.

### 2. Explorar

1. Leia o plano ou pedido inteiro. Se `<pasta>` já tiver specs, pare e pergunte se é para revisar ou recomeçar; se o pedido for só o prompt de orquestração, gere apenas o `ORQUESTRACAO.md` (fase 7) sem alterar o resto.
2. Leia o código real que a feature vai tocar: pontos de entrada, contratos entre componentes, tabelas, testes e o arquivo vizinho que servirá de padrão. Para varreduras amplas, delegue a exploração.
3. Anote caminhos reais (`arquivo:linha`), nomes de classes, funções, rotas, colunas e variáveis. Tudo que a spec citar e ainda não existir será marcado **(novo)**.
4. Separe fatos comprovados no código, decisões do usuário e hipóteses. Hipótese que muda o desenho vira pergunta na fase 3; as demais vão para "Riscos e pontos de atenção".
5. Se a validação for rápida e sem efeito colateral (não exige banco real, rede externa nem deploy), rode-a e anote as falhas preexistentes para o "Baseline de validação". Senão, registre "não medido" e o motivo.

Não escreva nada em `<pasta>` antes de terminar esta fase.

### 3. Clarificar

Liste o que o plano não decide e que muda o desenho: escopo, contrato, modelo de dados, segurança, comportamento visível para o usuário. Para cada item, ofereça 2 a 4 opções com a recomendada primeiro e o porquê.

- Até 4 perguntas por rodada; faça mais rodadas se necessário.
- Não pergunte o que o código ou um padrão existente já responde: decida e registre em "Decisões fechadas".
- Dúvida que o usuário deixar em aberto vira `[PRECISA ESCLARECER: pergunta]` no ponto exato do texto. Máximo de 3 marcadores na feature; uma spec com marcador não pode ser executada.

### 4. Especificar (README da feature)

Crie `<pasta>/README.md` a partir de `assets/README.md`. Esta parte responde **o quê e por quê**, sem detalhe de implementação:

- Problema e objetivo, com o fluxo atual e o novo em diagrama de texto curto.
- Fora de escopo explícito.
- Histórias de usuário priorizadas (P1, P2, P3), cada uma testável sozinha.
- Requisitos funcionais `FR-001…` e não funcionais `NFR-001…` (segurança, isolamento de dados, desempenho, compatibilidade). Cada requisito é uma frase verificável com "deve".
- Critérios de sucesso mensuráveis.
- Decisões fechadas, cada uma com o porquê.
- Contratos entre componentes (payloads, rotas, eventos, tabelas compartilhadas), descritos uma vez e referenciados pelas specs.
- Documentação afetada: os manuais e READMEs do projeto continuam sendo a fonte de instalação, operação e contratos públicos; o pacote prevê sua atualização e não cria um manual concorrente.
- Baseline de validação da fase 2.

### 5. Planejar e fatiar

Crie `NN-<slug>.md` a partir de `assets/spec-NN.md`.

Regras de fatiamento:

- Cada fatia é executada numa sessão nova, com contexto limpo. Alvo: até ~150 linhas de spec e 1 ou 2 áreas do projeto.
- Cada fatia entrega algo validável sozinha (build/teste passando e critérios de aceite verificáveis) e não deixa o sistema em estado intermediário inválido.
- Ordem por dependência: dados (migrações) → contratos e backend → integrações → UI → deploy e documentação → validação e QA final (sempre a última spec).
- Fatias sem dependência entre si ficam marcadas como paralelizáveis na tabela de ordem.
- A spec final cobre as categorias de verificação aplicáveis (inspeção estática, build, testes automatizados, integração real, HTTP/runtime, inspeção visual, publicação ou homologação), justifica as que não se aplicam e traz roteiro manual do que não tem teste automatizado. Testes com dados ou serviços reais usam recursos descartáveis.

Dentro de cada spec:

- **Desenho** traz o que já está decidido: interfaces, assinaturas, DDL, payloads, nomes. Não escreva o corpo inteiro do código; a sessão de execução faz isso lendo o código real.
- **Tarefas** `T01, T02…` em ordem tests-first (o teste antes da implementação, quando a área tem testes). Marque `[P]` nas tarefas que podem rodar em paralelo, porque tocam arquivos diferentes e não dependem umas das outras.
- **Critérios de aceite** em Dado/Quando/Então, cada um com o modo de verificar: comando, teste ou roteiro manual.
- Validação lenta (suíte completa, ponta a ponta) só aparece nas tarefas, nos critérios e no plano de verificação da **última spec**, mesmo que o guia do projeto a exija em spec que toque código compartilhado. Nas demais, a verificação usa build e testes filtrados (incluindo as classes que exercitam o código compartilhado tocado) e o texto diz que a suíte completa fica para a spec final.
- Toda spec aponta os FR/NFR que cobre.

### 6. Analisar

Antes de entregar, confira e corrija:

- [ ] Todo FR e NFR está coberto por pelo menos uma spec, e toda spec cobre ao menos um requisito.
- [ ] O grafo de dependências não tem ciclo e bate com a tabela "Ordem de execução".
- [ ] Todo caminho citado existe no repositório ou está marcado **(novo)**.
- [ ] Nomes (classes, rotas, colunas, variáveis, status) são idênticos em todas as specs.
- [ ] Todo contrato alterado aparece nas duas pontas (produtor e consumidor).
- [ ] Nenhum `[PRECISA ESCLARECER]` sobrou, ou os que sobraram estão listados para o usuário.
- [ ] Todo critério de aceite tem como ser verificado, e todo comando de validação existe no projeto.
- [ ] As invariantes da fase 1 foram respeitadas.

### 7. Prompts de execução e orquestração

Crie `<pasta>/PROMPT.md` copiando `assets/PROMPT.md` e substituindo apenas os campos `{{…}}`:

- `{{PASTA}}`: o caminho da pasta da feature a partir da raiz (ex.: `spec/exportacao-pedidos`).
- `{{GUIAS}}`: os guias do projeto que a execução deve ler (ex.: `AGENTS.md`, `CLAUDE.md`, `api/AGENTS.md`).
- `{{SENSIVEIS}}`: trechos desta feature que a sessão principal não delega (segurança, isolamento de dados, contratos, estado).
- `{{VALIDACAO}}`: comandos das áreas envolvidas, da fase 1, separando os rápidos e recortados (build, testes filtrados por área) dos lentos (suíte completa, ponta a ponta), que o `PROMPT.md` só roda na última spec. Liste os comandos e cuidados de execução (tempo limite, trava de concorrência), mas não diga em quais specs os lentos rodam nem repita exceções do guia do projeto (ex.: "specs que alteram código compartilhado"): isso contradiz a regra do template, e a execução segue o texto mais específico.
- Em `{{REGRAS}}`, não remeta à política de testes do guia do projeto quando ela mandar rodar validação lenta fora da última spec; copie só o que não conflita (ex.: trava de concorrência, testes de banco só na sessão principal).
- `{{REGRAS}}`: invariantes do projeto que a feature toca e regras especiais dela (ex.: usar `git mv`, não mexer em tal arquivo). Uma por item; se não houver, remova a linha.

Mantenha `SPEC = 01` na primeira linha. O resto do texto é igual para todas as features: ele serve tanto ao Codex quanto ao Claude Code.

Depois crie `<pasta>/ORQUESTRACAO.md` copiando `assets/ORQUESTRACAO.md` e substituindo apenas os campos `{{…}}`. Use o que o usuário informou; não pergunte só para preenchê-los.

- `{{PASTA}}`: o mesmo do `PROMPT.md`.
- `{{EXECUTOR}}`: a CLI que vai executar as specs (ex.: `agy`, `claude`, `codex`); sem indicação, `atual`.
- `{{MODELO}}`: o modelo pedido; sem indicação, `padrão`.
- `{{RACIOCINIO}}`: o nível das specs; sem indicação, `high`.
- `{{RACIOCINIO_ULTIMA}}`: o nível da última spec; sem indicação, `xhigh`.

O texto não lista as specs nem a quantidade: o orquestrador as descobre ao rodar, então o arquivo continua válido se as specs mudarem.

### 8. Entrega

Responda com: arquivos criados, tabela de ordem com as specs paralelizáveis, decisões tomadas sem perguntar e o que ficou em aberto. Diga que há duas formas de executar: uma spec por vez, abrindo uma sessão nova com o conteúdo de `<pasta>/PROMPT.md`, ou todas em sequência, entregando `<pasta>/ORQUESTRACAO.md` a um agente, com os parâmetros das primeiras linhas conferidos.
