# V1 — Cisco Packet Tracer | Checklist

**Status:** em andamento — primeira montagem visualizada; link R-CORE ↔ switch e nomes de exibição pendentes de ajuste. Objetivo: entregar a rede HeliosMar funcional e protegida, com evidências dos testes.

## Registro de progresso — 2026-12-03

- Confirmado por captura de CLI: roteador `R-CORE`, interface `GigabitEthernet0/0` em `up/up`, ainda sem endereço IP (`unassigned`).
- Outras interfaces do roteador permanecem desativadas, conforme esperado nesta fase.
- **Ainda pendente de confirmação:** gravação da configuração (`copy running-config startup-config`), nome de exibição do switch e configuração das VLANs 10, 20 e 50.
- Próximo teste: `show vlan brief` e `show interfaces trunk` no `SW-CORE`.

## Fase 1 — Planejar

- [x] V1-01 Instalar/abrir o Cisco Packet Tracer e registrar a versão. (9.0.1, identificado na captura de tela)
- [ ] V1-02 Confirmar quais modelos ASA, roteadores, switches e APs estão disponíveis.
- [ ] V1-03 Revisar o inventário de setores, equipamentos e serviços.
- [ ] V1-04 Validar o plano de VLANs, sub-redes, gateways e IPs fixos.
- [ ] V1-05 Conferir as ligações físicas e zonas do diagrama antes de montar.
- [ ] V1-06 Revisar a matriz de acesso: origem, destino, protocolo e ação.

## Registro de validação — VLANs iniciais

- Captura de `show vlan brief`: VLAN 10 FINANCEIRO, VLAN 20 ENGENHARIA e VLAN 50 GESTAO criadas e ativas no SW-CORE.
- Portas Fa0/1–Fa0/3 ainda aparecem na VLAN 1; associação às VLANs ainda pendente.
- **V1-08 continua pendente** porque VLANs 60 e 99 não foram criadas.

## Fase 2 — LAN, VLANs e VLSM

- [ ] V1-07 Inserir R-CORE, switch core, dois switches de acesso e PCs de teste.
- [ ] V1-08 Criar VLANs 10, 20, 50, 60 e 99 nos switches apropriados.
- [ ] V1-09 Configurar portas access e trunks necessários, sem usar VLAN 1 para usuários.
- [ ] V1-10 Configurar IP, máscara e gateway nas máquinas de teste.
- [ ] V1-11 Validar VLANs e trunks com comandos `show` e screenshots.
- [ ] V1-12 Salvar uma cópia funcional do arquivo `.pkt`.

## Registro de validação — Portas de acesso

- Captura de `show vlan brief` confirma: Fa0/1 na VLAN 10, Fa0/2 na VLAN 20 e Fa0/3 na VLAN 50.
- A associação das três portas de acesso está correta; ainda falta confirmar trunks e demais VLANs do projeto.
- As tarefas abrangentes V1-08 e V1-09 permanecem abertas até concluir VLANs 60/99 e os trunks necessários.

## Registro de validação — Trunk Gi0/1

- Captura de `show interfaces trunk` confirma Gi0/1 em modo `on`, encapsulamento `802.1Q`, status `trunking`.
- VLANs permitidas e ativas no trunk: 10, 20 e 50. STP encaminhando nas três VLANs.
- `copy running-config startup-config` retornou `[OK]`.
- Configuração do trunk inicial validada; V1-09 permanece aberta até os demais trunks da arquitetura estarem configurados.
- Próximo passo: subinterfaces 802.1Q no R-CORE e IPs nos PCs; testar gateways.

## Fase 3 — Roteamento e WAN

- [x] V1-13 Configurar subinterfaces 802.1Q no R-CORE para VLANs de usuários. (VLANs iniciais 10/20/50 validadas; ampliação para WLAN na fase correspondente)
- [ ] V1-14 Configurar link de trânsito ao firewall interno e rotas internas.
- [ ] V1-15 Montar roteador ISP, host externo e servidor web externo.
- [ ] V1-16 Configurar trânsito ao firewall externo, rotas e NAT necessários.
- [ ] V1-17 Comprovar conectividade básica antes de endurecer políticas.

