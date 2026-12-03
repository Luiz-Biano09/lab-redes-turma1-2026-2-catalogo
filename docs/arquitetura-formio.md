# Arquitetura do serviço Form.io

Revisão 1.0 — 03/12/2026.

## Demonstração existente

Instância AWS EC2 com Ubuntu, Docker Compose, Form.io e MongoDB. Conforme histórico de implantação, a aplicação foi publicada na porta TCP 3001, com banco interno TCP 27017 e volume persistente. A tag usada foi `formio/formio:rc`; a versão efetiva deve ser confirmada pela imagem em execução. O responsável informa que a instância continua rodando. HTTPS, Nginx e separação das redes não estão comprovados na AWS.

## Produção local proposta

Servidor Dell PowerEdge T160, Ubuntu Server, Docker Compose, Nginx, Form.io e MongoDB. O cliente acessa HTTPS; o proxy encaminha à aplicação; a aplicação consulta o banco isolado. O banco não tem porta publicada no host. Prever autenticação, backups, controle de acesso, atualização, monitoramento e testes de recuperação.

```mermaid
flowchart LR
  C[Cliente] -->|HTTPS 443| N[Nginx]
  subgraph Frontend
    N -->|TCP 3001| F[Form.io]
  end
  subgraph Backend privada
    F -->|TCP 27017| M[MongoDB]
    M --> V[(Volume persistente)]
  end
```

O endereço do host na rede institucional é 192.168.30.10. Redes propostas: frontend 172.20.10.0/24 e backend 172.20.20.0/24. Os nomes de serviço do Compose devem ser preferidos a IPs fixos para comunicação interna. A implementação do TLS, autenticação do banco e política de firewall será validada antes de produção.

[Manual de implantação](../iac/manual-implantacao.md) · [Testes](../iac/testes.md)
