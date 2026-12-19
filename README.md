# -FikriTeleBlastBot
Telegram Bot Fikri TeleBlast - Bot Telegram otomatis.

import os
from telegram import Update
from telegram.ext import (
    Application,
    CommandHandler,
    ContextTypes
)

TOKEN = os.getenv("BOT_TOKEN")

async def start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await update.message.reply_text(
        "Halo! Bot berhasil aktif. Selamat datang!"
    )

def main():
    app = Application.builder().token(TOKEN).build()

    app.add_handler(CommandHandler("start", start))

    print("BOT TELEGRAM AKTIF!")
    app.run_polling()

if __name__ == "__main__":
    main()
