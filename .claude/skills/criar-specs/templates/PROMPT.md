SPEC = 01

Implemente a spec número SPEC da feature `{{PASTA}}/`. O arquivo da spec é o único `{{PASTA}}/SPEC-*.md` (ex.: SPEC = 03 → `{{PASTA}}/03-*.md`). Se não houver exatamente um arquivo com esse número, pare e me avise.

## 1. Pré-requisitos

1. Rode `git status` e `git diff --stat`. Se `{{PASTA}}/README.md` tiver alterações não commitadas, o status que vale é o do último commit (`git show HEAD:{{PASTA}}/README.md`):
   - se a linha alterada for a da spec SPEC, uma execução anterior desta spec não terminou. As alterações da árvore nos arquivos que a spec cita ou cria são trabalho dela: retome a partir delas, conferindo-as contra a spec, e inclua-as no commit;
   - se for a linha de outra spec, PARE e diga qual.

   As demais alterações já presentes na árvore devem ser preservadas.
2. Leia `{{PASTA}}/README.md` inteiro, com atenção a "Decisões fechadas", "Contratos entre componentes", "Ordem de execução" (coluna "Depende de"), "Baseline de validação" e "Status de execução".
3. Se alguma dependência da spec SPEC não estiver "concluída" ou "concluída com pendências", ou se uma nota de passagem trouxer "Para a SPEC: bloqueia", PARE e diga o que falta. Não implemente nada.
4. Leia as notas de passagem das dependências. Elas valem mais que o texto das specs anteriores nos detalhes de implementação: nomes, caminhos e assinaturas criados de fato. Não valem mais que "Decisões fechadas", "Contratos entre componentes" e os requisitos (FR/NFR) do README; se uma nota contradisser algum deles, PARE e me mostre a divergência.
5. Leia a spec SPEC e os guias do projeto: {{GUIAS}}. Leia as specs das dependências só para entender interfaces, não para reimplementá-las.
6. Se a spec tiver `[PRECISA ESCLARECER: …]`, PARE e me faça a pergunta.

## 2. Explorar e planejar

1. Abra os arquivos reais que a spec cita (seção "Contexto no código") e confirme nomes, assinaturas, colunas e rotas antes de escrever código.
2. Se a spec divergir do código, siga o código, cumpra a intenção da spec e registre a divergência. Se cumprir a spec exigir mudar uma decisão fechada, um contrato ou um requisito do README, PARE e me pergunte antes de seguir.
3. Antes de editar, escreva em poucas linhas o plano de execução seguindo as tarefas `T01…` da spec, indicando o que você faz e o que vai delegar.

## 3. Divisão de modelos

A sessão principal é a responsável técnica. Ela faz o que exige raciocínio: desenho e encaixe das mudanças, interfaces e assinaturas, segurança, isolamento de dados e permissões, lógica de estado e concorrência, diagnóstico de falhas de build/teste e revisão final. Nesta feature, ficam sempre com a sessão principal: {{SENSIVEIS}}.

A escrita bruta vai para subagentes: DDL, DTOs e modelos, código repetitivo de acesso a dados, HTML/CSS/JS de tela, testes que seguem um padrão existente, documentação e exemplos de configuração.

- **Claude Code:** a sessão principal roda com Opus. Delegue com a ferramenta `Agent` e `model: "sonnet"`.
- **Codex:** a sessão principal roda com o modelo de raciocínio alto. Delegue a subagentes do Codex com o modelo padrão de subagentes configurado ou o mais leve disponível. Se subagentes estiverem desligados, faça tudo nesta sessão.

Cada delegação é autocontida: caminhos exatos, interfaces que você já decidiu, o arquivo vizinho cujo padrão deve ser seguido e os critérios de aceite da tarefa. Tarefas marcadas `[P]` rodam em paralelo. Revise o diff de cada subagente antes de considerar a tarefa feita. Se a spec for pequena ou toda sensível, não delegue: só compensa para volume de texto.

## 4. Implementar

Siga a ordem das tarefas da spec. Quando a área tem testes, escreva o teste antes da implementação e veja-o falhar pelo motivo certo. Não marque `[x]` no arquivo da spec; o progresso vai na resposta final e nas notas de passagem.

## 5. Regras

