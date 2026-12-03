# Roteiro de testes e evidências

Resultados não devem ser marcados como aprovados sem execução.

## Rede simulada

| Teste | Comando/ação | Esperado | Situação |
|---|---|---|---|
| DHCP cliente | Desktop > IP Configuration | 192.168.20.11–126 | Observado anteriormente |
| Gateway cliente | ping 192.168.20.1 | Resposta antes de restrições aplicáveis | Pendente |
| Roteamento | show ip route / show ipv6 route | Rotas previstas | Pendente de revisão final |
| VLANs/trunks | show vlan brief / show interfaces trunk | VLANs e portas previstas | Pendente de revisão final |
| NAT | show ip nat translations | Tradução TCP 443 para 172.20.10.2 | Pendente |
| HTTPS | Navegador: https://192.168.30.10 | Página HTTPS simulada | Pendente |
| Isolamento Docker | ping entre pares das bridges | Pares locais comunicam; Nginx não alcança MongoDB diretamente | Pendente |
| ACL | show access-lists / show ipv6 access-list | Regras presentes e testes permitidos/bloqueados | Não implantado |

## Serviço real (AWS ou ambiente de teste)

```bash
cd /opt/formio
docker compose ps
docker compose logs --tail=50
curl -I http://127.0.0.1:3001
```

O último comando deve retornar uma resposta HTTP, cujo código depende da aplicação. Verificar o endereço e protocolo real da demonstração antes de acessar externamente.

| Teste | Procedimento | Situação |
|---|---|---|
| Login | Entrar com conta de demonstração | Pendente de evidência |
| Formulário | Criar formulário fictício com perfil autorizado | Pendente |
| Submissão | Enviar registro fictício com perfil de cliente | Pendente |
| Consulta | Verificar registro armazenado com perfil autorizado | Pendente |
| Permissões | Confirmar que cliente não acessa administração | Pendente |
| Persistência | Reiniciar apenas ambiente de teste e consultar registro | Pendente |
| Banco isolado | Conferir portas publicadas e regras de acesso | Pendente |

Registrar data, ambiente, resultado e captura sem credenciais ou dados pessoais. Não reiniciar a instância de demonstração sem autorização.
