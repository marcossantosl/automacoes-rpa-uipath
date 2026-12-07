# Backup automático de switches (UiPath)

Robô RPA que faz o **backup da configuração dos switches da rede** pela interface web de cada equipamento e guarda os arquivos num servidor de arquivos, com nome padronizado e data/hora.

## O problema

Fazer o backup de cada switch era manual: abrir o navegador, entrar no IP, fazer login, achar o menu de backup, baixar o arquivo, renomear e mover para a pasta da TI. Com dezenas de equipamentos, o processo era demorado e acabava sendo esquecido.

## Como funciona

```
CSV (ip, nome) ──► para cada switch:
   abre o Chrome no IP ─► login (credencial do Orchestrator)
   ─► menu de backup ─► baixa o arquivo de configuração
   ─► move para \\servidor-arquivos\...\BACKUP_<nome>_<dd-MM-yyyy_HH-mm-ss>.cfg
   ─► logout
   (se o switch não responder: registra no log "Switch <ip> <nome> está inacessível")
```

O robô trata **três tipos de interface**:

| Bloco | Lista de entrada | Arquivo gerado |
|---|---|---|
| Switches padrão | `backupswitches.csv` | `BACKUP_<nome>_<data>.cfg` |
| Switches Zyxel | `backupswitcheszyxel.csv` | `BACKUP_ZYX_<nome>_<data>.log` |
| Zyxel com interface diferente | IP fixo no fluxo | `BACKUP_ZYX_<nome>_<data>.log` |

O **Check App State** verifica se a tela de login e os menus apareceram antes de clicar. Se o equipamento estiver fora do ar, o robô registra o problema no log e segue para o próximo, em vez de travar a execução.

## Tecnologias

- UiPath Studio (VB.NET, projeto Windows)
- `UiPath.UIAutomation.Activities`: automação da interface web no Chrome
- `UiPath.System.Activities`: Read CSV, For Each Row, Move File, Get Credential
- Orchestrator: asset de credencial `loginSwitches`, para que nenhuma senha fique no código

## Como executar

1. Abra a pasta no UiPath Studio (`project.json`).
2. Crie no Orchestrator o asset de credencial **`loginSwitches`** (usuário e senha dos switches).
3. Monte os CSVs com as colunas `ip,nome` (há modelos em `exemplos/`) e ajuste os caminhos no `Main.xaml`:
   - caminho dos CSVs (atividade *Read CSV*);
   - pasta de download do navegador;
   - pasta de destino dos backups (*Move File*).
4. Execute o `Main.xaml`.

> Os IPs dos CSVs de `exemplos/` são fictícios.
