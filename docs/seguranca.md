# Segurança

## Autenticação

- **Senhas de login** são guardadas como hash com sal, nunca em texto.
- **Senha provisória**: uma conta criada pela administração recebe uma senha temporária, mostrada uma única vez. No primeiro acesso, a pessoa é obrigada a criar a própria senha, e nada mais é liberado até lá.
- **Sessão**: cookie assinado, `HttpOnly`, `SameSite=Strict`, com validade limitada. A assinatura inclui o hash da senha, então trocá-la invalida as sessões antigas.
- **Limite de tentativas**: após uma série de senhas erradas em pouco tempo, o endereço fica bloqueado por um período.
- **Política de senha**: tamanho mínimo, bloqueio de senhas óbvias e proibição de senha igual ao login.

## Cofre de acessos

- Senhas de equipamentos e sistemas são **cifradas** antes de entrar no banco. A chave de cifragem fica fora do banco e fora do repositório.
- A listagem nunca traz a senha. Revelar exige uma ação específica, que fica registrada no histórico do acesso.
- As rotas do cofre só respondem por HTTPS, para que as senhas não trafeguem em texto aberto.
- Sem a chave, o cofre fica desligado. Trocar a chave sem recifrar os dados torna as senhas irrecuperáveis.

## Proteção de escrita

- Toda requisição que altera dados exige um cabeçalho próprio da aplicação. Um site de terceiros não consegue enviá-lo sem uma permissão de origem que o sistema nunca concede.
- Entradas são validadas antes de chegar ao banco, com limites de tamanho e formato.
- Arquivos enviados passam por validação de tipo e tamanho antes de serem guardados.

## Exposição

- A interface não é a fronteira de segurança. O servidor confere a permissão em cada rota.
- Somente as páginas e arquivos necessários à instalação são acessíveis sem login, e nenhum deles contém segredos.
- Logs não registram senhas, chaves nem tokens.

## Configuração

- Todos os segredos vêm de variáveis de ambiente. O arquivo de exemplo traz só os nomes, sem valores.
- O sistema não sobe se um segredo obrigatório estiver vazio ou curto demais.
