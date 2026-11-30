# Arquitetura

O sistema é um único processo de aplicação (FastAPI) com banco SQLite. A interface é HTML e JavaScript puro, servida pelo próprio processo, sem etapa de build.

## Componentes

```mermaid
flowchart LR
    navegador["Navegador"]
    subgraph app["Aplicação (FastAPI)"]
        rotas["Rotas HTTP e sessão"]
        dominio["Módulos de domínio<br/>bens, pessoas, locais,<br/>estoque, cofre, acessos"]
        tarefas["Tarefas em segundo plano"]
        auditoria["Auditoria"]
    end
    banco[("SQLite")]
    externo["Integração externa<br/>(opcional)"]

    navegador -- "HTTPS + sessão" --> rotas
    rotas --> dominio
    dominio --> tarefas
    dominio --> auditoria
    dominio --> banco
    dominio -. "sincronização" .-> externo
```

| Parte | Função |
|---|---|
| Rotas e sessão | Autenticação, sessão assinada, validação de permissão em cada rota |
| Domínio | Uma área por módulo; cada uma com as próprias regras |
| Tarefas | Importações, cópias e geração de documentos longos, uma por vez |
| Auditoria | Histórico de alterações, reutilizado por todas as áreas |
| Banco | Arquivo SQLite criado na primeira execução; migrações feitas no próprio código |

## Implantação

```mermaid
flowchart TB
    subgraph servidor["Servidor (Docker Compose)"]
        proxy["Proxy reverso com HTTPS"]
        app["Contêiner da aplicação"]
        volume[("Volume de dados")]
        proxy --> app
        app --> volume
    end
    cliente["Estações da rede"] -- "HTTPS" --> proxy
```

A imagem é construída a partir de um `Dockerfile`. A configuração vem de variáveis de ambiente. Os segredos ficam fora do repositório.

## Casos de uso

Atores: **Administrador** (gerencia contas, papéis e cadastros), **Operador** (cadastra e movimenta bens e materiais) e **Responsável** (pessoa que recebe um bem ou acesso).

```mermaid
flowchart LR
    adm(["Administrador"])
    op(["Operador"])
    resp(["Responsável"])

    subgraph sistema["Sistema"]
        direction TB
        uc1(["Entrar e trocar a senha"])
        uc2(["Gerenciar usuários e papéis"])
        uc3(["Cadastrar bens (um ou em lote)"])
        uc4(["Editar, excluir e restaurar"])
        uc5(["Movimentar um bem"])
        uc6(["Gerar termo de responsabilidade"])
        uc7(["Consultar histórico"])
        uc8(["Gerenciar modelos, pessoas e locais"])
        uc9(["Controlar estoque por setor"])
        uc10(["Guardar acessos cifrados"])
        uc11(["Registrar pedido"])
        uc12(["Acompanhar instalação das estações"])
        uc13(["Baixar ferramentas"])
        uc14(["Fazer backup e consultar auditoria"])
    end

    adm --- uc1
    adm --- uc2
    adm --- uc8
    adm --- uc14
    op --- uc1
    op --- uc3
    op --- uc4
    op --- uc5
    op --- uc6
    op --- uc7
    op --- uc9
    op --- uc10
    op --- uc11
    op --- uc12
    op --- uc13
    resp --- uc11
    resp --- uc6
```

Alguns casos de uso dependem de configuração: o cofre só guarda senhas quando a chave de cifragem está definida, e a sincronização externa só roda quando a integração está configurada.

## Fluxo: movimentar um bem

```mermaid
sequenceDiagram
    actor Op as Operador
    participant UI as Interface
    participant API as API
    participant Dom as Domínio
    participant DB as Banco

    Op->>UI: Escolhe o bem e o novo responsável
    UI->>API: Movimentação do bem
    API->>API: Verifica sessão e permissão
    API->>Dom: movimentar(bem, dados, usuário)
    Dom->>DB: Atualiza o bem
    Dom->>DB: Grava histórico campo a campo
    Dom->>DB: Grava movimentação (tipo, de/para, motivo)
    Dom-->>API: Bem atualizado
    API-->>UI: Resposta
    UI-->>Op: Histórico atualizado
```
