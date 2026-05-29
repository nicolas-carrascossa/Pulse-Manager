## Regras Globais de Domínio
- **Deleção:** Apenas exclusão lógica (status = 'inativo'). Sem hard delete.
- **Identificação:** Formato obrigatório para ID de aluno: `PM-AAAA-NNN`.
- **Acesso:** Tabelas `historico_psicologico` e `label` exclusivas para perfil psicólogo.
- **Restrições:** Uso de `ENUM` para categorias e `CHECK` para limites lógicos (notas, idades).

## Entidades e Atributos

`aluno`
- PK: `id_aluno` (Identity)
- Atributos: `nome` (NOT NULL), `email` (NOT NULL, UNIQUE), `idade` (CHECK 0-120), `genero` (ENUM), `ocupacao`, `escolaridade`, `data_ingresso` (DEFAULT CURRENT_DATE), `status` (ENUM, NOT NULL DEFAULT 'ativo')

`membro_equipe`
- PK: `id_membro` (Identity)
- Atributos: `nome` (NOT NULL), `cargo` (ENUM, NOT NULL), `email` (NOT NULL, UNIQUE)

`psicologo`
- PK: `id_psi` (Identity)
- Atributos: `nome_psi` (NOT NULL), `cargo_psi` (ENUM, NOT NULL)

`atividade` (Unifica eventos, cursos, aulas)
- PK: `id_atividade` (Identity)
- Atributos: `titulo` (NOT NULL), `tipo` (ENUM, NOT NULL), `descricao`, `data`

`participacao` (N:M aluno/atividade)
- PK: `id_part` (Identity)
- FKs: `id_aluno`, `id_atividade`
- Atributos: `data_part` (DEFAULT CURRENT_DATE), `status_part` (BOOLEAN, NOT NULL DEFAULT FALSE), `nota` (DECIMAL 3,1, CHECK 0-10)
- Restrição: UNIQUE(`id_aluno`, `id_atividade`)

`notificacao` (Polimórfica)
- PK: `id_notificacao` (Identity)
- FK: `id_aluno`
- Atributos: `titulo` (NOT NULL), `mensagem` (NOT NULL), `data_envio` (NOT NULL DEFAULT CURRENT_DATE), `tipo` (ENUM, NOT NULL), `id_remetente` (NOT NULL), `tipo_remetente` (ENUM, NOT NULL), `nome_remetente` (NOT NULL)

`oportunidade`
- PK: `id_oportunidade` (Identity)
- FK: `id_membro`
- Atributos: `titulo` (NOT NULL), `descricao`, `tipo` (ENUM, NOT NULL), `data_publicacao` (DEFAULT CURRENT_DATE)

`agenda`
- PK: `id_agenda` (Identity)
- FKs: `id_membro`, `id_aluno`
- Atributos: `tipo_user` (ENUM, NOT NULL), `registro` (NOT NULL), `data` (NOT NULL), `status` (INTEGER, NOT NULL)

`label`
- PK: `id_lbl` (Identity)
- FKs: `id_aluno`, `id_psi`
- Atributos: `descricao` (NOT NULL), `tipo_label` (ENUM, NOT NULL)

`historico_psicologico`
- PK: `id_historico` (Identity)
- FKs: `id_aluno`, `id_psi`
- Atributos: `observacao` (NOT NULL), `titulo` (NOT NULL)