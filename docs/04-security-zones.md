# 04 — Zonas de segurança

Zonas organizam os sistemas de acordo com sua função e exposição.

| Zona | O que existe nela | Proteção desejada |
|---|---|---|
| Internet | Cliente e serviço externo simulados | Não confiar nas conexões de entrada |
| DMZ | Portal do Cliente | Publicar apenas o serviço web |
| Usuários | Financeiro, Engenharia e WLAN corporativa | Separar setores e limitar comunicação |
| Visitantes | Wi-Fi de convidados | Acesso externo, sem acesso às redes da empresa |
| Servidores | ERP, monitoramento, Syslog | Permitir só conexões aprovadas |
| Gestão | Estação autorizada | Controlar administração de rede |

**VLAN não é firewall:** a VLAN cria uma separação lógica na rede local, mas o roteamento pode permitir comunicação entre VLANs. Para impor o acesso mínimo, usaremos ACLs e firewalls nos caminhos adequados.

## Regra geral

Se uma comunicação não for necessária à atividade do setor, ela não deve ser liberada. Exceções devem apontar origem, destino, porta, motivo e teste.
