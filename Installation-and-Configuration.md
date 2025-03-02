# Instalação e Configuração

Este guia fornece instruções detalhadas para instalar e configurar o bot Discord com MongoDB.

## Requisitos

* Python 3.8 ou superior
* MongoDB (local ou na nuvem)
* Token de bot do Discord
* Permissões adequadas no servidor Discord

## Instalação

### 1. Clone o Repositório
```bash
git clone https://github.com/seu-usuario/discord-bot-project.git
cd discord-bot-project
```

### 2. Ambiente Virtual (Recomendado)
```bash
# Windows
python -m venv venv
venv\Scripts\activate

# Linux/macOS
python3 -m venv venv
source venv/bin/activate
```

### 3. Instale as Dependências
```bash
pip install -r requirements.txt
```

### 4. Configuração do MongoDB
Para usar MongoDB localmente:
```
MONGO_URL=mongodb://localhost:27017
DB_NAME=discord_bot
```

Para MongoDB Atlas:
```
MONGO_URL=mongodb+srv://usuario:senha@cluster.mongodb.net/
DB_NAME=discord_bot
```

### Executando o Bot
```bash
python src/main.py
```