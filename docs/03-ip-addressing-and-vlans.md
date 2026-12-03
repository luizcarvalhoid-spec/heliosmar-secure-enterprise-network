# 03 — VLANs e endereçamento

Cada setor tem uma rede própria, com máscara suficiente para os equipamentos esperados. Isso facilita aplicar controles e localizar problemas.

| VLAN | Uso | Rede/CIDR | Gateway planejado | Hosts úteis |
|---|---|---|---|---:|
| 10 | Administrativo/Financeiro | `192.168.10.0/27` | `192.168.10.1` | 30 |
| 20 | Engenharia | `192.168.20.0/26` | `192.168.20.1` | 62 |
| 30 | Servidores internos | `192.168.30.0/28` | `192.168.30.1` | 14 |
| 40 | DMZ / Portal | `172.16.40.0/28` | `172.16.40.1` | 14 |
| 50 | Gestão de TI | `192.168.50.0/28` | `192.168.50.1` | 14 |
| 60 | WLAN corporativa | `192.168.60.0/27` | `192.168.60.1` | 30 |
| 99 | WLAN visitantes | `192.168.99.0/26` | `192.168.99.1` | 62 |

## Enlaces entre dispositivos

| Ligação | Rede |
|---|---|
| ISP ↔ firewall externo | `198.51.100.0/30` |
| Firewall externo ↔ R-CORE | `10.255.0.0/30` |
| R-CORE ↔ firewall interno | `10.255.0.4/30` |
| Cliente/serviço externo simulado | `203.0.113.0/24` (reservada para exemplos) |

As redes `198.51.100.0/24` e `203.0.113.0/24` são reservadas para documentação e utilizadas aqui **apenas na Internet fictícia do laboratório**.

## IPs fixos sugeridos

| Equipamento | Endereço |
|---|---|
| Portal DMZ | `172.16.40.10/28` |
| ERP interno | `192.168.30.10/28` |
| Monitoramento interno | `192.168.30.11/28` |
| Syslog interno | `192.168.30.12/28` |
| PC Gestão | `192.168.50.10/28` |
| PC Financeiro | `192.168.10.10/27` |
| PC Engenharia | `192.168.20.10/26` |
| Laptop visitante | `192.168.99.10/26` |

**Revisar antes de aplicar:** endereços de interfaces de trânsito, IPs de switches de gestão, NAT e rotas de retorno serão definidos conforme a montagem e os recursos disponíveis.
