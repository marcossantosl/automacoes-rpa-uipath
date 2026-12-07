# Atendimento automático de chamados no GLPI (UiPath)

Robô RPA que **acompanha a fila de chamados do GLPI**: assume os chamados novos, envia a primeira resposta ao usuário e fecha os chamados pendentes sem retorno há mais de 24 horas.

## O problema

Na fila de helpdesk, os chamados novos precisam de uma primeira resposta rápida, e os chamados *pendentes* que o usuário abandonou ficam acumulados. O robô cuida dessas duas rotinas repetitivas e deixa a equipe livre para o atendimento técnico.

## Como funciona

```
Orchestrator (gatilho) ──► lê o asset "contadorGLPI" e alterna o técnico da vez
  ─► login no GLPI (Edge) com a credencial desse técnico
  ─► extrai a tabela de chamados (ID, título, status, datas, técnico)
  ─► para cada chamado:
       • PENDENTE sem atualização há mais de 24 h  ─► muda para "Fechado"
       • NOVO e pertence ao técnico da vez:
            aberto há pouco tempo (12 ou 40 min)?  ─► pula (dá tempo de alguém atender)
            senão ─► abre o chamado, adiciona o acompanhamento
                     "Analisando as informações do chamado."
                     e muda o status para "Em atendimento"
  ─► logout e encerra o navegador
```

### Regras de negócio

| Regra | Condição |
|---|---|
| Rodízio entre técnicos | asset inteiro `contadorGLPI` (0/1) alterna a credencial a cada execução |
| Distribuição dos chamados | cada credencial só atende os chamados do seu grupo de técnicos |
| Tempo de carência | o chamado só é assumido depois de 12 min (equipe) ou 40 min (técnico específico) |
| Fechamento por inatividade | status `pendente` e última atualização há mais de 1440 min |
| Datas | aceita vários formatos (`yyyy-MM-dd`, `dd/MM/yyyy`, `MM/dd/yyyy`…) |

## Tecnologias

- UiPath Studio (projeto *Portable*, VB.NET)
- `UiPath.UIAutomation.Activities`: navegação, *Extract Table Data*, *Check App State*
- Orchestrator: credential assets, integer asset e gatilho de execução
- GLPI (sistema de helpdesk open source)

## Como executar

1. Abra a pasta no UiPath Studio (`project.json`).
2. Crie no Orchestrator:
   - credential assets para os técnicos (o fluxo usa `Cred_TecnicoA` e `Cred_TecnicoB`);
   - o integer asset `contadorGLPI` com valor `0`.
3. Troque a URL do GLPI nas atividades *Go To URL* e ajuste os nomes dos técnicos nas condições.
4. Publique no Orchestrator e crie um gatilho por tempo (por exemplo, a cada 10 minutos).
