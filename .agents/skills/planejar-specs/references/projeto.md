# Constituição do projeto

> **Modelo.** Enquanto esta nota existir, a skill extrai estas informações do repositório a cada uso (fase 1). Ao copiar a skill para dentro de um projeto, preencha-o e apague esta nota: as regras e os comandos de validação ficam fixos e a skill deixa de redescobri-los.

A fonte das regras são os guias do projeto: {{`AGENTS.md`, `CLAUDE.md`, guias por área}}. Este arquivo resume o que toda spec precisa respeitar e lista a validação por área. Se divergir dos guias, valem os guias.

## Invariantes

Regras que nenhuma spec pode violar. Quando a feature tocar o assunto, cada uma vira NFR e critério de aceite (com teste negativo quando couber).

1. **Isolamento de dados.** {{ex.: toda consulta filtra pelo tenant do usuário; ID vindo do cliente não é autorização; spec com acesso a dados tem teste negativo de outro tenant}}
2. **Contratos nas duas pontas.** {{pares produtor/consumidor do projeto, ex.: API ↔ front, serviço A ↔ fila ↔ serviço B}}. Mudou payload, rota, evento ou variável: a spec cobre produtor e consumidor e atualiza exemplos e documentação.
3. **Segredos.** {{arquivos e valores que nunca são versionados nem aparecem em log, exceção ou resposta}}
4. **Banco.** {{onde ficam as migrações, padrão de idempotência, ordem de aplicação, se o schema está no repositório}}
5. **Deploy e operação.** {{restrições, ex.: instância única de um worker, volumes que nunca são apagados}}
6. **Árvore de trabalho.** Preservar alterações existentes; não recriar arquivos excluídos sem necessidade.

## Áreas

| Área | Stack | Guia |
| --- | --- | --- |
| `{{pasta/}}` | {{linguagem, framework, banco; particularidades como "warnings são erros"}} | `{{pasta/AGENTS.md}}` |

## Validação por área

Use na seção de validação do `PROMPT.md` só as linhas das áreas que a feature toca.

| Área | Comando | Observação |
| --- | --- | --- |
| `{{pasta/}}` | `{{comando de build/teste}}` | {{pré-requisitos, tempo, o que não é coberto}} |
| documentação | conferir links, caminhos e exemplos contra arquivos e rotas reais | |

Categorias a considerar na spec de validação e QA, justificando as que não se aplicam: inspeção estática, build, testes automatizados, integração real, HTTP/runtime, inspeção visual, publicação ou homologação. Testes com dados ou serviços reais usam recursos descartáveis.

Falhas que já existiam antes da spec devem ser identificadas como preexistentes, não escondidas.
