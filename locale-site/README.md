# Translate the AntiRaidBot website

[All translations](https://github.com/AntiRaidBot/localization) · [Website](https://antiraidbot.com/) · [Discord support](https://discord.com/invite/t6d8u8JBuy)

## Edit an existing language

1. Open `EN-en.json` and the file for your language. Locate the section for the page or component you want to improve. For instance, the footer navigation heading lives at `footer.nav_title`.
2. Edit the text inside the value. Keep the same nesting, property names, order of array items and types. Make buttons short and use consistent terminology across pages.
3. Preserve variables such as `{count}`, `{amount}`, `{connected}` and `{total}`. Keep links, tags, formatting, escaped line breaks and command names intact.
4. Save as UTF-8 JSON. Use double quotes, escape quotes inside strings and omit comments and trailing commas.

For example, this is a fragment of the English file.

```json
{
  "footer": {
    "nav_title": "Navigation",
    "add_bot": "Add Bot"
  }
}
```

A French translator could write the following.

```json
{
  "footer": {
    "nav_title": "Navigation",
    "add_bot": "Ajouter le bot"
  }
}
```

Keep the other entries in the full file.

## Add a language

Copy `EN-en.json` in this folder, for example to `IT-it.json`. Translate every section. The website uses its own language list and English filename. It does not read the Discord bot's `lang.json`.

Include the language name, its native spelling and locale code in your pull request. Maintainers need to register new languages in the site's language context, switcher and routing/SEO configuration before visitors can select them.

## Test and submit

Run `python -m json.tool FR-fr.json` from this folder with the filename you changed. Compare the structure against `EN-en.json`. When a preview is available, check the page on mobile and desktop for clipped labels, broken links and missing variables.

Open a pull request against `main` in [the translation repository](https://github.com/AntiRaidBot/localization). Mention the pages you checked and include a screenshot if layout was affected. Merged changes sync to `AntiRaidBot/site` under `public/local/` and become visible after deployment.