- Escopo: só a spec SPEC. O que pertencer a outra spec vai para as notas de passagem, não para o código.
- Nunca versione segredos (`.env`, tokens, senhas, chaves, connection strings, arquivos de sessão). Nenhum log, exceção ou resposta pode conter segredo.
- Confira o contrato nas duas pontas (produtor e consumidor) de qualquer integração alterada.
- Atualize READMEs, manuais e exemplos de configuração quando mudar comportamento, variáveis, rotas ou payloads.
- {{REGRAS}}
- Não faça push nem publicação, e não aplique migrações em bancos reais. O commit segue a seção 8.

## 6. Validação

Rode o que se aplica às áreas alteradas:

- **Rápidas e recortadas** (build, testes filtrados pelas áreas afetadas): em toda spec. Repita até passar.
- **Lentas** (suíte completa, ponta a ponta): só na última spec, a de maior número em "Ordem de execução" do README. Nas demais specs, não rode, mesmo que a spec, o guia do projeto ou a lista de comandos abaixo as cite; registre nas notas de passagem que ficaram para a última spec. Na última, rode cada uma **uma vez**, no fim, depois das rápidas, nunca duas ao mesmo tempo no mesmo ambiente. Se uma falhar, corrija, repita só o recorte que falhou e, no fim, rode a lenta mais uma vez. Se o projeto não tiver suíte completa ou ponta a ponta, a última spec fica com as rápidas e os roteiros dela.

Comandos:

{{VALIDACAO}}

Compare as falhas com o "Baseline de validação" do README: falha que já existia é identificada como preexistente, não escondida nem atribuída a esta spec. Depois confira um a um os critérios de aceite da spec. O que não puder ser verificado nesta sessão (ex.: precisa de banco real, serviço externo ou navegador) fica como **não verificado**, com o motivo.

## 7. Passagem para a próxima sessão

Atualize a linha da spec SPEC na tabela "Status de execução" de `{{PASTA}}/README.md`:

- Status, um destes:
  - "concluída": a validação da seção 6 passou e todos os critérios de aceite foram verificados.
  - "concluída com pendências": a validação passou e nenhum critério de aceite falhou; faltam só critérios que não puderam ser verificados nesta sessão, com o motivo, ou itens que pertencem a outra spec.
  - "bloqueada": a validação falhou, algum critério de aceite falhou ou falta uma decisão minha. Não há commit (seção 8); o trabalho fica na árvore, e uma nova execução desta spec o retoma.
- Data de hoje.
- Notas de passagem curtas e objetivas: arquivos, classes, funções, rotas e colunas criados com os nomes exatos; decisões que a spec deixava em aberto; divergências entre spec e código; critérios de aceite não verificados, com o motivo; pendências; e "Para a NN: …" com o que cada spec seguinte precisa saber. Se uma pendência impedir uma spec seguinte, escreva "Para a NN: bloqueia, …".

Se o baseline do README estava "não medido", registre nas notas o que você observou. Não altere o texto das outras specs. Se algo nelas ficou errado por causa desta implementação, registre nas notas.

## 8. Commit

Só faça o commit se a validação da seção 6 passou (falhas preexistentes do baseline não bloqueiam) e o status não é "bloqueada". Inclua as alterações desta spec e a atualização do `{{PASTA}}/README.md` no mesmo commit, nunca em commits separados: o status só vale quando está commitado junto com o código. Não inclua alterações que já estavam na árvore antes de começar, salvo o trabalho retomado de uma execução anterior desta spec (seção 1). Adicione os arquivos pelo nome, nunca com `git add -A` ou `git add .`.

Gere a mensagem no padrão semântico a partir do diff desta spec, por exemplo `feat(api): adiciona filtro de pedidos por cliente`.

- **Claude Code, Codex ou Antigravity:** use a skill `commit`, se estiver disponível, para gerar o commit.
- Sem essa skill, siga Conventional Commits: `tipo(escopo): descrição` em português, no imperativo, com até 72 caracteres. Tipos: `feat`, `fix`, `refactor`, `docs`, `test`, `chore`. O escopo é a área ou o módulo alterado.

A mensagem não leva `Co-Authored-By`, `Generated with` nem outra atribuição a agente de código ou modelo de IA, mesmo que a configuração padrão do agente peça. Esta regra vale sobre a da skill `commit`.

Faça o commit, sem push.

## 9. Resposta final

Liste:

1. O que foi implementado, por tarefa (`T01…`).
2. Título e descrição do commit. Se o commit não foi feito (validação ou critério de aceite falhando, dependência faltando ou bloqueada, `[PRECISA ESCLARECER]` na spec, decisão pendente), diga o motivo em uma frase.
