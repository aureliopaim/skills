# {{Título da feature}}

{{Uma ou duas frases: o que a feature entrega e para quem.}}

## Problema

{{Como funciona hoje, com caminhos reais (`arquivo:linha`), e o que falta ou dói. Em projeto sem código, diga isso: é a situação de partida.}}

```
{{fluxo atual em uma linha: A → B → C}}
```

## Objetivo

{{O que muda para o usuário e para o sistema.}}

```
{{fluxo novo}}
```

## Fora de escopo

- {{O que não será feito agora, e por quê, se não for óbvio.}}

## Histórias de usuário

| ID | Prioridade | História | Como testar sozinha |
| --- | --- | --- | --- |
| HU-1 | P1 | Como {{papel}}, quero {{ação}} para {{benefício}}. | {{roteiro curto que prova a história sem depender das outras}} |
| HU-2 | P2 | … | … |

P1 é o mínimo que já entrega valor; P2 e P3 podem ficar para depois sem quebrar P1.

## Requisitos funcionais

- **FR-001**: O sistema deve {{comportamento verificável}}.
- **FR-002**: …

## Requisitos não funcionais e segurança

- **NFR-001**: {{isolamento de dados e permissões: quem pode ver e alterar o quê}}.
- **NFR-002**: {{segredos: onde ficam, o que nunca aparece em log, erro ou resposta}}.
- **NFR-003**: {{compatibilidade: o que continua funcionando igual}}.

## Critérios de sucesso

- **CS-1**: {{resultado mensurável, ex.: "pedido feito pelo novo canal recebe a mesma resposta que pelo canal atual"}}.

## Decisões fechadas

| # | Decisão | Por quê |
| --- | --- | --- |
| D1 | {{decisão}} | {{motivo e alternativa descartada}} |

## Contratos entre componentes

{{Payloads, rotas, eventos, tabelas e variáveis compartilhadas entre componentes. Cada contrato aparece uma vez aqui; as specs referenciam esta seção. Remova a seção se a feature não cruzar componentes.}}

### {{Produtor}} → {{Consumidor}}: `{{MÉTODO /rota}}`

```json
{{exemplo de payload}}
```

## Documentação afetada

- `{{caminho do manual, README ou exemplo de configuração}}`: {{o que muda}}. As specs atualizam estes documentos; este pacote não substitui a documentação do projeto.

## Ordem de execução

| # | Spec | Área | Depende de | Cobre |
| --- | --- | --- | --- | --- |
| 01 | [{{Título}}](01-{{slug}}.md) | `{{pasta}}` | — | FR-001, NFR-001 |
| 02 | [{{Título}}](02-{{slug}}.md) | `{{pasta}}` | 01 | FR-002 |
| NN | [Validação e QA](NN-validacao-e-qa.md) | todas | 01–{{NN-1}} | CS-1… |

{{Quais specs podem rodar em paralelo, ex.: "01 e 02 são independentes entre si." Restrições de implantação entre etapas, se houver.}}

Para executar, abra uma sessão nova com o conteúdo de [PROMPT.md](PROMPT.md), trocando só o número na primeira linha. Para executar todas em sequência, entregue a um agente o conteúdo de [ORQUESTRACAO.md](ORQUESTRACAO.md), conferindo os parâmetros das primeiras linhas.

## Baseline de validação

{{Data, comandos rodados no planejamento e falhas que já existiam antes da feature. Se não foi possível rodar, "não medido" e o motivo; a primeira sessão de execução registra o baseline nas notas de passagem.}}

## Status de execução

Cada spec é executada em uma sessão nova. Ao terminar, a sessão atualiza a linha da spec, no mesmo commit do código, e registra, em "Notas de passagem", o que a próxima precisa saber: nomes exatos criados, decisões que a spec deixava em aberto, divergências entre spec e código e pendências. Uma pendência que impede uma spec seguinte aparece como "Para a NN: bloqueia, …".

As notas valem mais que o texto das specs nos detalhes de implementação (nomes, caminhos, assinaturas). Elas não alteram "Decisões fechadas", "Contratos entre componentes" nem os requisitos: esses só mudam por decisão do usuário.

Status possíveis:

- `pendente`: ainda não executada.
- `concluída`: validação passou e todos os critérios de aceite foram verificados.
- `concluída com pendências`: validação passou e nenhum critério falhou; faltam só verificações impossíveis na sessão, com o motivo, ou itens de outra spec.
- `bloqueada`: validação ou critério de aceite falhou, ou falta uma decisão do usuário. Fica sem commit, só na árvore de trabalho, e impede as specs que dependem dela. Uma nova execução da spec retoma esse trabalho; o orquestrador tenta uma vez e, se ela continuar bloqueada, guarda o trabalho num stash e segue com as specs independentes.

| Spec | Status | Data | Notas de passagem |
| --- | --- | --- | --- |
| 01 | pendente | | |
| 02 | pendente | | |
