# DobroStart — бот благотворительного фонда

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![aiogram](https://img.shields.io/badge/aiogram_3-26A5E4?logo=telegram&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white)

Telegram-бот для благотворительного фонда: регистрирует волонтёров и жертвователей и принимает пожертвования через Telegram Payments. Сделан на хакатоне **/startDobro 2023** (3 место).

## Возможности

- регистрация пользователя по шагам (FSM): ФИО, телефон, email, согласие на обработку персональных данных;
- пожертвование на выбранную сумму через встроенные платежи Telegram (`send_invoice`, `pre_checkout_query`);
- анкета в виде Telegram Web App ([startDobro_Bot.io](https://github.com/DoctorSB/startDobro_Bot.io));
- админ-фильтр и рассылка сообщений администраторам.

## Стек

Python, aiogram 3, Redis (хранилище FSM, опционально), Docker / docker-compose, nginx для Web App.

## Структура

```
bot.py            # точка входа
tgbot/
├── handlers/     # обработчики для пользователей и админов
├── keyboards/    # reply- и inline-клавиатуры
├── models/       # состояния FSM
├── filters/      # фильтры (админ, callback-фабрики)
└── middlewares/  # конфиг и БД
web/              # страница анкеты для Web App
```

## Запуск

```sh
git clone https://github.com/DoctorSB/DobroStart_Telegram_Bot
cd DobroStart_Telegram_Bot
python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt
```

Создайте `.env`:

```env
BOT_TOKEN=<токен от @BotFather>
ADMINS=<id администраторов через запятую>
USE_REDIS=False
PAYMENTS_TOKEN=<платёжный токен из @BotFather>
```

```sh
python3 bot.py
# или
docker compose up -d --build
```
