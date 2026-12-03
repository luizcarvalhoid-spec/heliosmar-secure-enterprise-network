# 01 — Cenário da empresa

A **HeliosMar Energia Solar** é uma empresa fictícia que desenvolve projetos de energia solar, instala sistemas fotovoltaicos e acompanha dados de operação de clientes. Para fins do laboratório, consideramos uma sede com cerca de 60 colaboradores, técnicos de campo e visitantes.

## Equipes e serviços

- **Administrativo e Financeiro:** propostas, contratos, cobrança e ERP.
- **Engenharia e Campo:** projetos, relatórios de instalação e dados de monitoramento.
- **Servidores internos:** sistemas de gestão, arquivos e monitoramento.
- **Portal do Cliente:** site acessado da Internet, publicado na DMZ.
- **Gestão de TI:** administração de equipamentos e políticas de segurança.
- **Visitantes:** Wi-Fi para acesso externo, sem acesso aos sistemas internos.

## Problema que queremos resolver

1. Um visitante não deve conseguir acessar informações financeiras.
2. Um erro no portal publicado não deve dar acesso direto a servidores internos.
3. Um computador comprometido na Engenharia não deve alcançar livremente outros setores.
4. Só a equipe de gestão autorizada deve administrar equipamentos de rede.

## Objetivo

Montar uma rede que separe funções e sistemas, permita apenas comunicações necessárias e produza evidências claras de funcionamento.

> Todos os funcionários, sistemas, dados e incidentes deste projeto são fictícios.
