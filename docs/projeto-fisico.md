# Projeto físico — CT12

Revisão 1.0 — 03/12/2026.

## Planta e infraestrutura

Sala 201 do prédio CT12, UFES. A planta foi importada no Omada Design Hub, com rotas de infraestrutura compartilhadas para o cabeamento das estações. O dimensionamento considera 47 alunos e 1 professor, além do AP e servidor. Os pontos individuais e comprimentos devem ser confirmados em levantamento de campo.

![Planta do laboratório](imagens/planta-baixa.png)

[Relatório Omada completo](arquivos/Relatorio-Omada.pdf)

## Equipamentos e conectividade

| Equipamento | Quantidade | Função |
|---|---:|---|
| Omada SG3452XP (modelo simulado) | 1 | Switch principal 48 RJ45 PoE+ |
| Omada SG2210P | 1 | Switch complementar 8 RJ45 PoE+ |
| EAP787 (modelo simulado) | 1 | AP Wi-Fi 7 de teto |
| Dell PowerEdge T160 | 1 | Servidor local, tipo torre |
| NHS Premium PDV Senoidal Rack 1500 VA | 1 | NoBreak 3U |
| Rack 19 pol. 24U × 570 mm | 1 | Acomodação de equipamentos |

Os dois switches oferecem 56 portas RJ45 brutas; interligações e uplink consomem parte dessa capacidade. Os 48 pontos das estações e o ponto do AP devem ser conciliados com os 48 módulos e 48 portas de patch panel do edital. O modelo U7 Pro aparece como referência de preço alternativa ao EAP787; equivalência e integração devem ser verificadas antes da compra.

## Cobertura Wi-Fi

AP Wifi01, montado a 3 m. O relatório apresenta estimativas de cobertura, não uma medição em campo nem uma garantia de capacidade simultânea.

- [Cobertura 2,4 GHz](imagens/cobertura-24ghz.png)
- [Cobertura 5 GHz](imagens/cobertura-5ghz.png)
- [Cobertura 6 GHz](imagens/cobertura-6ghz.png)

## Rack

![Elevação frontal proposta](imagens/diagrama-rack.png)

[Diagrama em PDF](arquivos/Diagrama_Rack_CT12.pdf)

A elevação proposta ocupa 24U: switch principal 1U, patch panels 2U, guias 8U, painéis cegos 7U, bandejas 2U (uma para o switch complementar), régua 1U e NoBreak 3U. O oitavo painel cego permanece como reserva. O servidor torre fica fora do rack, em local protegido. Verificar profundidade útil, carga, ancoragem, ventilação, aterramento, autonomia e compatibilidade do NoBreak antes de instalação. Se a montagem em parede não suportar o peso, prever instalação apropriada do UPS fora do rack.

## Orçamento

[Planilha BOM completa](arquivos/BOM.xlsx) — R$ 56.669,25 de referência, 22 linhas de itens. O edital prevê 689 m de cabo Cat6; o BOM contempla três caixas de 305 m. Os 2 m exibidos no relatório Omada são apenas a estimativa linear do desenho, não a quantidade de compra.

Pendências: eletroduto de 50 mm (14 unidades) não orçado; atas/IDs e preços registrados a validar; dimensões da caixa de passagem e unidade do link de entrada a conferir. Core, distribuição, roteamento/firewall institucional e eventuais acessórios ópticos dependem de confirmação de infraestrutura existente. O relatório Omada antecede a inclusão do switch complementar, NoBreak e servidor no BOM.
