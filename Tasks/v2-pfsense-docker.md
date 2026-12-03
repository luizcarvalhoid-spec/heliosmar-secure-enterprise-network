# V2 — pfSense + Docker | Checklist

**Status:** planejada. Começar depois de concluir e publicar a V1.

## Arquitetura e ambiente
- [ ] V2-01 Escolher hipervisor e registrar recursos disponíveis (RAM, CPU, armazenamento).
- [ ] V2-02 Planejar equivalência entre VLANs/zonas V1 e redes virtuais V2.
- [ ] V2-03 Criar ambientes virtuais separados de rede externa, DMZ, LAN e gestão.
- [ ] V2-04 Instalar pfSense em VM e documentar interfaces e rotas.
- [ ] V2-05 Aplicar regras de firewall com acesso mínimo.
- [ ] V2-06 Testar comunicações permitidas e bloqueadas.

## Servidores
- [ ] V2-07 Preparar VM Linux para hospedar serviços de laboratório.
- [ ] V2-08 Instalar Docker e criar configuração reproduzível com Compose.
- [ ] V2-09 Hospedar portal fictício da HeliosMar na DMZ.
- [ ] V2-10 Disponibilizar serviço interno fictício de ERP/monitoramento.
- [ ] V2-11 Usar credenciais fictícias, sem expor segredos no GitHub.
- [ ] V2-12 Configurar coleta de logs reais de firewall, Linux e aplicação.

## Evidências e entrega
- [ ] V2-13 Reexecutar testes essenciais da V1 em ambiente virtual.
- [ ] V2-14 Comparar diferenças entre simulação e laboratório virtual.
- [ ] V2-15 Documentar endereçamento, regras, prints e resultados.
- [ ] V2-16 Publicar somente arquivos de configuração sem segredos.
- [ ] V2-17 Criar release `v2.0-pfsense-docker` após validação.

**Observação:** redes virtuais separadas não simulam propriedades físicas do rádio Wi-Fi.
