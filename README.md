import telebot
from telebot import types
import requests

# Вставьте сюда токен от @BotFather
BOT_TOKEN = "ВАШ_ТОКЕН_ОТ_BOTFATHER"
# Опционально: вставьте ваш Telegram ID (узнать можно у @userinfobot),
# чтобы ботом могли пользоваться ТОЛЬКО вы. Если оставить None — доступен всем, кто знает юзернейм.
ALLOWED_USER_ID = None

bot = telebot.TeleBot(BOT_TOKEN)

# Хранилище текущего драфта для каждого пользователя
user_drafts = {}

# Ключевые контр-предметы под конкретных героев врага
SITUATIONAL_ITEMS = {
    "Phantom Assassin": ["Monkey King Bar (против уклонения)", "Silver Edge (отключает пассивку)"],
    "Bristleback": ["Silver Edge (отключает пассивку)", "Spirit Vessel (режет реген)", "Diffusal Blade"],
    "Huskar": ["Spirit Vessel (режет лечение)", "Eye of Skadi", "Silver Edge", "Halberd"],
    "Necrophos": ["Nullifier (снимает Ghost Shroud)", "Spirit Vessel", "Black King Bar"],
    "Storm Spirit": ["Orchid / Bloodthorn", "Scythe of Vyse (Хекс)", "Black King Bar"],
    "Anti-Mage": ["Orchid / Bloodthorn", "Scythe of Vyse", "Abyssal Blade"],
    "Morphling": ["Spirit Vessel", "Eye of Skadi", "Orchid / Scythe of Vyse"],
    "Medusa": ["Diffusal Blade / Disperser (выжигает ману)", "Crimson Guard", "Halberd"],
    "Phantom Lancer": ["Mjollnir", "Battle Fury", "Radiance", "Crimson Guard", "Shiva's Guard"],
    "Pudge": ["Spirit Vessel", "Linken's Sphere / Lotus Orb (против ульты)", "Force Staff"],
    "Axe": ["Eul's Scepter (поднять Акса в агр)", "Status Resistance (Sange & Yasha)", "Silver Edge"],
    "Tinker": ["Black King Bar", "Blink Dagger + Хекс/Абиссал", "Nullifier"],
    "Lifestealer": ["Force Staff / Pike (кайтить в Rage)", "Ghost Scepter", "Eye of Skadi"],
    "Slark": ["Bloodthorn / Хекс", "Force Staff (выпрыгивать из Pounce)", "Ghost Scepter"],
}

# База героев из OpenDota API (загружается при старте)
HEROES_BY_NAME = {}
HEROES_BY_ID = {}

def load_heroes():
    try:
        resp = requests.get("https://api.opendota.com/api/heroStats", timeout=10)
        if resp.status_code == 200:
            for h in resp.json():
                name = h["localized_name"]
                HEROES_BY_NAME[name.lower()] = h
                HEROES_BY_ID[h["id"]] = h
            print(f"Загружено героев из OpenDota: {len(HEROES_BY_ID)}")
    except Exception as e:
        print(f"Ошибка загрузки OpenDota: {e}")

load_heroes()

def get_draft(user_id):
    if user_id not in user_drafts:
        user_drafts[user_id] = {"allies": [], "enemies": [], "role": "Carry (Pos 1)"}
    return user_drafts[user_id]

def find_hero(query):
    q = query.strip().lower()
    if q in HEROES_BY_NAME:
        return HEROES_BY_NAME[q]
    for low_name, hero in HEROES_BY_NAME.items():
        if q in low_name:
            return hero
    return None

def main_keyboard( web_app_url=None ):
    kb = types.ReplyKeyboardMarkup(resize_keyboard=True)
    kb.row("📊 Рекомендация и Сборка", "📋 Текущий драфт")
    kb.row("🎯 Сменить позицию", "🗑 Очистить драфт")
    return kb

