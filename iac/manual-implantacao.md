# Manual de implantação — Ubuntu Server

## 1. Pré-requisitos

Ubuntu Server, acesso administrativo autorizado, Docker Engine e Compose v2. Para instalação do Docker, seguir [documentação oficial Ubuntu](https://docs.docker.com/engine/install/ubuntu/). Confirmar versões e requisitos de memória e disco da imagem existente.

## 2. Recuperar a configuração real da AWS

Conectar à instância com a chave privada local (não publicar a chave). Na instância:

```bash
cd /opt/formio
ls -la
docker compose ps
docker compose images
docker compose config --services
docker compose config --images
```

Identificar o arquivo Compose efetivamente utilizado e copiá-lo para o computador por SCP, usando o usuário e endereço reais da instância. Exemplo de comando a adaptar:

```bash
scp -i ~/.ssh/SUA_CHAVE.pem ubuntu@IP_DA_EC2:/opt/formio/docker-compose.yml ./docker-compose-aws.yml
```

Se o nome do arquivo for diferente, ajustar o caminho. Revisar localmente o arquivo e substituir senhas, tokens, segredos e dados privados por variáveis de ambiente antes de publicar. Não executar `docker compose down -v` na AWS: isso pode apagar os dados.

## 3. Modelo de implantação de demonstração isolada

O `docker-compose.yml` deste pacote é um modelo não testado de reconstrução, não a configuração exportada da AWS. Verificar os nomes das variáveis com a imagem real e substituir o modelo pela configuração sanitizada da instância para reprodução idêntica. A publicação está restrita ao loopback por segurança; MongoDB não tem porta publicada. O modelo não implementa autenticação do MongoDB nem TLS e não deve ser exposto publicamente.

```bash
cd iac
cp .env.example .env
chmod 600 .env
# Preencher .env localmente com imagens confirmadas e segredos fortes.
docker compose config --quiet
docker compose pull
docker compose up -d
docker compose ps
curl -I http://127.0.0.1:3001
```

Para testar de outra máquina por túnel SSH autorizado:

```bash
ssh -L 3001:127.0.0.1:3001 usuario@IP_DO_SERVIDOR
```

Abrir `http://localhost:3001` no navegador do computador de teste.

## 4. Implantação local de produção

Configurar o endereço institucional do servidor e o DNS autorizado. Implantar Nginx com certificado TLS confiável, expor somente HTTPS e permitir SSH apenas da gerência. Configurar autenticação do MongoDB com credenciais próprias, firewall compatível com as regras Docker, volumes, backups e política de atualização. Validar acesso IPv4 e IPv6 e a matriz de segurança antes de liberar o serviço. Essas etapas não foram executadas neste pacote.

## 5. Persistência e operação

```bash
docker compose ps
docker compose logs --tail=100 formio
docker compose stop
docker compose start
```

Em ambiente de teste, confirmar que os registros persistem após reinicialização. Realizar backup consistente do MongoDB e validar restauração em instância separada. Não remover volumes em produção.
