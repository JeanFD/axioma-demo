# Axioma: arquitetura de um portal de controle operacional

Estudo de arquitetura de um sistema web interno para controle de **bens patrimoniais**, **estoque**, **cofre de acessos** e **instalação de equipamentos**, usado por uma equipe pequena em uma organização com vários setores.

Este repositório documenta o sistema. **Não contém o código-fonte.** O objetivo é mostrar as decisões de modelagem, segurança, permissões e operação que o projeto exigiu.

## Por que o sistema é complexo

- **Vários domínios no mesmo portal**: bens, pessoas, locais, termos de responsabilidade, estoque por setor, acessos guardados com cifragem e instalação em massa de estações.
- **Permissões finas**: cada papel é um conjunto de capacidades, e algumas são geradas dinamicamente por setor. A interface esconde o que não é permitido, mas a decisão final fica sempre no servidor.
- **Rastreabilidade**: toda alteração relevante grava histórico campo a campo, e cada movimentação de um bem registra quem entregou, quem recebeu e o motivo.
- **Documentos gerados**: fichas e termos em PDF, com texto editável pela administração, nomeados e organizados de forma padronizada.
- **Tarefas longas** (importações, cópias, downloads) rodando em segundo plano, com progresso acompanhado pela interface.
- **Segredos**: senhas de sistemas guardadas com cifragem, separadas das senhas de login, que são guardadas como hash.
- **Operação**: implantação em contêiner, backup automático com verificação de integridade, healthchecks e testes automatizados em cada alteração.

## Documentação

- [Arquitetura: componentes, implantação, casos de uso e fluxos](docs/arquitetura.md)
- [Modelo de dados](docs/banco-de-dados.md)
- [Permissões e papéis](docs/permissoes.md)
- [Segurança](docs/seguranca.md)
- [Operação: tarefas, backup, implantação e testes](docs/operacao.md)
- [Decisões técnicas](docs/decisoes.md)

## Telas

Capturas de uma instância de demonstração com dados totalmente inventados.

![Visão geral](docs/imagens/01-visao-geral.png)
![Patrimônio](docs/imagens/02-patrimonio.png)
![Estoque por setor](docs/imagens/03-estoque.png)
![Cofre de acessos](docs/imagens/04-cofre.png)
![Administração de usuários](docs/imagens/05-administracao-usuarios.png)
![Versão para celular](docs/imagens/07-patrimonio-celular.png)

## Números

- Mais de 380 testes automatizados, executados a cada alteração.
- Uma base de dados SQLite, sem serviço externo obrigatório.
- Interface em HTML e JavaScript puro, sem etapa de build.
- Configuração inteiramente por variáveis de ambiente.

## Licença

Documentação publicada sob [licença MIT](LICENSE).
