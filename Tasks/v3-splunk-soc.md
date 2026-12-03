# V3 — Splunk SOC | Checklist

**Status:** planejada. Começar quando V2 produzir logs úteis e verificáveis.

## Telemetria
- [ ] V3-01 Conferir licença e limites da edição do Splunk escolhida.
- [ ] V3-02 Instalar/configurar Splunk no laboratório.
- [ ] V3-03 Integrar logs de firewall pfSense.
- [ ] V3-04 Integrar logs Linux e da aplicação fictícia.
- [ ] V3-05 Padronizar horário, origem e identificação dos eventos.
- [ ] V3-06 Confirmar ingestão por fonte e documentar amostras anonimizadas.

## Análise SOC
- [ ] V3-07 Criar buscas SPL para acessos bloqueados entre segmentos.
- [ ] V3-08 Criar busca SPL para autenticações malsucedidas.
- [ ] V3-09 Criar painéis com métricas de eventos e fontes.
- [ ] V3-10 Testar situações simuladas no ambiente autorizado e revisar logs.
- [ ] V3-11 Distinguir evento, alerta, falso positivo e incidente confirmado.
- [ ] V3-12 Criar pelo menos dois relatórios SOC N1 com evidências e próximos passos.
- [ ] V3-13 Configurar alertas automáticos **apenas se a licença oferecer suporte**.

## Entrega
- [ ] V3-14 Exportar consultas, configuração não sensível, imagens e instruções.
- [ ] V3-15 Revisar privacidade, qualidade das evidências e README.
- [ ] V3-16 Publicar release `v3.0-splunk-soc` após validação.
