# Implementações faltantes e correções de specification drift

Leia primeiro:

* `.claude/CLAUDE.md` (se existir)
* arquitetura atual do backend
* rotas existentes
* services/repositories relacionados
* middleware/permissões atuais
* testes já existentes

Objetivo:
Implementar funcionalidades identificadas como ausentes ou divergentes da especificação durante a auditoria do backend.

IMPORTANTE:

* seguir o padrão arquitetural já existente
* NÃO criar nova arquitetura
* reutilizar services/repositories/middlewares existentes sempre que possível
* implementar incrementalmente
* antes de alterar qualquer coisa, analisar impacto e explicar o plano
* não avançar para a próxima implementação sem confirmação

---

# ❌ Funcionalidades não implementadas

## UC-03 — Visualizar notificações e oportunidades recebidas (Aluno)

Problema identificado:
Atualmente o portal do aluno possui apenas:

* GET `/api/portal/alunos/:idAluno`
* PATCH `/api/portal/alunos/:idAluno/contato`

Existe uma rota genérica:

* GET `/api/comunicacao?idAluno=X`

Porém ela NÃO possui isolamento adequado para o portal do aluno.

Risco:
Um aluno pode potencialmente visualizar notificações de outro aluno.

O que falta implementar:

### Rotas necessárias

* GET `/api/portal/alunos/:idAluno/notificacoes`
* GET `/api/portal/oportunidades`

Requisitos:

* garantir isolamento por aluno autenticado
* validar permissões corretamente
* reutilizar lógica existente de comunicação/oportunidades quando possível
* criar testes de integração

---

## UC-23 — Acessar desempenho acadêmico dos alunos (Psicólogo)

Problema identificado:
RF022 e RN020 exigem que psicólogos possam acessar desempenho acadêmico apenas dos alunos que monitoram.

Atualmente NÃO existe:

* endpoint
* service
* repository
* permission mapping

O que falta implementar:

### Endpoint necessário

* GET `/api/psicologo/alunos/:idAluno/desempenho`

Requisitos:

* retornar frequências, notas e participações
* validar vínculo psicólogo ↔ aluno
* impedir acesso a alunos sem vínculo
* adicionar permissão correspondente em `permissions.ts`
* criar testes de integração

Antes de implementar:
identifique quais tabelas/models já existem para armazenar desempenho acadêmico.

---

## UC-24 — Enviar notificações de eventos para alunos (Psicólogo)

Problema identificado:
O campo:
`tipoRemetente: 'psicologo'`

já existe no `notificacaoService`.

Porém:
não há restrição de acesso adequada.

Atualmente qualquer perfil pode enviar notificações se informar:
`tipoRemetente === 'psicologo'`

O que falta:

* restrição de perfil
* middleware/permissão adequada
* ou rota dedicada

Objetivo:
Garantir que apenas psicólogos possam criar notificações com remetente psicólogo.

Requisitos:

* analisar o melhor ponto de validação
* evitar duplicação de lógica
* criar testes cobrindo autorização

---

# ⚠️ Implementado com desvio da especificação

## UC-05 — Geração do código PM-AAAA-NNN

Problema identificado:
A lógica atual está em:
`alunoRepository.create()`

Código atual:

```ts
const codigoPm = `PM-${ano}-${String(idAluno).padStart(3, '0')}`
```

Problema:
o sequencial é GLOBAL.

Exemplo incorreto:

* último aluno de 2024 → PM-2024-050
* primeiro aluno de 2025 → PM-2025-051

Mas a RN001 exige:

* reinício anual do sequencial

Exemplo esperado:

* primeiro aluno de 2025 → PM-2025-001

Além disso:
`codigoPmService.ts`
está vazio (placeholder).

Objetivo:

* mover a lógica para o service apropriado
* respeitar a RN001
* manter separação de responsabilidades
* evitar quebra de compatibilidade

Antes de implementar:
explique como pretende resolver concorrência/consistência do sequencial anual.

---

# Processo obrigatório

1. analisar arquitetura atual
2. identificar arquivos impactados
3. explicar plano de implementação
4. implementar apenas UMA UC/correção por vez
5. rodar testes após cada etapa
6. aguardar confirmação antes de continuar
