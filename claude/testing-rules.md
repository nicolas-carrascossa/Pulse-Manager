## Ferramentas
- **Jest:** Asserções e testes unitários (White-box)
- **Supertest:** Requisições simuladas para integração (Black-box)
- **pg-mem:** Fallback in-memory para isolamento rápido do banco PostgreSQL

## Hooks de Ciclo de Vida
- `beforeAll`: Criação de conexões, montagem de schemas e seed global necessário.
- `beforeEach` e `backup.restore()`: Isolamento total. Restaurar estado do banco e limpar mocks para garantir zero interferência entre testes.

## Casos Obrigatórios de Teste (Por Endpoint)

- **Sucesso (Happy Path):** - Submeter payload válido
  - Expectativa: Status 200/201 e retorno do DTO esperado

- **Payload Inválido:**
  - Submeter campos ausentes, tipos incorretos (ex: string em number) ou violação de regex/limites
  - Expectativa: Status 400/422 e erro indicando a falha

- **Regra de Negócio Violada:**
  - Submeter ações proibidas por negócio (ex: perfil membro acessando dado de psicólogo; inserir registro duplicado)
  - Expectativa: Erros customizados (403 Forbidden, 409 Conflict)

- **Persistência no Banco:**
  - Para rotas de alteração (POST/PUT/PATCH/DELETE)
  - Expectativa: Chamar repositório ou rota GET para assegurar que a alteração foi de fato consolidada no banco de dados