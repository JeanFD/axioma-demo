# Permissões e papéis

Login é **por pessoa**, com senha própria. As permissões não são fixas no código de forma simples: um **papel** é um nome mais um conjunto de **capacidades**, e cada papel é configurado pela administração.

## Como funciona

- **Capacidades fixas**: ver, editar e administrar cada área (por exemplo, bens em três níveis: ver, editar e lixeira).
- **Capacidades geradas por setor**: quando um setor é cadastrado, o sistema cria sozinho as capacidades de ver, editar e administrar o estoque daquele setor. Nenhuma linha de código muda.
- **Capacidades por categoria**: áreas sensíveis, como o cofre de acessos, liberam a visualização de senhas separadamente por tipo de acesso.

## Regras

1. **Decisão no servidor.** Cada rota de escrita e a maioria das de leitura exigem a capacidade específica. Sem ela, a resposta é `403`. A interface apenas esconde o que a pessoa não pode usar.
2. **Histórico de papéis.** Mudança de nome ou de capacidades de um papel fica registrada, com antes e depois.
3. **Desativar em vez de excluir.** Usuários e papéis não têm lixeira. Desativar já retira o acesso sem perder o registro. Um papel só pode ser removido quando nenhum usuário o usa.
4. **Proteção contra trancar a administração.** O sistema impede desativar, ou retirar a capacidade de gerenciar usuários, do último usuário que tem essa capacidade.
5. **Efeito imediato.** Trocar ou redefinir uma senha encerra as outras sessões da conta.

## Exemplo de matriz

| Capacidade | Operador | Gestor de setor | Administrador |
|---|---|---|---|
| Ver bens | sim | sim | sim |
| Editar bens | sim | sim | sim |
| Excluir definitivamente | não | não | sim |
| Ver estoque do setor A | sim | sim | sim |
| Ver estoque do setor B | não | não | sim |
| Ver senhas de uma categoria | não | conforme configurado | conforme configurado |
| Gerenciar usuários e papéis | não | não | sim |
