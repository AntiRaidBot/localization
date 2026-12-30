# Translate AntiRaidBot for Discord

[All translations](https://github.com/AntiRaidBot/localization) · [Discord support](https://discord.com/invite/t6d8u8JBuy)

<!-- bot-languages:start -->
**The bot currently supports these languages:** Русский, English, Português, Deutsch, Español, Français, Türkçe.
<!-- bot-languages:end -->

## Improve a translation

Open `locale/EN-us.json` and your language file side by side. Find the same key in both files and edit only its value. Use the wording people see in their Discord client for roles and permissions.

For example, the English entry

```json
"gban.errors.cannot_ban_self": "You cannot ban yourself."
```

becomes this entry in Turkish

```json
"gban.errors.cannot_ban_self": "Kendinizi yasaklayamazsınız."
```

Keep all keys, placeholders such as `{guild_name}` and `{retry_after:.1f}`, Discord timestamps, links, slash commands, Markdown and escaped line breaks. You can move placeholders to fit the sentence. Do not translate their names or paste custom emoji IDs. Keep command and parameter descriptions within 100 characters.

## Add a language

1. Copy `locale/EN-us.json` to a new file using the project's language-region convention, for example `locale/IT-it.json`.
2. Translate the values and preserve all keys. Save the file as UTF-8 JSON with double quotes and no trailing commas.
3. Append an entry to the `languages` array in `lang.json`. Use the exact filename stem for `code`, the native language name for `label`, and the language codes Discord sends in `aliases`. Follow existing entries for the flag.
4. Submit the registry and translation together in one pull request.

```json
{
  "code": "IT-it",
  "aliases": ["it", "it-IT", "IT-it"],
  "label": "Italiano",
  "flag": "",
  "description": "Ricevi le notifiche in italiano"
}
```

## Check your work

Run these commands from this folder, substituting your filename.

```sh
python -m json.tool lang.json
python -m json.tool locale/IT-it.json
```

In the bot repository, run `python tools/transtest.py` from the project root to compare keys. Open your pull request against `main` in [the translation repository](https://github.com/AntiRaidBot/localization).

After synchronization and deployment, Discord's interface language controls menus and command descriptions. The server's `/language` setting controls notifications. Command descriptions also require a Discord command sync.
