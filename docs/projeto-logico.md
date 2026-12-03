# Projeto lógico — CT12

Revisão 1.0 — 03/12/2026.

[Arquivo Cisco Packet Tracer](arquivos/Topologia.pkt) · [Plano de endereçamento](enderecamento-ip.md) · [Segurança](matriz-seguranca.md)

## Topologia hierárquica

```mermaid
flowchart TD
  Internet[Internet - representação] -.-> B[RT-BORDA]
  B --> C[SW-CORE]
  C --> D[SW-DISTRO]
  D --> A1[SW-ACESSO-01]
  D --> A2[SW-ACESSO-02]
  D --> S[SW-SERVIDORES]
  A1 --> ADM[PC-ADMIN / VLAN 10]
  A2 --> PC[PC-CLIENT / VLAN 20]
  A2 --> AP[WIFI01 / VLAN 20]
  AP -.-> NB[NOTEBOOK]
  S --> H[HOST-DOCKER / VLAN 30]
  H --> F[Bridge frontend]
  F --> N[Nginx]
  F --> APP[Form.io]
  APP --> BK[Bridge backend]
  BK --> DB[MongoDB]
```

Core agrega os enlaces; distribuição realiza roteamento entre VLANs e DHCP; acesso conecta as estações, AP e servidor. Trunks utilizam VLAN nativa 99. As VLANs 110 e 120 e o roteador HOST-DOCKER representam funções virtuais de um único host físico. Não são equipamentos adicionais de compra.

O AP usa WPA2-PSK na simulação. A senha não deve ser publicada como credencial de produção. O acesso ao serviço é projetado para HTTPS no endereço 192.168.30.10, encaminhado por NAT ao Nginx simulado. O Packet Tracer não executa containers reais.

## Evidências e limitações

O arquivo PKT foi produzido no Packet Tracer. DHCP foi observado funcionando durante a montagem. Os testes finais de conectividade, NAT e HTTPS, ACLs, gerenciamento SSH e integração IPv6 do serviço ainda precisam ser realizados. A nuvem de Internet é representativa. A captura final deve ser exportada do arquivo PKT e adicionada a este documento quando disponível; o diagrama Mermaid acima descreve a arquitetura planejada, não é uma captura de teste.
