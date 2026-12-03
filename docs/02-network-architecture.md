# 02 — Arquitetura da rede

## Modelo lógico

![Topologia inicial](assets/network-topology-v1.svg)

O caminho planejado é: **Internet simulada → roteador ISP → firewall externo → roteador interno → switches e redes de usuários**.

O **portal** fica na DMZ, conectada ao firewall externo. Os **servidores internos** ficam atrás de outro firewall, conectado ao roteador interno. O roteador aplica ACLs para limitar as comunicações entre VLANs de usuários.

## Por que dois firewalls?

- **Externo:** filtra a Internet e separa a DMZ dos sistemas internos.
- **Interno:** protege especificamente os servidores, mesmo se uma estação interna estiver comprometida.

## Ponto importante

Um firewall só controla tráfego que realmente passa por ele. Por isso, o gateway dos servidores ficará no firewall interno; não haverá rota alternativa do switch de usuários diretamente aos servidores.

## Ligações planejadas

| Origem | Destino | Função |
|---|---|---|
| Roteador ISP | ASA externo, outside | Internet simulada |
| ASA externo, DMZ | Switch DMZ → Portal | Acesso ao site |
| ASA externo, inside | R-CORE | Acesso corporativo |
| R-CORE | Switch core | VLANs de usuários em trunk |
| Switch core | Switches/APs | PCs e WLANs |
| R-CORE | ASA interno | Trânsito ao servidor |
| ASA interno | Switch servidores | Rede protegida |

Este é um desenho **proposto**, não um projeto de portas físicas já testado. Os modelos ASA do Packet Tracer possuem limites, que serão validados antes da configuração completa.

O roteador interno atuará como gateway das VLANs 10, 20, 50, 60 e 99; o firewall interno da rede 30; o firewall externo da DMZ 40.
