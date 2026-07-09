import discord
from discord.ext import commands
import json

with open("config.json", "r") as f:
    config = json.load(f)

with open("products.json", "r") as f:
    products = json.load(f)

intents = discord.Intents.all()
bot = commands.Bot(command_prefix="!", intents=intents)


@bot.event
async def on_ready():
    print(f"✅ Connecté en tant que {bot.user}")


@bot.command()
async def shop(ctx):
    message = "🛒 **Boutique**\n\n"

    for item in products:
        message += f"📦 {item['name']} - {item['price']}€\n"

    await ctx.send(message)


@bot.command()
async def buy(ctx, product_name):
    for item in products:
        if item["name"].lower() == product_name.lower():

            await ctx.send(
                f"✅ Tu as choisi **{item['name']}** pour **{item['price']}€**.\n"
                "Contacte un administrateur pour finaliser l'achat."
            )
            return

    await ctx.send("❌ Produit introuvable.")


bot.run(config["token"])
