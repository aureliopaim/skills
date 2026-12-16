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

Você é o orquestrador: dispara as execuções, confere o resultado e decide o próximo passo. Não implemente código, não edite arquivos do projeto, não faça commit e não corrija o que uma execução deixou errado. Não leia o código da feature: isso é trabalho de cada sessão.

O objetivo é levar a fila até o fim sem mim. Depois da preparação, não me faça perguntas nem espere resposta: o que precisar de decisão minha fica para a resposta final, e você segue com o que ainda pode avançar.

## 2. Preparação

Faça uma vez, antes da primeira spec. É a única fase em que você pode parar para me perguntar.

1. Rode `git status`, anote o commit atual e as alterações que já estão na árvore. Elas são preservadas e nunca entram nos commits das specs, salvo o trabalho retomado do item 3.
2. Leia "Ordem de execução" e "Status de execução" do README como está no último commit (`git show HEAD:{{PASTA}}/README.md`), não da árvore de trabalho, e liste os arquivos `{{PASTA}}/NN-*.md`. Tabela e arquivos devem bater, um arquivo por número. Se não baterem, pare.
3. A fila são as specs que não estão "concluída" nem "concluída com pendências" nessa versão, na ordem da tabela, respeitando "Depende de". Se a linha de uma spec no README da árvore diferir da do último commit, uma execução anterior dela não terminou: ponha-a primeiro na fila, se as dependências permitirem. A sessão dela retoma o trabalho que ficou na árvore.
4. Descubra como usar o executor pela ajuda dele (`--help` e a listagem de modelos), sem presumir flags de memória. Confirme:
   - o modo não interativo, que recebe um prompt, trabalha até o fim e encerra;
   - o nome exato do modelo e como informar o raciocínio (flag própria, configuração ou sufixo no nome do modelo);
   - como iniciar uma sessão nova, sem continuar nem retomar conversa anterior;
   - as permissões necessárias para editar arquivos, rodar os comandos de validação e fazer commit sem ninguém para aprovar.
5. Se o modelo ou um dos níveis de raciocínio não existir, pare e me mostre as opções. Nunca troque por outro em silêncio.
6. Se a execução sem interação só funcionar com uma opção que aprova todas as permissões ou desliga o sandbox, pare e peça minha autorização antes de usá-la.
7. Mostre a fila e o comando que vai usar, e comece sem esperar resposta.

Com `EXECUTOR = subagente`, cada spec vai para um subagente novo, que não herda o contexto desta conversa. Se não for possível definir o modelo ou o raciocínio do subagente, ou se ele não puder editar, rodar comandos e fazer commit, me avise antes de começar.

## 3. Executar cada spec

Para cada spec da fila, uma de cada vez, nunca em paralelo, mesmo que o README marque specs como paralelizáveis: todas usam a mesma árvore de trabalho.

1. Se alguma dependência da spec saiu da fila (seção 5), tire esta também e siga para a próxima.
2. Rode `git status` e anote os arquivos alterados antes de começar a spec.
3. Gere o prompt: o conteúdo integral de `{{PASTA}}/PROMPT.md`, trocando só o número na linha `SPEC = NN`. Não altere o `PROMPT.md` no disco, não resuma e não acrescente instruções nem contexto das specs anteriores. Se precisar de arquivo temporário ou de log, grave fora do repositório.
4. Inicie o executor na raiz do repositório, em processo e sessão novos, com o modelo e o raciocínio da spec.
5. Espere terminar. Uma spec pode levar muito tempo: se sua ferramenta de terminal tiver limite curto, rode em segundo plano e aguarde o fim do processo, sem encerrá-lo por demora e sem iniciar a próxima.

## 4. Conferir antes de seguir

Código de saída zero e resposta otimista não bastam. Confira no repositório:

- há commit novo com as alterações dela, e nele a linha da spec em "Status de execução" está "concluída" ou "concluída com pendências";
- não sobraram alterações além das que já estavam na árvore antes de começar;
- a resposta final não traz pergunta aberta, `[PRECISA ESCLARECER]`, dependência faltando nem validação falhando.

Se tudo passar, informe em uma linha (spec, status, commit) e siga. Pendências registradas não interrompem a fila. Se uma nota de passagem trouxer "Para a NN: bloqueia", tire da fila a NN e as specs que dependem dela, e registre o motivo para a resposta final.

## 5. Quando a spec não passa

Se alguma conferência falhar, não pare a fila nem me pergunte:

1. **Nova tentativa.** Repita a spec uma única vez, em sessão nova e com o mesmo prompt, quando a falha for passageira (rede, limite de requisições, queda ou fim do processo antes do commit) ou de validação ou critério de aceite. A nova sessão retoma o trabalho que ficou na árvore.
2. **Sem nova tentativa.** Não repita quando a execução precisar de uma decisão minha: pergunta aberta, `[PRECISA ESCLARECER]`, divergência com decisão fechada, contrato ou requisito do README, ou dependência faltando.
3. **Guardar o trabalho.** Se a spec continuar sem passar e tiver deixado alterações, guarde-as num stash, sem descartar nada: `git stash push -u -m "{{PASTA}}: spec NN bloqueada" -- <arquivos>`, listando os arquivos que mudaram desde o item 2 da seção 3, incluindo `{{PASTA}}/README.md`. Um arquivo que já estava alterado antes da spec fica na árvore; registre-o na resposta final. O stash é a única alteração que você faz na árvore; não o aplique nem o apague.
4. **Seguir.** Tire da fila a spec e todas as que dependem dela, direta ou indiretamente, e siga com as demais.

Pare a fila inteira só quando nada mais puder avançar: cota esgotada, permissão negada, executor que não inicia, ou a mesma falha em specs diferentes por causa do ambiente, e não da spec. Informe onde parou e o estado da árvore.

## 6. Resposta final

Uma tabela com spec, status ("concluída", "concluída com pendências", "bloqueada", "fora da fila por dependência"), tentativas, raciocínio usado e commit ou stash. Depois, para cada spec bloqueada: o motivo, o trecho relevante da saída, o nome do stash e a decisão ou correção que falta. Por fim, os critérios de aceite não verificados e o que ficou para eu fazer. Não faça push nem publicação.
