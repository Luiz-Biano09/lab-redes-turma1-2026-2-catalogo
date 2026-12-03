# FormuLink — Projeto de Redes do Laboratório CT12

**Responsável técnico:** Luiz Biano (identificação acadêmica a confirmar)  
**Disciplina:** Laboratório de Redes — DCOMP/UFS — 2026.2  
**Cliente:** Laboratório de Informática, sala 201, prédio CT12 — UFES  
**Revisão:** 03/12/2026 — v1.0

## Contexto e problema de negócio

O projeto propõe adequar a infraestrutura de conectividade do laboratório CT12 e disponibilizar uma plataforma de formulários digitais na rede interna. O laboratório dispõe de 47 posições de alunos e uma de professor consideradas no dimensionamento. A solução busca reduzir a dependência de serviços externos e facilitar o registro, a organização e a consulta de informações institucionais.

## Objetivos

- Projetar a infraestrutura cabeada e sem fio do laboratório.
- Segmentar usuários, gerência e servidores, com endereçamento IPv4 e IPv6.
- Propor hospedagem local do Form.io com Docker Compose e MongoDB.
- Apresentar uma prova de conceito na AWS, um orçamento referencial e procedimentos de implantação e testes.

## Escopo

Inclui projeto físico, lógico, orçamento, segurança proposta, arquitetura da aplicação e demonstração em nuvem. Não inclui execução de obras, compra de equipamentos, certificação real do cabeamento ou implantação física na UFES. A infraestrutura institucional de core, distribuição e borda é uma premissa a confirmar; não está integralmente orçada.

## Solução proposta

A rede utiliza arquitetura hierárquica em três camadas. Os computadores e o acesso Wi-Fi utilizam uma rede de usuários separada da administração e do servidor. O serviço local utiliza Ubuntu, Docker, Form.io e MongoDB, com proxy reverso HTTPS e isolamento de redes previstos para produção. A demonstração AWS é uma prova de conceito independente, informada como operacional pelo responsável.

**Benefícios esperados:** controle local dos dados, facilidade de gerenciamento, expansão da rede, redução de exposição dos serviços internos e acesso por navegador.

## Documentação e entregáveis

| Documento | Acesso |
|---|---|
| Manual executivo | [FormuLink.md](FormuLink.md) |
| Projeto físico e orçamento | [Projeto físico](docs/projeto-fisico.md) |
| Projeto lógico | [Projeto lógico](docs/projeto-logico.md) |
| Endereçamento | [Plano IP](docs/enderecamento-ip.md) |
| Segurança | [Matriz e diagrama](docs/matriz-seguranca.md) |
| Serviço | [Arquitetura Form.io](docs/arquitetura-formio.md) |
| Implantação | [Manual Ubuntu](iac/manual-implantacao.md) |
| Testes | [Procedimentos](iac/testes.md) |
| Catálogo e vídeo | [Landing page](landing-page/README.md) |

Orçamento referencial: **R$ 56.669,25**, parcial e sujeito à confirmação das atas, especificações e itens faltantes. Veja [BOM](docs/arquivos/BOM.xlsx).

## Situação e pendências

Os diagramas e o orçamento foram elaborados. A demonstração AWS está em execução segundo o responsável. ACLs, HTTPS de produção, validação do NAT/IPv6, testes finais, confirmação de atas, eletroduto de 50 mm, compatibilidade mecânica do rack e vídeo permanecem pendentes. O arquivo de automação definitivo deve ser extraído da instância AWS; não se deve publicar segredos.

## Referências

- [Modelo oficial do catálogo da turma 2](https://github.com/DCOMP-UFS/lab-redes-turma2-2026-2-catalogo)
- Projeto de Redes da Turma 2026.2, orientações da disciplina.
- Seleção Pública 011/2025 — FEST/UFES, seção 2.17 e prancha de lógica do CT12.
- [Form.io](https://github.com/formio/formio) · [Docker Compose](https://docs.docker.com/compose/)