## Registro de validação — Router-on-a-Stick

- Captura de `show ip interface brief`: Gi0/0 e subinterfaces Gi0/0.10, Gi0/0.20 e Gi0/0.50 em `up/up`, IPs 192.168.10.1, 192.168.20.1 e 192.168.50.1.
- `copy running-config startup-config` confirmou gravação `[OK]` no R-CORE.
- Ping Financeiro → gateway 192.168.10.1: **4/4 respostas, 0% perda**.
- Ping Financeiro → Engenharia 192.168.20.10: **3/4 respostas, 25% perda no primeiro teste**. Suspeita de resolução ARP; repetir para validar estabilidade.
- IP e gateway do PC de Gestão ainda precisam de confirmação. Controles de acesso entre setores ainda não foram aplicados.

## Registro de validação — Três VLANs comunicando

- Capturas do PC-GESTAO-01: ping 192.168.50.1, 192.168.10.10 e 192.168.20.10 com **4/4 respostas** cada.
- Captura do PC-FIN-01: ping 192.168.10.1 e 192.168.20.10 com **4/4 respostas** cada.
- Total dos cinco testes atuais: **20/20 respostas**, nenhuma perda observada.
- O primeiro comando do PC-GESTAO-01 foi digitado de forma concatenada e retornou `Invalid Command`; testes seguintes executados corretamente.
- Router-on-a-Stick está funcional para as VLANs 10/20/50. **Ainda não há ACL de separação entre setores**, e não se consideram todas as VLANs futuras implementadas.
- Antes de introduzir ACLs, preservar uma cópia funcional do `.pkt` e da configuração do roteador.

## Registro de validação — ACL Financeiro

- Capturas de CLI e PC-FIN-01: `ACL-FINANCEIRO-IN` na subinterface da VLAN 10, com `deny ip 192.168.10.0 0.0.0.31 192.168.20.0 0.0.0.63` e `permit ip any any`.
- Ping `192.168.10.10 → 192.168.20.10`: 4 pacotes enviados, 0 recebidos (bloqueio esperado).
- Ping `192.168.10.10 → 192.168.10.1`: 4/4 respostas (gateway acessível).
- `show access-lists ACL-FINANCEIRO-IN` registrou 4 matches na regra deny e 4 na permit.
- Este é um controle didático **parcial**, não uma política final de privilégio mínimo; demais segmentos e regras continuam pendentes.
- Próximos testes: verificar a direção inversa (Engenharia → Financeiro), salvar a configuração e documentar o comportamento assimétrico.

## Registro de validação — ACL sentido inverso

- Captura de PC-ENG-01: ping de `192.168.20.10` para `192.168.10.10` teve 4 requisições e **0 respostas (100% perda)**.
- Contador de `ACL-FINANCEIRO-IN` na regra `deny ip 192.168.10.0 0.0.0.31 192.168.20.0 0.0.0.63` aumentou de **4 para 8 matches**; `permit ip any any` permaneceu em 4.
- Interpretação consistente com respostas ICMP da VLAN 10 bloqueadas ao ingressarem em `Gi0/0.10`. A ACL é stateless; os dois sentidos de teste não equivalem a políticas bidirecionais independentes.
- Ainda não foi comprovado salvamento da configuração após aplicação da ACL; manter pendente.

## Registro de montagem — ASA interno

- Captura da topologia mostra ASA 5505 inserido ao lado direito do R-CORE, ainda sem cabos, conforme solicitado para validação.
- Captura do terminal do ASA mostra o processo de boot; inicialização completa e interfaces ainda **não confirmadas**.
- Próximo passo: aguardar o prompt do ASA e verificar `show version` e `show interface ip brief` (se suportado).
- Nenhuma tarefa de firewall configurado ou testado foi marcada como concluída.