@bot.message_handler(commands=["start", "help"])
def send_welcome(message):
    if ALLOWED_USER_ID and message.from_user.id != ALLOWED_USER_ID:
        return
    get_draft(message.from_user.id)
    text = (
        "⚔️ *Личный Dota 2 Draft & Item Assistant*\n\n"
        "Как вносить героев:\n"
        "• `+ Axe` или `свой Axe` — добавить героя в свою команду\n"
        "• `- Huskar` или `враг Huskar` — добавить героя врагу\n"
        "(можно вводить часть имени на английском, например `- pa` или `- storm`)\n\n"
        "Нажмите *«📊 Рекомендация и Сборка»*, чтобы получить лучших контрпиков по статистике матчей и предметы под пик врага."
    )
    bot.send_message(message.chat.id, text, parse_mode="Markdown", reply_markup=main_keyboard())

@bot.message_handler(func=lambda m: m.text == "🗑 Очистить драфт")
def clear_draft(message):
    user_drafts[message.from_user.id] = {"allies": [], "enemies": [], "role": "Carry (Pos 1)"}
    bot.send_message(message.chat.id, "✅ Драфт полностью очищен. Готов к новой игре!")

@bot.message_handler(func=lambda m: m.text == "📋 Текущий драфт")
def show_draft(message):
    d = get_draft(message.from_user.id)
    allies = ", ".join([h["localized_name"] for h in d["allies"]]) or "пусто"
    enemies = ", ".join([h["localized_name"] for h in d["enemies"]]) or "пусто"
    bot.send_message(
        message.chat.id,
        f"🎯 *Ваша роль:* {d['role']}\n"
        f"🟢 *Союзники ({len(d['allies'])}/5):* {allies}\n"
        f"🔴 *Враги ({len(d['enemies'])}/5):* {enemies}",
        parse_mode="Markdown"
    )

@bot.message_handler(func=lambda m: m.text == "🎯 Сменить позицию")
def choose_role(message):
    ikb = types.InlineKeyboardMarkup()
    roles = ["Carry (Pos 1)", "Mid (Pos 2)", "Offlane (Pos 3)", "Soft Supp (Pos 4)", "Hard Supp (Pos 5)"]
    for r in roles:
        ikb.add(types.InlineKeyboardButton(r, callback_data=f"role:{r}"))
    bot.send_message(message.chat.id, "Выберите вашу позицию:", reply_markup=ikb)

@bot.callback_query_handler(func=lambda call: call.data.startswith("role:"))
def set_role(call):
    role = call.data.split("role:")[1]
    get_draft(call.from_user.id)["role"] = role
    bot.answer_callback_query(call.id, f"Выбрана роль: {role}")
    bot.edit_message_text(f"✅ Ваша текущая позиция: *{role}*", call.message.chat.id, call.message.message_id, parse_mode="Markdown")

