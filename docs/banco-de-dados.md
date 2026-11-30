# Modelo de dados

O banco é SQLite. Cada área cria suas tabelas na primeira utilização (`CREATE TABLE IF NOT EXISTS`), e as migrações são feitas pelo próprio código. Por isso algumas tabelas só existem depois que a área é usada.

```mermaid
erDiagram
    MODELO ||--o{ BEM : "classifica"
    BEM ||--o{ HISTORICO : "registra"
    BEM ||--o{ MOVIMENTACAO : "registra"
    BEM |o--o{ BEM : "vincula"
    TERMO ||--o{ TERMO_ITEM : "agrupa"
    BEM ||--o{ TERMO_ITEM : "entra em"
    PESSOA |o--o{ TERMO : "assina"
    MOVIMENTACAO |o--o{ TERMO : "gera"
    PAPEL ||--o{ USUARIO : "concede"
    SETOR ||--o{ MATERIAL : "guarda"
    MATERIAL ||--o{ MOVIMENTO_ESTOQUE : "registra"
    SETOR |o--o{ ACESSO : "responde por"
    PESSOA |o--o{ ACESSO : "responde por"
    LOCAL |o--o{ ACESSO : "fica em"
    ESTACAO ||--o{ EVENTO_INSTALACAO : "reporta"

    MODELO {
        int id PK
        text categoria
        text nome
        text especificacoes
        real removido_em
    }
    BEM {
        text codigo PK
        int modelo_id FK
        text situacao
        text local
        text responsavel
        text numero_serie
        text vinculado_a FK
        real atualizado_em
    }
    HISTORICO {
        int id PK
        text codigo FK
        real momento
        text campo
        text antes
        text depois
        text usuario
    }
    MOVIMENTACAO {
        int id PK
        text codigo FK
        real momento
        text tipo
        text de_responsavel
        text para_responsavel
        text motivo
        text usuario
    }
    TERMO {
        int id PK
        text chave UK
        int pessoa_id FK
        text situacao
    }
    TERMO_ITEM {
        int termo_id FK
        text codigo FK
    }
    PESSOA {
        int id PK
        text nome UK
        int ativo
        real removido_em
    }
    PAPEL {
        int id PK
        text nome UK
        text capacidades
    }
    USUARIO {
        int id PK
        text login UK
        text nome
        text senha_hash
        int papel_id FK
        int ativo
        int trocar_senha
    }
    SETOR {
        int id PK
        text nome UK
        text identificador UK
    }
    MATERIAL {
        int id PK
        int setor_id FK
        text nome
        real saldo_atual
        real removido_em
    }
    MOVIMENTO_ESTOQUE {
        int id PK
        int material_id FK
        real momento
        text tipo
        real quantidade
        real saldo_depois
        text usuario
    }
    ACESSO {
        int id PK
        text tipo
        text nome
        text senha_cifrada
        int local_id FK
        int setor_id FK
        int pessoa_id FK
    }
    AUDITORIA {
        int id PK
        text tabela
        int item_id
        real momento
        text campo
        text antes
        text depois
        text usuario
    }
    ESTACAO {
        text identificador PK
        text estado
        real progresso
    }
    EVENTO_INSTALACAO {
        int id PK
        text identificador FK
        real momento
        text etapa
        text situacao
    }
```

## Convenções

- **Remoção lógica:** cadastros têm `removido_em`. Excluir só marca a data; a exclusão definitiva é uma ação separada e restrita.
- **Histórico:** `HISTORICO` guarda cada campo alterado (antes e depois). `AUDITORIA` faz o mesmo para os cadastros auxiliares, numa única tabela.
- **Movimentação:** cada movimentação registra o tipo da mudança. Termos ficam ligados à movimentação que os gerou.
- **Datas:** timestamps em segundos (`REAL`), no horário do servidor.
- **Senhas:** usuários guardam só o hash. Acessos do cofre guardam a senha cifrada, com chave fora do banco.
- **Chaves estrangeiras** são lógicas, sem `FOREIGN KEY` declarado, porque as tabelas são criadas e migradas aos poucos. A integridade é checada no código de cada área.
