# Deployment da Evolution API na sua VPS

Este pacote contém tudo o que você necessita para instalar a stack completa da Evolution Foundation (API, Manager/Frontend, Banco Postgres e Redis Cache) usando orquestração via Docker.

## Pré-requisitos na sua VPS

Sua máquina VPS precisa do Docker e Docker Compose instalados.
Se a sua máquina for Ubuntu/Debian, e você ainda não instalou o Docker, execute estes comandos dentro dela:

```bash
# 1. Atualize o sistema e instale as dependências
sudo apt update && sudo apt upgrade -y
sudo apt install curl apt-transport-https ca-certificates software-properties-common -y

# 2. Baixe e instale o Docker oficial
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh

# 3. Adicione seu usuário ao grupo do Docker para não precisar de sudo
sudo usermod -aG docker $USER

# 4. Instale o Docker Compose Plugin
sudo apt-get install docker-compose-plugin -y
```
*(Após o passo 3, pode ser necessário sair e entrar novamente na VPS para que o grupo seja recarregado)*

## Como usar este pacote

### Passo 1: Enviar os arquivos para a VPS
Copie todos os arquivos da raiz deste projeto (incluindo o `.env` oculto) para uma pasta na sua VPS (ex: `/root/meu-crm`) através de SFTP/SCP.
Se utilizar o terminal na sua máquina local, o comando SCP se parecerá com isso:
```bash
scp -r ./* root@MEU_IP_DA_VPS:/root/meu-crm/
```

### Passo 2: Inicializar os Microserviços
Uma vez enviada a pasta, entre no terminal da sua VPS e navegue até ela:
```bash
cd /root/meu-crm
```

Execute o docker compose em background:
```bash
docker compose up -d
```
O Docker irá baixar as imagens (`postgres`, `redis`, `evolution-api` e `evolution-manager`) e subir as instâncias.
Você pode verificar se tudo levantou adequadamente com:
```bash
docker ps
```

### Passo 3: Utilizando o Sistema
- Após todos os containers estarem online, o painel amigável de Manager ficará acessível no seu navegador via: **`http://<IP_DA_SUA_VPS>:3000`**
- A base da API nativa estará sendo exposta na porta **`http://<IP_DA_SUA_VPS>:8080`**.

> [!IMPORTANT]
> **Autenticação:** O sistema vem protegido por padrão. A chave mestra pré-configurada neste `.env` para criar as instâncias e manipular a API é: `EVO_MASTER_KEY_2026_GENERATE_YOURS`
> Acesse o Manager (na porta 3000), e adicione esta Key Global. É altamente recomendável que você acesse o arquivo `.env` na VPS e modifique esta senha por segurança depois do primeiro teste.

### Próximos Passos (Domínios Customizados - Opcional)
Se você for colocar isso em produção, não é elegante usar o IP. A recomendação da comunidade da EvolutionAPI é utilizar um proxy reverso para gerar certificados SSL gratuitos via Let's Encrypt.
Geralmente, sobe-se um contêiner separado rodando **Nginx Proxy Manager (NPM)** ou **Traefik**, vinculando um domínio para a Manager (ex: `painel.seudominio.com`) apontando para porta 3000 e outro para a API (ex: `api.seudominio.com`) apontando para a porta 8080.

Se precisar de ajuda para configurar os SSL/Domínios futuramente, é só avisar!
