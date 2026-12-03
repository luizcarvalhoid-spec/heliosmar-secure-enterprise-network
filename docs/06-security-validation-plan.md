# 06 — Plano de validação

Antes de marcar um teste como concluído, registre data, máquina de origem, IP e porta de destino, ação esperada, ação observada, comando ou ferramenta e print.

| Teste | Origem | Destino | Resultado esperado |
|---|---|---|---|
| T01 | Cliente Internet | Portal DMZ HTTP | Permitido |
| T02 | Cliente Internet | ERP interno HTTP | Bloqueado |
| T03 | Visitante Wi-Fi | PC Financeiro | Bloqueado |
| T04 | Visitante Wi-Fi | Servidor web externo | Permitido |
| T05 | Engenharia | Monitoramento interno HTTP | Permitido |
| T06 | Engenharia | ERP interno HTTP | Bloqueado |
| T07 | Engenharia | SSH do switch | Bloqueado |
| T08 | Gestão | SSH do switch | Permitido |
| T09 | Portal DMZ | ERP interno HTTP | Bloqueado |

## Modelo de registro

**ID do teste:** T__  
**Data e hora:**  
**Origem/IP:**  
**Destino/IP/serviço:**  
**Política aplicada:**  
**Esperado:**  
**Observado:**  
**Evidência (caminho no repositório):**  
**Situação:** Não executado / Aprovado / Falhou / Limitação do simulador  
**Notas:**

## Interpretação

Ping usa ICMP, não TCP. Um ping negado não prova que o HTTP ou SSH foi negado: teste o serviço específico. Usaremos o modo Simulation quando útil, mas também comandos `show` e o navegador/SSH dos PCs.

Não inventar logs nem resultados; registrar somente o observado.
