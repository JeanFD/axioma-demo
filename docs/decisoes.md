# Decisões técnicas

Resumo das escolhas que moldaram o sistema, com o motivo de cada uma.

| Decisão | Motivo |
|---|---|
| **SQLite em vez de um servidor de banco** | Uma equipe pequena, um único servidor e backup simples por cópia de arquivo |
| **Migrações feitas no código** | O sistema evolui com o uso; cada área cria e ajusta as próprias tabelas na inicialização |
| **Interface sem framework e sem build** | Menos peças para manter; a interface é servida pelo próprio processo |
| **Permissões como capacidades, não como papéis fixos** | Permite criar combinações novas sem mudar código, inclusive por setor |
| **Histórico campo a campo** | Permite responder "quem mudou o quê e quando" sem reconstruir o passado |
| **Desativar em vez de excluir** | Preserva o registro para auditoria; a exclusão definitiva fica restrita |
| **Cifragem separada do login** | Senhas de login nunca são recuperáveis; senhas de sistemas precisam ser reveladas, então são cifradas com chave externa |
| **Tarefas longas em fila de uma por vez** | Evita disputa de disco e rede; o progresso é visível ao usuário |
| **Configuração só por ambiente** | O mesmo código roda em desenvolvimento e em produção, sem segredos no repositório |
| **Documentos gerados no servidor** | Fichas e termos têm formato controlado e ficam arquivados junto ao registro |
