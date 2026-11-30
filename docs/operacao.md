# Operação

## Tarefas em segundo plano

Importações, cópias e downloads grandes rodam em uma fila com uma tarefa por vez, porque disputam disco e rede. A interface mostra o progresso e o log no canto da tela, e o acompanhamento continua mesmo se a página for recarregada.

Tarefas que falham deixam o log disponível e podem ser tentadas de novo. Erros de rede ou de API nunca derrubam o processo.

## Backup

- Uma cópia **consistente** do banco por dia, feita pela API de backup do SQLite e verificada com `integrity_check`.
- Retenção configurável; por padrão, as últimas 14 cópias.
- Arquivos anexos são espelhados. O espelho só copia o que é novo ou mudou e **não apaga** o que sumiu da origem, para que nada se perca por engano.
- O destino deve ficar em outro disco ou em uma pasta de rede. Um backup no mesmo disco protege só contra apagar o volume, não contra falha do disco.

Restaurar é parar o serviço, substituir o banco pela cópia escolhida e iniciar de novo.

## Implantação

- Uma imagem de contêiner, construída a partir do repositório.
- Um arquivo de composição define o serviço, o volume de dados e as variáveis de ambiente.
- Um proxy reverso faz a terminação de HTTPS.
- Healthchecks garantem que o proxy só aceite conexões depois que a aplicação responder.

## Testes e qualidade

- Mais de 380 testes automatizados, cada um com banco temporário próprio.
- Análise estática de código a cada alteração.
- Integração contínua: os testes rodam antes de qualquer publicação, e a publicação só acontece se eles passarem.
- Testes de permissão, de histórico e de cifragem fazem parte da suíte, não são opcionais.

## Monitoramento

- Um endpoint de métricas expõe o progresso das instalações para um coletor externo.
- A aplicação registra erros com contexto suficiente para diagnóstico, sem dados pessoais.
