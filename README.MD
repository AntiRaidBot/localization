# AntiRaidBot Localization

Open translation repository for **AntiRaidBot**. This is where the bot's interface texts are stored: command messages, buttons, menus, errors, badge descriptions, and other strings.

The bot loads translations from this repository automatically. After a commit to `main`, new texts are applied to the running bot without a restart, usually within a minute.

## Structure

```text
localization/
├─ lang.json
├─ locale/
│  ├─ RU-ru.json
│  └─ EN-us.json
└─ README.md
```

`lang.json` describes the languages the bot shows in the `/language` menu:

```json
{
    "languages": [
        {
            "code": "RU-ru",
            "aliases": ["ru", "ru-RU", "RU-ru"],
            "label": "Russian",
            "flag": "🇷🇺",
            "description": "Set Russian language for the bot"
        }
    ]
}
```

Fields:

- `code` — JSON file name without `.json`, e.g., `RU-ru` for `locale/RU-ru.json`.
- `aliases` — additional language code variants the bot will also understand.
- `label` — language name in the menu.
- `flag` — flag or emoji for the menu.
- `description` — description of the menu item in the language selection menu.

Each file in `locale` is a JSON object:

```json
{
    "language.title": "Server Language",
    "general.buttons.support": "Support"
}
```

Keys must match across languages. If a translation lacks a required key, the bot will try to fetch the English text, then Russian, and if the key is not found anywhere, it will display the key itself.

## How to fix a translation

1. Open the required file in `locale/`, e.g., `RU-ru.json`.
2. Find the string by key or by text.
3. Fix only the value to the right of the key.
4. Ensure the JSON remains valid: commas, quotes, and line breaks are important.
5. Submit a Pull Request with a brief description of the change.

Example:

```json
"general.buttons.support": "Support Server"
```

## How to add a new language

1. Copy `EN-us.json`.
2. Rename the copy to the language code, e.g., `DE-de.json`, `FR-fr.json`, `UK-ua.json`.
3. Translate all values without changing the keys.
4. Add the language to `lang.json`.
5. Do not remove placeholders in curly braces: `{guild_name}`, `{user_name}`, `{count}`, etc.
6. Create a Pull Request.

After updating `lang.json`, the language will appear in the `/language` menu automatically, without a restart. If there are more than 25 languages, Discord will not allow showing them all in a single select menu; in that case, contact us on the support server, and we will expand the selection interface.

## Translation rules

- Do not change key names.
- Do not remove Markdown formatting if it is needed in the string: `**bold text**`, `` `code` ``, links.
- Preserve Discord emojis and custom emojis in the format `<:name:id>`.
- Preserve placeholders without translating them: `{permissions}`, `{timestamp}`, `{role_name}`.
- If a string contains `\n`, it is a line break. You can leave it as is.
- Write naturally and clearly, without machine-like literal translation.

## JSON validation

Before a Pull Request, you can check files with the command:

```bash
python -m json.tool locale/RU-ru.json
```

To check all locales:

```bash
python - <<'PY'
import json
from pathlib import Path

json.loads(Path("lang.json").read_text(encoding="utf-8"))
print("lang.json: ok")

for path in Path("locale").glob("*.json"):
    json.loads(path.read_text(encoding="utf-8"))
    print(f"{path}: ok")
PY
```

## When changes will appear in the bot

After a merge or direct commit to the `main` branch, the bot will check the repository and update texts without a restart. The check interval is set in the bot by the `LOCALIZATION_REFRESH_SECONDS` variable, default is 60 seconds.

If the change doesn't appear immediately, wait a bit. If the text still doesn't update, write to the support server.

## Where to get help

- Discord support server: https://discord.com/invite/t6d8u8JBuy
- Project website: https://antiraidbot.com/
- Premium and development support: https://antiraidbot.com/premium/

Thank you for contributing to AntiRaidBot. Good localization makes server protection clearer for all users.