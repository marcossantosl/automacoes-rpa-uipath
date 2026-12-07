# Automações RPA com UiPath

Robôs RPA que desenvolvi com **UiPath** para automatizar rotinas reais de infraestrutura e de suporte de TI.

| Projeto | Tecnologias | Resumo |
|---|---|---|
| [backup-switches-uipath](backup-switches-uipath/) | UiPath, automação web | Backup automático da configuração dos switches pela interface web, salvo no servidor de arquivos |
| [reboot-aps-uipath](reboot-aps-uipath/) | UiPath, PowerShell, SSH | Reboot em lote dos access points, com confirmação por ping |
| [responder-chamados-glpi-uipath](responder-chamados-glpi-uipath/) | UiPath, Orchestrator, GLPI | Assume chamados novos, envia a primeira resposta e fecha os pendentes inativos há mais de 24 h |

> **Nota:** os projetos foram anonimizados para publicação. URLs, IPs, caminhos de rede e nomes de usuários foram trocados por valores genéricos (`glpi.exemplo.com.br`, `10.0.0.x`, `tecnico_a`...), e as capturas de tela do Object Repository não foram incluídas. As automações rodaram em ambiente real de TI.

Cada pasta é um projeto do UiPath Studio independente (abra pelo `project.json`) e tem seu próprio README, com o problema, o funcionamento e como executar.

## Outros projetos

- [plataforma-multiagente-n8n](https://github.com/marcossantosl/plataforma-multiagente-n8n-plano-de-negocios): agentes de IA no n8n que transformam a ideia de um estudante em um plano de negócios completo.
