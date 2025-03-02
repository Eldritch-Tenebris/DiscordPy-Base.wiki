# Início Rápido

Este guia vai ajudá-lo a ter o bot funcionando em minutos.

## Pré-requisitos

* Python 3.8 ou superior
* MongoDB (local ou na nuvem)
* Token de bot do Discord

## Instalação em 4 Passos

### 1. Clone o repositório e instale dependências
```bash
git clone https://github.com/seu-usuario/discord-bot-project.git
cd discord-bot-project
pip install -r requirements.txt
```

### 2. Configure o arquivo .env
```
DISCORD_TOKEN=seu_token_aqui
MONGO_URL=mongodb://localhost:27017
DB_NAME=discord_bot
```

### 3. Execute o bot
```bash
python src/main.py
```

### 4. Convide o bot para seu servidor
1. Vá para o Portal de Desenvolvedores Discord
2. Selecione sua aplicação e vá em "OAuth2" > "URL Generator"
3. Marque os escopos "bot" e "applications.commands"
4. Marque as permissões necessárias
5. Use a URL gerada para convidar o bot

### Verificando a instalação
Após convidar o bot para seu servidor, teste usando o comando:
```bash
/ping
```
Se o bot responder com sua latência, a instalação foi bem-sucedida!

---

**Instalação e Configuração (Installation-and-Configuration.md)**

# Instalação e Configuração

Este guia fornece instruções detalhadas para instalar e configurar o bot Discord com MongoDB.

## Requisitos

* Python 3.8 ou superior
* MongoDB (local ou na nuvem)
* Token de bot do Discord
* Permissões adequadas no servidor Discord