# Plano de endereçamento IPv4 e IPv6

Revisão 1.0 — 03/12/2026. Prefixos IPv6 2001:db8::/32 são de documentação; em produção usar prefixos institucionais ou ULA apropriados.

| VLAN | Nome | IPv4 | Gateway IPv4 | IPv6 | Gateway IPv6 |
|---|---|---|---|---|---|
| 10 | Gerência | 192.168.10.0/27 | 192.168.10.1 | 2001:db8:10::/64 | 2001:db8:10::1 |
| 20 | Clientes | 192.168.20.0/25 | 192.168.20.1 | 2001:db8:20::/64 | 2001:db8:20::1 |
| 30 | Servidores | 192.168.30.0/28 | 192.168.30.1 | 2001:db8:30::/64 | 2001:db8:30::1 |
| 99 | Nativa | — | — | — | — |
| 110 | Bridge frontend (simulação) | 172.20.10.0/24 | 172.20.10.1 | — | — |
| 120 | Bridge backend (simulação) | 172.20.20.0/24 | — | — | — |

| Equipamento/interface | IPv4 | IPv6 |
|---|---|---|
| RT-BORDA Gi0/0 | 10.0.0.1/30 | 2001:db8:100:1::1/64 |
| SW-CORE Gi0/1 | 10.0.0.2/30 | 2001:db8:100:1::2/64 |
| SW-CORE Gi0/2 | 10.0.0.5/30 | 2001:db8:100:2::1/64 |
| SW-DISTRO Gi0/1 | 10.0.0.6/30 | 2001:db8:100:2::2/64 |
| SW-ACESSO-01 VLAN10 | 192.168.10.2/27 | Não atribuído |
| SW-ACESSO-02 VLAN10 | 192.168.10.3/27 | Não atribuído |
| SW-SERVIDORES VLAN10 | 192.168.10.4/27 | Não atribuído |
| PC-ADMIN | 192.168.10.10/27 | 2001:db8:10::10/64 |
| PC-CLIENT / Notebook | DHCP | SLAAC |
| HOST-DOCKER externo | 192.168.30.10/28 | 2001:db8:30::10/64 (proposto; integração pendente) |
| HOST-DOCKER interno | 172.20.10.1/24 | — |
| CT-NGINX | 172.20.10.2/24 | — |
| CT-FORMIO frontend/backend | 172.20.10.3/24 / 172.20.20.2/24 | — |
| CT-MONGODB | 172.20.20.3/24 | — |

DHCP no SW-DISTRO: 192.168.20.11–126; máscara 255.255.255.128; gateway 192.168.20.1. DNS externo não definido. Os gateways das três VLANs são SVIs do SW-DISTRO. Rotas estáticas ligam distribuição, core e borda. O plano interno Docker é representativo e não corresponde necessariamente aos IPs reais da AWS.
