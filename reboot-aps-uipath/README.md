# Reboot automático de Access Points (UiPath + PowerShell)

Robô RPA que **reinicia em lote os access points (APs) Wi-Fi** da rede por SSH e confirma, por ping, se cada um desligou e voltou a funcionar.

## O problema

APs que ficam muito tempo ligados podem degradar o Wi-Fi, e reiniciar um por um à mão é demorado. A automação faz isso em lote, numa janela de manutenção, e deixa no log o resultado de cada equipamento.

## Como funciona

```
CSV (ip) ──► para cada AP:
  1. ping ─► OFFLINE? registra "AP deve estar desligado ou com problema" e pula
  2. conecta por SSH (plink) e envia o comando "reboot"
  3. monitora o ping:
       - espera o AP cair (até 30 tentativas, a cada 10 s)
       - depois espera ele voltar a responder
  4. log: "pingando com sucesso" ou "AP não foi reiniciado"
```

Toda a parte de rede roda em scripts **PowerShell** chamados de dentro do UiPath (*Invoke PowerShell*):

| Etapa | O que o script faz | Retorno |
|---|---|---|
| Teste inicial | `ping.exe -n 1` e procura `TTL=` na resposta | `ONLINE` / `OFFLINE` |
| Reboot | abre o `plink.exe -ssh`, aceita a chave do host e envia `reboot` | — |
| Confirmação | laço que espera o AP cair e depois voltar | `SUCESSO` / `NAO_REINICIOU` |

## Tecnologias

- UiPath Studio (VB.NET)
- PowerShell (`ping.exe`, `WScript.Shell.SendKeys`)
- PuTTY / `plink.exe` para o SSH

## Como executar

1. Instale o PuTTY (o fluxo usa `C:\Program Files\PuTTY\plink.exe`).
2. Monte o CSV com a coluna `ip` (modelo em `exemplos/dtroteadores.csv`) e ajuste o caminho na atividade *Read CSV*.
3. No `Main.xaml`, troque `SUA_SENHA_AQUI` pela senha de administrador dos APs.
   **Recomendado:** usar um *Get Credential* do Orchestrator em vez de deixar a senha no código.
4. Execute o `Main.xaml`.

## Melhorias possíveis

- Ler a senha de um asset de credencial do Orchestrator.
- Trocar o `SendKeys` por `plink -batch` com um comando remoto direto, que é mais confiável.
- Gerar um relatório (CSV/e-mail) com o resultado de cada AP.