## Registro de verificação — ASA 5505 e licença

- Saída real de `show version`: ASA 5505, ASA Software 8.4(2), licença Base; 8 interfaces Ethernet, até 3 VLANs com DMZ restrita, 0 portas trunk, 10 hosts internos.
- Saída de `show interface ip brief`: Ethernet0/0–0/7 em down/down; interfaces Vlan1 (192.168.1.1) e Vlan2 (DHCP sem endereço), protocolo down.
- Decisão de arquitetura: ASA interno com duas VLANs, uma de trânsito (outside) e outra para servidores (inside), sem trunk. R-CORE manterá suas subinterfaces 802.1Q no enlace existente com SW-CORE.
- Nenhum cabo nem endereço de trânsito/servidor do ASA foram validados nesta etapa. Configuração do firewall segue pendente.

## Registro de montagem — Rede de servidores conectada

- Captura mostra FW-INT-ASA ligado ao SW-SERVERS, com SRV-ERP, SRV-MONITOR e SRV-SYSLOG conectados ao switch.
- Enlace R-CORE ↔ ASA aparece vermelho na topologia, ainda sem comunicação validada.
- Próximo passo: configurar Gi0/1 do R-CORE e Vlan2/Ethernet0/0 do ASA na rede de trânsito 10.255.0.4/30.
- Endereços IP dos servidores, interface inside e regras de firewall ainda não foram validados.
- Não marcar V1-22 como concluída até configurar e testar o caminho interno.

## Fase 4 — Firewalls, DMZ e servidores

- [ ] V1-18 Validar capacidade do ASA externo para inside/outside/DMZ no simulador.
- [ ] V1-19 Criar DMZ e conectar Portal do Cliente.
- [ ] V1-20 Publicar somente o serviço web necessário na DMZ e testar externamente.
- [ ] V1-21 Bloquear Internet → redes internas e confirmar com teste.
- [ ] V1-22 Ligar firewall interno entre R-CORE e rede de servidores.
- [ ] V1-23 Configurar rotas de retorno, evitando caminhos que desviem do firewall.
- [ ] V1-24 Aplicar regras específicas para Engenharia, Financeiro e Gestão.
- [ ] V1-25 Aplicar ACLs de isolamento entre VLANs de usuários e visitantes.

## Fase 5 — WLAN e hardening

- [ ] V1-26 Configurar AP corporativo na VLAN 60.
- [ ] V1-27 Configurar AP visitantes na VLAN 99.
- [ ] V1-28 Validar que visitantes navegam na Internet simulada e não alcançam redes internas.
- [ ] V1-29 Proteger acesso administrativo por SSH, restrito à VLAN 50.
- [ ] V1-30 Desabilitar portas sem uso e endurecer trunks/portas access.
- [ ] V1-31 Testar Port Security, DHCP Snooping e BPDU Guard **somente se suportados**.
- [ ] V1-32 Testar Syslog básico e registrar exatamente o que o simulador entrega.

## Fase 6 — Testes, investigação e publicação

- [ ] V1-33 Executar T01–T09 do [plano de testes](../docs/06-security-validation-plan.md).
- [ ] V1-34 Registrar prints, origem, destino, portas, resultado esperado e observado.
- [ ] V1-35 Criar relatório SOC-001 de tentativa simulada de acesso indevido.
- [ ] V1-36 Exportar e revisar as configurações de roteadores, switches e firewalls.
- [ ] V1-37 Finalizar documentação, limitações e lições aprendidas em linguagem simples.
- [ ] V1-38 Salvar a versão final do `.pkt` e verificar que abre corretamente.
- [ ] V1-39 Atualizar o README com evidências reais, não resultados presumidos.
- [ ] V1-40 Publicar release `v1.0-cisco-architecture` **somente após validação**.

## Critério de conclusão

A V1 estará pronta quando outra pessoa conseguir abrir o arquivo, entender a topologia, reproduzir os testes de permissão e bloqueio e ler o que funcionou ou não.
