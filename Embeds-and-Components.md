# Embeds e Componentes

Este guia mostra como criar embeds e componentes interativos (botões, selects).

## Criando Embeds
```python
from src.base import create_embed

embed = create_embed(
    title="Título do Embed",
    description="Esta é a descrição do embed.",
    color=discord.Color.blue()
)
await interaction.response.send_message(embed=embed)
```