# Boas práticas aplicadas pela skill

Resumo das práticas que a skill segue, em forma de regra. Use para decidir casos que o `SKILL.md` não cobre.

## GitHub Spec Kit (Spec-Driven Development)

O Spec Kit separa o trabalho em etapas com artefatos próprios: constituição → `specify` → `clarify` → `plan` → `tasks` → `analyze` → `implement`. Nesta skill:

| Spec Kit | Aqui |
| --- | --- |
| `constitution.md` | Guias do projeto (`AGENTS.md`, `CLAUDE.md`, guias por área) e `references/projeto.md` (não criar outra constituição) |
| `spec.md` (o quê/porquê) | `<pasta>/README.md` |
| `/clarify` | Fase 3, perguntas ao usuário e `[PRECISA ESCLARECER]` |
| `plan.md`, `data-model.md`, `contracts/` | Seção "Contratos" do README + "Desenho" de cada `NN-*.md` |
| `tasks.md` | Seção "Tarefas" de cada `NN-*.md` |
| `/analyze` | Fase 6, checklist de consistência |
| `/implement` | `PROMPT.md`, executado numa sessão por spec |

Regras:

1. **O quê antes do como.** O README descreve problema, usuários, requisitos e sucesso sem tecnologia. O como fica nas specs numeradas.
2. **Requisitos rastreáveis.** Cada requisito tem ID (`FR-001`, `NFR-001`), é uma frase verificável com "deve", e cada spec diz quais cobre.
3. **Incerteza explícita.** Não invente o que o usuário não decidiu. Marque `[PRECISA ESCLARECER: …]` e trate como bloqueio.
4. **Fato, decisão e hipótese separados.** Fato tem caminho no código; decisão tem dono (usuário ou padrão existente) e porquê; hipótese vira pergunta ou risco.
5. **Histórias independentes e priorizadas.** P1 entrega valor sozinha; cada história tem um roteiro de teste que não depende das outras.
6. **Tarefas pequenas, ordenadas e com paralelismo marcado.** `T01…` em ordem; `[P]` só quando os arquivos são diferentes e não há dependência.
7. **Testes primeiro.** O teste que descreve o comportamento vem antes da implementação, quando a área tem testes.
8. **Consistência antes de implementar.** Cobertura de requisitos, nomes iguais, dependências sem ciclo e contratos nas duas pontas são conferidos antes da entrega.
9. **Critérios de aceite em Dado/Quando/Então**, com o modo de verificação.

## Práticas da Anthropic para trabalho com agentes

1. **Explorar → planejar → codar → validar.** Leia o código real antes de especificar; a execução também confirma o código antes de editar.
2. **Entrevistar antes de especificar.** Em features grandes, pergunte ao usuário as decisões que mudam o desenho (com opções e recomendação) em vez de presumir.
3. **Alvos verificáveis.** O agente trabalha melhor quando sabe como provar que terminou: testes, builds, comandos, roteiros. Todo critério de aceite diz como verificar.
4. **Contexto limpo por fatia.** Cada spec roda numa sessão nova. O que passa entre sessões são notas curtas e exatas no README ("Status de execução"), não o histórico da conversa.
5. **Especificidade.** Caminhos reais (`arquivo:linha`), nomes exatos, o arquivo vizinho cujo padrão seguir. Evite prosa genérica e instruções que o agente já seguiria por padrão.
6. **Não superespecificar.** A spec fixa interfaces, contratos e regras. O corpo do código fica para a execução, que vê o estado real do repositório.
7. **Subagentes para volume.** Varredura ampla e escrita repetitiva vão para subagentes com instruções autocontidas; o raciocínio, a segurança e a revisão ficam na sessão principal. Tarefas independentes rodam em paralelo.
8. **Relato fiel.** A execução diz o que passou, o que falhou (e se já falhava antes) e o que não foi verificado, com o motivo.

## Tamanho das fatias

- Cabe numa sessão: até ~150 linhas de spec, 1 ou 2 áreas do projeto, e um conjunto de validação que roda em minutos.
- Grande demais: mais de ~10 tarefas, mais de 2 áreas, ou critérios que só se verificam no fim de tudo. Divida.
- Pequena demais: não entrega nada validável sozinha. Junte com a vizinha.
- Nenhuma fatia deixa o sistema num estado intermediário inválido (build quebrado, migração sem código que a use de forma compatível).
- A última spec é sempre de validação e QA ponta a ponta, com roteiro manual do que não tem teste automatizado.