@bot.message_handler(func=lambda m: m.text == "📊 Рекомендация и Сборка")
def analyze_draft(message):
    d = get_draft(message.from_user.id)
    if not d["enemies"]:
        bot.send_message(message.chat.id, "⚠️ Добавьте хотя бы одного вражеского героя (например: `- Bristleback`), чтобы рассчитать контрпики и сборку.")
        return

    bot.send_message(message.chat.id, "⏳ Считаю матчапы по базе OpenDota (High MMR / Matchups)...")

    picked_ids = {h["id"] for h in d["allies"] + d["enemies"]}
    scores = {}

    # Подсчёт винрейта против каждого пикнутого врага через OpenDota /heroes/{id}/matchups
    for enemy in d["enemies"]:
        try:
            r = requests.get(f"https://api.opendota.com/api/heroes/{enemy['id']}/matchups", timeout=8)
            if r.status_code == 200:
                for m in r.json():
                    hid = m["hero_id"]
                    games = m["games_played"]
                    if hid in picked_ids or games < 15 or hid not in HEROES_BY_ID:
                        continue
                    # m['wins'] — победы самого enemy против hid, значит винрейт нашего кандидата = 1 - wins/games
                    candidate_wr = 1.0 - (m["wins"] / games)
                    scores[hid] = scores.get(hid, 0.0) + (candidate_wr - 0.5) * 100
        except Exception:
            pass

    # Фильтр по выбранной роли
    role_map = {
        "Carry (Pos 1)": "Carry",
        "Mid (Pos 2)": "Nuker",
        "Offlane (Pos 3)": "Initiator",
        "Soft Supp (Pos 4)": "Support",
        "Hard Supp (Pos 5)": "Support",
    }
    target_tag = role_map.get(d["role"], "Carry")

    ranked = []
    for hid, advantage in scores.items():
        hero = HEROES_BY_ID[hid]
        role_bonus = 3.5 if target_tag in hero.get("roles", []) else -4.0
        # Учет винрейта на высоком рейтинге (Immortal / Pro picks)
        pro_pick = hero.get("pro_pick", 0) or 1
        pro_win = hero.get("pro_win", 0) or 0
        meta_bonus = ((pro_win / pro_pick) - 0.5) * 15 if pro_pick > 20 else 0
        ranked.append((advantage + role_bonus + meta_bonus, advantage, hero))

    ranked.sort(key=lambda x: x[0], reverse=True)
    top_picks = ranked[:5]

    lines = [f"🏆 *Топ-5 пиков на {d['role']} против врага:*"]
    for idx, (total, adv, h) in enumerate(top_picks, 1):
        sign = "+" if adv >= 0 else ""
        lines.append(f"{idx}. *{h['localized_name']}* (преимущество по матчапам: `{sign}{adv:.1f}%`)")

    # Подбор ситуативных предметов против вражеского пика
    item_tips = []
    for enemy in d["enemies"]:
        ename = enemy["localized_name"]
        if ename in SITUATIONAL_ITEMS:
            items_str = ", ".join(SITUATIONAL_ITEMS[ename])
            item_tips.append(f"• Против *{ename}*: {items_str}")

    lines.append("\n🛡 *Что обязательно собирать в этой игре:*")
    if item_tips:
        lines.extend(item_tips)
    else:
        lines.append("• Стандартный кор-билд + *Black King Bar / Magic Wand* по темпу линии (особых пассивок или хила у врагов пока не обнаружено).")

    if len(d["enemies"]) >= 3:
        disables = sum(1 for e in d["enemies"] if "Disabler" in e.get("roles", []))
        if disables >= 2:
            lines.append("• ⚠️ У врагов много контроля: приоритет на *Black King Bar* (корам) или *Lotus Orb / Glimmer Cape* (саппортам).")

    bot.send_message(message.chat.id, "\n".join(lines), parse_mode="Markdown")

@bot.message_handler(func=lambda m: True)
def add_hero_handler(message):
    if ALLOWED_USER_ID and message.from_user.id != ALLOWED_USER_ID:
        return
    txt = message.text.strip()
    d = get_draft(message.from_user.id)

    side = None
    query = ""
    if txt.startswith("+"):
        side, query = "allies", txt[1:]
    elif txt.lower().startswith("свой "):
        side, query = "allies", txt[5:]
    elif txt.startswith("-"):
        side, query = "enemies", txt[1:]
    elif txt.lower().startswith("враг "):
        side, query = "enemies", txt[5:]
    else:
        bot.send_message(message.chat.id, "Используйте `+ ИмяГероя` (в свою команду) или `- ИмяГероя` (во вражескую). Например: `- Phantom Assassin`")
        return

    hero = find_hero(query)
    if not hero:
        bot.send_message(message.chat.id, f"❌ Герой `{query.strip()}` не найден. Пишите имя на английском (например: `- Axe`, `+ Pudge`).", parse_mode="Markdown")
        return

    picked_ids = {h["id"] for h in d["allies"] + d["enemies"]}
    if hero["id"] in picked_ids:
        bot.send_message(message.chat.id, f"⚠️ *{hero['localized_name']}* уже есть в драфте!", parse_mode="Markdown")
        return

    if len(d[side]) >= 5:
        bot.send_message(message.chat.id, "⚠️ В этой команде уже 5 героев!")
        return

    d[side].append(hero)
    team_label = "🟢 Союзники" if side == "allies" else "🔴 Враги"
    bot.send_message(message.chat.id, f"Добавлен *{hero['localized_name']}* → {team_label} ({len(d[side])}/5)", parse_mode="Markdown")

if __name__ == "__main__":
    print("Бот запущен!")
    bot.infinity_polling()
