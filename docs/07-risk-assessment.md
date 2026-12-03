# 07 — Riscos do cenário

Esta é uma análise inicial de uma **empresa fictícia**. As prioridades são hipóteses para guiar o laboratório, não resultados de auditoria real.

| Risco | Impacto potencial | Prioridade inicial | Controle planejado |
|---|---|---|---|
| Acesso da Internet aos servidores internos | Vazamento ou alteração de dados | Alta | Firewall externo + rotas corretas |
| Visitante alcança Financeiro/ERP | Exposição de contratos e dados | Alta | VLAN de convidados + ACL |
| Estação de Engenharia alcança sistemas sem necessidade | Movimentação lateral | Alta | ACL + firewall interno |
| Usuário comum administra roteador/switch | Alteração indevida de regras | Alta | Rede de gestão + SSH restrito |
| Porta física não autorizada | Acesso inesperado à LAN | Média | Port Security + portas ociosas desligadas |
| Falta de visibilidade de eventos | Demora para identificar problemas | Média | Syslog básico V1, logs reais V2 e SIEM V3 |

As classificações poderão ser revistas quando fizermos os testes. Cada risco deverá ter evidência do controle correspondente.
