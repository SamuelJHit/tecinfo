# 🚀 Guia de Deploy em Produção — TecInfo

Este guia orienta o processo de deploy e hospedagem segura das três aplicações contidas na pasta `tecinfo` (**galery**, **contributions-portal** e **contributions-analysis**) utilizando Docker, Docker Compose e o proxy reverso Caddy em uma VPS (Virtual Private Server).

---

## 📌 Pré-Requisitos Recomendados para a VPS
* **Sistema Operacional**: Ubuntu Server 22.04 LTS ou superior.
* **Hardware Mínimo**: 2 vCPUs, 2 GB a 4 GB de RAM (Next.js consome cerca de 1.5GB durante o processo de compilação da build standalone).
* **Domínio**: Um nome de domínio configurado e apontado para o IP público da VPS (ex: `tecinfo.seudominio.com`).

---

## 🛠️ Passo 1: Preparar a VPS Ubuntu

Após acessar a sua VPS via SSH, execute os seguintes passos de preparação.

### 1.1. Atualizar o sistema operacional
```bash
sudo apt update && sudo apt upgrade -y
```

### 1.2. Instalar o Docker e o Docker Compose
Instale o motor do Docker oficial:
```bash
# Instalar pacotes pré-requisitos
sudo apt install -y ca-certificates curl gnupg lsb-release

# Adicionar chave oficial do Docker
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

# Configurar o repositório
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Instalar Docker
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

### 1.3. Ajustar o Firewall (UFW) para Segurança Máxima
Garantir que os bancos de dados fiquem inacessíveis para o mundo exterior. Apenas as portas de tráfego web (`80`, `443`) e administração (`22` - SSH) devem ser abertas:
```bash
# Permitir conexões SSH
sudo ufw allow 22/tcp

# Permitir conexões HTTP e HTTPS públicas
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp

# Habilitar o firewall
sudo ufw enable
```

---

## 📂 Passo 2: Clonar o Projeto e Configurar Variáveis de Ambiente

### 2.1. Clonar o Repositório na VPS
Navegue até a pasta de sua preferência (ex: `/var/www`) e clone seu repositório:
```bash
cd /var/www
git clone https://github.com/SeuUsuario/tecinfo.git
cd tecinfo
```

### 2.2. Configurar o Arquivo `.env` de Produção
Copie o modelo de variáveis de ambiente criado e edite com segredos fortes:
```bash
cp .env.production.example .env
nano .env
```
No arquivo `.env`, altere o seguinte:
* `DB_PASSWORD`: Digite uma senha robusta para o PostgreSQL.
* `RABBITMQ_DEFAULT_PASS`: Digite uma senha segura para o mensageiro RabbitMQ.
* `JWT_SECRET`: Digite um segredo JWT complexo para assinatura de tokens.
* `SMTP_PASS`: Insira a senha de aplicativo gerada no seu provedor de e-mail (Gmail).
* `NEXT_PUBLIC_API_URL`: Substitua `https://seu-dominio.com` pelo seu domínio real.
  * **Atenção**: É fundamental que a URL aponte para o domínio de produção com HTTPS, pois as requisições de API no Next.js são estáticas ou carregadas do lado do cliente.

---

## 🌐 Passo 3: Configurar o Proxy Reverso (Caddyfile)

Abra o arquivo `Caddyfile` na raiz do projeto:
```bash
nano Caddyfile
```
Substitua `seu-dominio.com` pelo seu domínio real configurado (ex: `tecinfo.seudominio.com`).
O Caddy irá, por conta própria, solicitar, configurar e renovar o certificado HTTPS SSL de forma gratuita junto ao Let's Encrypt!

---

## 🚀 Passo 4: Realizar o Deploy com Docker Compose

Com todas as configurações salvas, execute o build e a inicialização de todos os containers em segundo plano:

```bash
# Executa a compilação e sobe os serviços
docker compose --env-file .env up -d --build
```

### O que o Docker Compose fará de forma automatizada:
1. Iniciará o banco relacional **PostgreSQL** (sem expor portas públicas).
2. Iniciará o **MongoDB** (sem expor portas públicas).
3. O container utilitário `mongo-init` aguardará o MongoDB e configurará o **Replica Set (`rs0`)**, necessário para que as transações do Prisma ORM funcionem corretamente no front-end.
4. Iniciará o **RabbitMQ** para mensageria da galeria.
5. Fará o build do microserviço Go **`galery`** e o colocará na porta interna `8081`.
6. Fará o build da API Go **`contributions-analysis`**, injetando as variáveis do banco e SMTP, e a colocará na porta interna `8080`.
7. Compilará o frontend Next.js **`contributions-portal`**, gerando o cliente Prisma e exportando em modo `standalone` otimizado na porta interna `3000`.
8. Subirá o **Caddy Web Server**, que atuará como a porta de entrada única da VPS (portas `80` e `443`), roteando o tráfego da Web de forma transparente e segura.

---

## 🔍 Passo 5: Verificar se Tudo Está Funcionando

### 5.1. Verificar se os containers estão rodando
```bash
docker compose ps
```
Todos os containers devem exibir a coluna `State` como `Up` (o `mongo-init` pode aparecer como `Exit 0` após concluir a tarefa, o que é esperado).

### 5.2. Monitorar os logs em tempo real
Se precisar debugar alguma aplicação específica ou acompanhar o status:
```bash
# Ver logs de todo o compose
docker compose logs -f

# Ver logs de um container específico (ex: api)
docker compose logs -f contributions-analysis
```

---

## 🧹 Passo 6: Manutenção e Comandos Úteis

### Reiniciar o ambiente de forma limpa
```bash
docker compose down
docker compose --env-file .env up -d
```

### Limpar cache e containers órfãos
Se fizer alterações no código fonte e desejar rebuildar:
```bash
docker compose down
docker system prune -f
docker compose --env-file .env up -d --build
```

### Visualizar consumo de CPU/Memória na VPS
```bash
docker stats
```

### Backup do Banco de Dados PostgreSQL (Produção)
```bash
# Realiza o dump do banco de dados para um arquivo local na VPS
docker exec -t contributions-analysis-db pg_dumpall -U postgres_prod > backup_banco.sql
```
---
