# HeliosMar Energia Solar | Rede Corporativa Segura

> **Projeto de portfólio em cibersegurança**: do desenho de uma rede empresarial à investigação de eventos de segurança.

A **HeliosMar Energia Solar é uma empresa fictícia** que instala e monitora sistemas fotovoltaicos. Neste laboratório, vamos construir uma rede que permita o trabalho dos setores da empresa sem deixar todos os dispositivos acessíveis entre si.

**O desafio:** clientes precisam acessar o portal pela Internet, funcionários precisam usar os sistemas internos e visitantes precisam de Wi-Fi — mas um visitante não deve conseguir abrir arquivos financeiros, nem um serviço público deve dar acesso livre aos servidores internos.

**Estado atual:** 🟡 planejamento e preparação da V1. **Nenhum controle técnico foi validado ainda.**

## 🧭 Evolução do projeto

| Versão | Ferramentas | O que vamos demonstrar | Situação |
| --- | --- | --- | --- |
| **V1 — Rede segura** | Cisco Packet Tracer | VLANs, sub-redes, roteamento, WAN/WLAN, firewalls, ACLs e testes | 🟡 Planejamento |
| **V2 — Laboratório virtual** | pfSense, VMs Linux e Docker | Serviços reais, redes isoladas, regras e logs | ⚪ Planejada |
| **V3 — SOC e detecção** | Splunk Enterprise | Coleta de logs, SPL, dashboards e investigação | ⚪ Planejada |

**Acompanhe as tarefas:** [Tasks/README.md](Tasks/README.md) · [V1](Tasks/v1-packet-tracer.md) · [V2](Tasks/v2-pfsense-docker.md) · [V3](Tasks/v3-splunk-soc.md)

## 🏗️ Arquitetura planejada — V1

```mermaid
flowchart TD
  INTERNET["Internet simulada / cliente externo"] --> ISP["Roteador ISP"]
  ISP --> EXT["Firewall externo (ASA)"]
  EXT --> DMZ["DMZ: portal do cliente"]
  EXT --> CORE["Roteador interno / ACLs"]
  CORE --> SW["Switch core"]
  SW --> ADM["VLAN 10: Administrativo/Financeiro"]
  SW --> ENG["VLAN 20: Engenharia"]
  SW --> MGMT["VLAN 50: Gestão"]
  SW --> WIFI["VLAN 60: Wi-Fi corporativo"]
  SW --> GUEST["VLAN 99: Visitantes"]
  CORE --> INT["Firewall interno (ASA)"]
  INT --> SERV["VLAN 30: Servidores internos"]
```

> Este é um **desenho lógico inicial**, não uma topologia já configurada. Os enlaces de trânsito e as interfaces físicas serão detalhados e validados na V1. Alguns recursos do ASA no Packet Tracer são simplificados.

## 🔐 Conceitos que o laboratório precisa comprovar

- **Zonas de segurança:** Internet, DMZ, usuários, gestão e servidores protegidos.
- **Segmentação:** redes de setores diferentes não recebem acesso livre umas às outras.
- **Sub-redes:** endereçamento IPv4 com máscaras CIDR e gateways definidos.
- **LAN, VLAN, WAN e WLAN:** rede cabeada, divisão lógica, conexão externa e Wi-Fi.
- **Separação de funções:** usuários normais não administram os equipamentos.
- **Firewalls externo e interno:** barreiras diferentes para Internet e servidores.
- **Menor privilégio:** liberar apenas a comunicação necessária e bloquear o restante.

## ✅ O que será entregue em cada versão

1. **Arquivo do laboratório** e configurações organizadas por equipamento.
2. **Documentação simples** explicando o problema, as escolhas e as limitações.
3. **Testes positivos e negativos**: o que precisa funcionar e o que precisa ser bloqueado.
4. **Evidências reais** (capturas, saída de comandos e logs disponíveis), sem resultados inventados.
5. **Relatórios de análise** ligando riscos aos controles implantados.

## 📖 Documentação

| Documento | Conteúdo |
| --- | --- |
| [Cenário da empresa](docs/01-business-scenario.md) | Quem é a HeliosMar e o que precisa ser protegido |
| [Arquitetura](docs/02-network-architecture.md) | Como a rede foi planejada |
| [IPs e VLANs](docs/03-ip-addressing-and-vlans.md) | Plano de endereçamento |
| [Zonas de segurança](docs/04-security-zones.md) | O papel de cada segmento |
| [Matriz de acessos](docs/05-access-control-matrix.md) | O que permitir e bloquear |
| [Plano de testes](docs/06-security-validation-plan.md) | Como verificar as regras |
| [Avaliação de riscos](docs/07-risk-assessment.md) | Riscos e prioridades |
| [Lições aprendidas](docs/08-lessons-learned.md) | Aprendizados e melhorias |
| [Comece por aqui — V1](versions/v1-packet-tracer/README.md) | Primeiros passos no simulador |

## 📌 Como usar este repositório

1. Abra [Tasks/README.md](Tasks/README.md) e escolha a versão.
2. Faça as tarefas na ordem sugerida, com o projeto aberto no simulador.
3. Marque `[x]` **somente depois de conferir o resultado**.
4. Salve o arquivo do laboratório e as evidências nas pastas da versão.
5. Ao concluir uma versão, crie uma release no GitHub. **A primeira será `v1.0-cisco-architecture`**, após a validação.

**Transparência:** este é um laboratório educativo, não uma rede de produção. A empresa, seus clientes e os eventos de segurança são fictícios. As tecnologias e suas limitações serão identificadas na documentação.
