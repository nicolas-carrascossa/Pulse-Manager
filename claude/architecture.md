## Stack Tecnológica

Back-end:
- Node.js
- Express
- TypeScript

Banco de Dados:
- PostgreSQL
- pg (driver)

Testes:
- Jest
- Supertest
- pg-mem

## Camadas e Regras

`src/routes`
- Responsabilidade: Definir URLs, métodos HTTP e aplicar middlewares
- Pode: Receber instâncias de middlewares e controllers
- Não pode: Conter regras de negócio ou acessar banco de dados

`src/controllers`
- Responsabilidade: Orquestrar a requisição HTTP (req/res) e formatar respostas
- Pode: Validar formato da requisição, instanciar DTOs, chamar services
- Não pode: Acessar banco diretamente ou conter lógicas de domínio
- Dependências: `src/services`, `src/errors`

`src/services`
- Responsabilidade: Executar todas as regras de negócio
- Pode: Consumir repositories, orquestrar transações, lançar erros customizados
- Não pode: Conhecer contexto HTTP, executar queries SQL diretamente
- Dependências: `src/repositories`, `src/models`

`src/repositories`
- Responsabilidade: Persistência de dados
- Pode: Executar transações (BEGIN/COMMIT) e retornar dados
- Não pode: Conter regras de negócio
- Regra obrigatória: Apenas queries parametrizadas (`$1`, `$2`)

`src/models`
- Responsabilidade: Definir tipagens (interfaces/types) e contratos de dados

`src/errors`
- Responsabilidade: Centralizar erros customizados (ex: ValidationError, UnauthorizedError)

`src/middlewares`
- Responsabilidade: Interceptar requisições (validação de sessão, verificação de perfil, tratamento global de erro)

## Regras Estruturais Globais
- `app.ts`: Apenas configura o Express e exporta `createApp()` (para testes). Não inicializa porta.
- `server.ts`: Exclusivo para inicializar a porta (`app.listen`) e conexões de infraestrutura.