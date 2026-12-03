# Matriz de fluxo de tráfego e regras de firewall

Revisão 1.0 — 03/12/2026. Política proposta, não integralmente aplicada ou testada.

| Origem | Destino | Protocolo | Porta destino | Ação |
|---|---|---|---|---|
| Gerência VLAN 10 | Ativos de rede e host | TCP/SSH | 22 | Permitir |
| Gerência VLAN 10 | Host Docker | TCP/HTTPS | 443 | Permitir |
| Clientes VLAN 20 | Host Docker | TCP/HTTPS | 443 | Permitir |
| Clientes | Serviço DHCP SW-DISTRO | UDP | 67 (origem 68) | Permitir |
| DHCP SW-DISTRO | Clientes | UDP | 68 (origem 67) | Permitir |
| Gerência | Ativos de rede | ICMP/ICMPv6 | — | Permitir diagnóstico |
| Dispositivos IPv6 | Rede local | ICMPv6 | — | Permitir mensagens essenciais de descoberta, RA e erros |
| Clientes | Gerência e enlaces de infraestrutura | IP | Todas | Bloquear |
| Clientes | Host Docker SSH e portas não autorizadas | TCP/IP | 22 e demais | Bloquear |
| Rede institucional | Redes Docker diretamente | IP | Todas | Bloquear |
| Host / publicação HTTPS | Nginx | TCP | 443 | Permitir |
| Nginx | Form.io | TCP | 3001 | Permitir |
| Form.io | MongoDB | TCP | 27017 | Permitir |
| Nginx | MongoDB diretamente | IP | Todas | Bloquear |
| Internet | Rede institucional | IP | Todas | Bloquear novas conexões |
| Fluxos autorizados | Origem da conexão | Conforme sessão | — | Permitir retorno |
| Demais fluxos entre zonas | Destinos não autorizados | IP | Todas | Bloquear |

A política se aplica a IPv4/IPv6 quando disponíveis; o serviço IPv6 está pendente. ACLs de switch são filtros sem estado e precisam de regras explícitas de retorno quando aplicável; o firewall do host pode controlar estado de conexão. A política não implica bloqueio de tráfego dentro de uma mesma VLAN sem medidas adicionais. DNS, atualizações e outros acessos externos exigem regras específicas quando definidos.

## Diagrama de segurança

```mermaid
flowchart TD
  G[Gerência VLAN 10] -->|SSH e HTTPS| A[SW-DISTRO - ACLs propostas]
  U[Clientes VLAN 20] -->|HTTPS| A
  U -.->|Bloquear| G
  A --> H[Host Ubuntu - firewall e NAT]
  H -->|443| N[Nginx / frontend]
  N -->|3001| F[Form.io / duas redes]
  F -->|27017| M[MongoDB / backend privada]
  N -.->|Bloquear| M
  U -.->|Bloquear acesso direto| M
```

## Pontos de aplicação

SW-DISTRO: ACLs entre VLANs; RT-BORDA: perímetro institucional; Ubuntu: firewall e publicação de portas; Docker: isolamento das bridges; Nginx: TLS; aplicação: perfis e permissões; MongoDB: autenticação e armazenamento privado. Não há firewall físico dedicado no BOM. A AWS exige configuração própria de Security Group e não é equivalente à rede local.
