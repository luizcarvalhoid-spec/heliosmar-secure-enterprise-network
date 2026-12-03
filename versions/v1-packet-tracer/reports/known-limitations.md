# Limitações e decisões técnicas — V1

- **ASA 5505 no Packet Tracer:** verificar previamente suporte real à topologia proposta (inside/outside/DMZ, interfaces, rotas e NAT). É um equipamento legado simulado.
- **Syslog:** o Packet Tracer oferece simulação simplificada. Não presumir que o ASA enviará todos os bloqueios. Documentar quais dispositivos, tipos e severidades foram efetivamente recebidos.
- **Port Security / DHCP Snooping / BPDU Guard:** alguns recursos e validações variam conforme o switch e a versão do simulador. Confirmar com comandos e testes.
- **WLAN:** inicialmente dois APs separados e associados a VLANs diferentes. Múltiplos SSIDs em um AP dependem dos modelos disponíveis.
- **HTTP:** usado como simplificação didática. Produção exige HTTPS/TLS e outros controles.
- **Internet:** os serviços são locais à simulação, não acesso à Internet pública real.
- **Alta disponibilidade:** fora do escopo da V1. Será discutida como melhoria futura.

Registrar aqui qualquer adaptação necessária na implementação.
