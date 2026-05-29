# Contexto do projeto

Leia nesta ordem:

1. docs/context/project-overview.md
2. docs/context/architecture.md
3. docs/context/database.md
4. docs/context/testing-rules.md
5. docs/context/usecases/[UC atual]

Regras:

- implementar apenas o caso de uso solicitado
- não antecipar UCs futuras
- seguir arquitetura em camadas
- usar apenas queries parametrizadas
- services contêm regras de negócio
- erros herdam de AppError