# {{NN}} — {{Título}}

## Objetivo

{{Uma a três frases: o que esta fatia entrega e como se sabe que terminou.}}

## Cobre

{{FR-00x, NFR-00x, HU-x}} — ver [README](README.md).

## Depende de

{{Specs anteriores e o que se usa de cada uma (interfaces, tabelas, rotas). "—" se nenhuma.}}

## Contexto no código

| Arquivo | Papel nesta spec |
| --- | --- |
| `{{caminho/real.ext}}:{{linha}}` | {{o que existe hoje e o que muda}} |
| `{{caminho/novo.ext}}` **(novo)** | {{o que será criado}} |
| `{{caminho/vizinho.ext}}` | Padrão a seguir para {{estilo, testes, injeção de dependência…}} |

## Desenho

{{Uma subseção por arquivo, classe ou contrato. Traga só o que está decidido: assinaturas, campos, DDL, payloads, códigos de erro, nomes. Não escreva o corpo inteiro do código. Contratos já descritos no README são referenciados, não copiados.}}

### `{{Arquivo ou classe}}`

```{{linguagem}}
{{assinaturas / DDL / tipo do payload}}
```

- {{regra de comportamento, caso de borda, erro esperado}}

## Tarefas

Ordem de execução. `[P]` = pode rodar em paralelo com as outras `[P]` vizinhas (arquivos diferentes, sem dependência).

- [ ] T01 {{teste que falha hoje e descreve o comportamento}} — `{{arquivo de teste}}`
- [ ] T02 {{implementação que faz T01 passar}} — `{{arquivo}}`
- [ ] T03 [P] {{tarefa independente}} — `{{arquivo}}`
- [ ] T04 [P] {{tarefa independente}} — `{{arquivo}}`
- [ ] T05 Documentação e exemplos de configuração afetados — `{{README / .env.example}}`

## Testes

- {{casos que os testes automatizados devem cobrir, inclusive os negativos: acesso de outro usuário ou tenant, entrada inválida, segredo ausente}}
- {{testes existentes afetados e o que muda neles}}

## Critérios de aceite

| # | Dado | Quando | Então | Como verificar |
| --- | --- | --- | --- | --- |
| CA-1 | {{estado inicial}} | {{ação}} | {{resultado observável}} | `{{comando}}` / teste `{{nome}}` / roteiro manual |

## Fora de escopo desta spec

- {{o que pertence a outra spec — citar o número}}

## Riscos e pontos de atenção

- {{o que pode dar errado, hipóteses não confirmadas, dados reais a conferir, comportamento legado a preservar}}
