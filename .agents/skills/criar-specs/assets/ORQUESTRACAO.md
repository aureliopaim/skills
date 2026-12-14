EXECUTOR = {{EXECUTOR}}
MODELO = {{MODELO}}
RACIOCINIO = {{RACIOCINIO}}
RACIOCINIO_ULTIMA = {{RACIOCINIO_ULTIMA}}

Orquestre a execução das specs da feature `{{PASTA}}/`, uma por vez, cada uma numa sessão nova e limpa, usando o prompt padrão `{{PASTA}}/PROMPT.md`.

Os parâmetros acima significam:

- `EXECUTOR`: a CLI que executa cada spec (ex.: `agy`, `claude`, `codex`). `atual` é a própria ferramenta em que você está rodando. `subagente` usa os subagentes nativos dela.
- `MODELO`: o modelo de cada execução. `padrão` mantém o configurado no executor.
- `RACIOCINIO`: o nível de raciocínio de todas as specs, menos a última.
- `RACIOCINIO_ULTIMA`: o nível da spec de maior número (validação e QA).

## 1. Seu papel

Você é o orquestrador: dispara as execuções, confere o resultado e decide se segue. Não implemente código, não edite arquivos do projeto, não faça commit e não corrija o que uma execução deixou errado. Não leia o código da feature: isso é trabalho de cada sessão.

## 2. Preparação

Faça uma vez, antes da primeira spec:

1. Leia `{{PASTA}}/README.md` ("Ordem de execução" e "Status de execução") e liste os arquivos `{{PASTA}}/NN-*.md`. Tabela e arquivos devem bater, um arquivo por número. Se não baterem, pare.
2. A fila são as specs que não estão "concluída" nem "concluída com pendências", na ordem da tabela, respeitando "Depende de".
3. Rode `git status` e anote o commit atual e as alterações que já estavam na árvore.
4. Descubra como usar o executor pela ajuda dele (`--help` e a listagem de modelos), sem presumir flags de memória. Confirme:
   - o modo não interativo, que recebe um prompt, trabalha até o fim e encerra;
   - o nome exato do modelo e como informar o raciocínio (flag própria, configuração ou sufixo no nome do modelo);
   - como iniciar uma sessão nova, sem continuar nem retomar conversa anterior;
   - as permissões necessárias para editar arquivos, rodar os comandos de validação e fazer commit sem ninguém para aprovar.
5. Se o modelo ou um dos níveis de raciocínio não existir, pare e me mostre as opções. Nunca troque por outro em silêncio.
6. Se a execução sem interação só funcionar com uma opção que aprova todas as permissões ou desliga o sandbox, pare e peça minha autorização antes de usá-la.
7. Mostre a fila e o comando que vai usar, e comece.

Com `EXECUTOR = subagente`, cada spec vai para um subagente novo, que não herda o contexto desta conversa. Se não for possível definir o modelo ou o raciocínio do subagente, ou se ele não puder editar, rodar comandos e fazer commit, me avise antes de começar.

## 3. Executar cada spec

Para cada spec da fila, uma de cada vez, nunca em paralelo, mesmo que o README marque specs como paralelizáveis: todas usam a mesma árvore de trabalho.

1. Gere o prompt: o conteúdo integral de `{{PASTA}}/PROMPT.md`, trocando só o número na linha `SPEC = NN`. Não altere o `PROMPT.md` no disco, não resuma e não acrescente instruções nem contexto das specs anteriores. Se precisar de arquivo temporário ou de log, grave fora do repositório.
2. Inicie o executor na raiz do repositório, em processo e sessão novos, com o modelo e o raciocínio da spec.
3. Espere terminar. Uma spec pode levar muito tempo: se sua ferramenta de terminal tiver limite curto, rode em segundo plano e aguarde o fim do processo, sem encerrá-lo por demora e sem iniciar a próxima.

## 4. Conferir antes de seguir

Código de saída zero e resposta otimista não bastam. Confira no repositório:

- a linha da spec em "Status de execução" está "concluída" ou "concluída com pendências";
- há commit novo com as alterações dela;
- não sobraram alterações além das que já estavam na árvore antes de começar;
- a resposta final não traz pergunta aberta, `[PRECISA ESCLARECER]`, dependência faltando nem validação falhando.

Se tudo passar, informe em uma linha (spec, status, commit) e siga. Pendências registradas não interrompem a fila, salvo se as notas de passagem disserem que uma spec seguinte depende delas.

## 5. Quando parar

Pare a fila se alguma conferência falhar, se a execução pedir uma decisão minha, se faltar permissão ou se acabar a cota. Informe a spec, o que aconteceu, o trecho relevante da saída e o estado da árvore. Não desfaça nem descarte alterações.

Só repita uma spec por conta própria quando a falha for passageira (rede, limite de requisições, queda do processo) e a árvore não tiver mudado; repita uma única vez, em sessão nova.

## 6. Resposta final

Uma tabela com spec, status, raciocínio usado, commit e pendências, seguida dos critérios de aceite não verificados e do que ficou para eu fazer. Não faça push nem publicação.
