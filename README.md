# AntiRaidBot translations

Help Discord communities use [AntiRaidBot](https://antiraidbot.com/) in their own language. This repository brings together translations for the Discord bot and the website.

<!-- bot-languages:start -->
**The bot currently supports these languages:** Русский, English, Português, Deutsch, Español, Français, Türkçe.
<!-- bot-languages:end -->

**The website currently supports these languages:** Deutsch, English, Español, Français, Português, Русский.

[Bot translation guide](locale-bot/README.md) · [Website translation guide](locale-site/README.md)

## Contribute

1. Fork this repository and create a branch from `main`.
2. Pick the project above and read its guide. For the bot, edit `locale-bot/locale/`. For the website, edit `locale-site/`.
3. Translate values and preserve keys, variables and links. Review terminology in context and validate your JSON using the project guide.
4. Open a pull request to `main`. Include the project, language and affected screens. A title like `Website · French · Clarify the pricing page` helps reviewers.

For a new language, follow the registration steps in the relevant guide. Never include API tokens or webhook URLs in a contribution.

## How synchronization works

Translation JSON files merged into `main` sync in both directions. Bot files map to `AntiRaidBot/AntiRaidBot` under `localization/`. Website files map to `AntiRaidBot/site` under `public/local/`. All three README files stay here. Each project has its own English reference file and release schedule.

Changes to the public repository may be announced in Discord with commit titles, authors, file names and links. Please keep commit messages appropriate for a public channel.

[Project website](https://antiraidbot.com/) · [Documentation](https://antiraidbot.com/docs/) · [Discord community](https://discord.com/invite/t6d8u8JBuy)
