# 05 — Matriz de acessos

Esta tabela mostra **o comportamento esperado**, não um resultado já implementado.

| ID | Origem | Destino | Serviço | Esperado | Justificativa |
|---|---|---|---|---|---|
| AC-01 | Internet | Portal na DMZ | HTTP/80 (simulação) | Permitir | Clientes consultam o portal |
| AC-02 | Internet | Servidores internos | Qualquer | Bloquear | Não expor sistemas privados |
| AC-03 | Visitantes | Internet simulada | HTTP/80, DNS/53 quando usado | Permitir | Navegação para convidados |
| AC-04 | Visitantes | Redes privadas da empresa | Qualquer | Bloquear | Isolar convidados |
| AC-05 | Engenharia | Monitoramento `192.168.30.11` | HTTP/80 (simulação) | Permitir | Trabalho operacional |
| AC-06 | Engenharia | ERP `192.168.30.10` | HTTP/80 | Bloquear | Segregação de funções |
| AC-07 | Financeiro | ERP `192.168.30.10` | HTTP/80 (simulação) | Permitir | Atividade financeira |
| AC-08 | Gestão | Dispositivos de rede | SSH/TCP 22 | Permitir | Administração autorizada |
| AC-09 | Outros usuários | Dispositivos de rede | SSH/TCP 22 | Bloquear | Privilégio mínimo |
| AC-10 | Portal DMZ | Rede de servidores | Qualquer | Bloquear | Prevenir movimentação lateral |

**Nota:** HTTP/80 simplifica testes no Packet Tracer. Em um ambiente real, o portal e sistemas com dados sensíveis devem utilizar HTTPS/TLS adequados. Portas de DNS, DHCP e tráfego de retorno precisam ser previstos quando esses serviços forem configurados. A viabilidade das regras dependerá do dispositivo e da direção da interface.

## Rastreabilidade

**SEC-001 — Visitantes não podem iniciar acesso aos servidores financeiros.**

- V1: ACL/roteamento + teste bloqueado no Packet Tracer.
- V2: política pfSense + evento real de firewall.
- V3: pesquisa SPL sobre eventos da V2.
