# implementacao_testes.md

## Objetivo

Implementar testes de integração Jest/Supertest para os endpoints que atualmente possuem apenas arquivos placeholder.

Antes de implementar:

1. analisar o padrão dos testes já existentes no projeto
2. reutilizar factories/helpers existentes
3. manter o padrão de organização atual
4. NÃO criar nova arquitetura de testes
5. seguir exatamente os padrões já usados no projeto

---

# UCs sem testes

## UC-01 e UC-02 — Portal do Aluno

Arquivo:
`tests/integration/portal-aluno.integration.test.ts`

Endpoints:

* GET `/api/portal/alunos/:idAluno`
* PATCH `/api/portal/alunos/:idAluno/contato`

Implementar ao menos:

* 1 teste happy path
* 1 teste de validação
* 1 teste de recurso inexistente
* 1 teste de autorização/permissão (se aplicável)

---

## UC-03 e UC-06 — Cadastro e Perfil do Aluno

Arquivo:
`tests/integration/alunos.integration.test.ts`

Endpoints:

* GET `/api/alunos`
* POST `/api/alunos`
* GET `/api/alunos/:idAluno`
* PATCH `/api/alunos/:idAluno`
* DELETE `/api/alunos/:idAluno`

Implementar:

* testes de CRUD principal
* validações importantes
* cenários de erro relevantes

---

## UC-20 — Saúde Mental

Arquivo:
`tests/integration/saude-mental.integration.test.ts`

Endpoints:

* GET `/api/prontuarios`
* POST `/api/prontuarios`
* GET `/api/labels`
* POST `/api/labels`

Implementar:

* listagem
* criação
* validação
* erros relevantes

---

## Agenda (RF020/RF021)

Arquivo:
`tests/integration/agenda.integration.test.ts`

Endpoints:

* GET `/api/agenda`
* POST `/api/agenda`
* PATCH `/api/agenda/:idAgenda`
* DELETE `/api/agenda/:idAgenda`

IMPORTANTE:
Validar regras de permissão para perfil gestor.

---

## Notificações e Oportunidades (RF019)

Arquivo:
`tests/integration/notificacoes.integration.test.ts`

Endpoints:

* GET `/api/comunicacao`
* POST `/api/comunicacao`
* GET `/api/comunicacao/oportunidades`
* POST `/api/comunicacao/oportunidades`

Implementar:

* fluxos principais
* validações
* cenários de erro

---

## Observação importante

O arquivo:
`jornada.integration.test.ts`

permanece placeholder propositalmente.

NÃO implementar testes nele.

A cobertura de UC-07 a UC-12 já existe em:
`uc07-uc12.integration.test.ts`

---

## Processo obrigatório

1. Primeiro analisar os testes existentes
2. Explicar rapidamente o plano de implementação
3. Implementar UM arquivo por vez
4. Rodar testes após cada implementação
5. Não avançar para o próximo arquivo sem confirmação
