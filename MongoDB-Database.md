# Sistema de Banco de Dados MongoDB

O bot utiliza MongoDB para armazenar informações como:

- Configurações de servidores
- Dados de membros e XP
- Comandos personalizados

## Conexão com MongoDB
```python
from src.utils.database import db_manager

guild = db_manager.get_guild(guild_id)
```

## Estrutura do Banco de Dados
| Coleção | Descrição |
|---------|-----------|
| guilds | Configurações de servidores |
| users | Dados globais de usuários |
| members | Dados de membros por servidor |