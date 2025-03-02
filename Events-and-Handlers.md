# Eventos e Handlers

O bot usa eventos para responder a ações no Discord, como mensagens e reações.

## Criando um Handler de Mensagem
```python
class MessageEventHandler:
    def __init__(self, bot):
        self.bot = bot

    async def on_message(self, message):
        if message.author.bot:
            return
        print(f"Mensagem recebida: {message.content}")
```