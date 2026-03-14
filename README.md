# repartee-dicts

UTF-8 Hunspell dictionaries for the [Repartee](https://github.com/outragedevs/repartee) IRC client.

## Source

Dictionary files are sourced from [wooorm/dictionaries](https://github.com/wooorm/dictionaries), which provides UTF-8 encoded Hunspell dictionaries. If you need additional languages beyond what's included here, you can find them in the wooorm/dictionaries repository.

## Available Languages

| Code | Language |
|------|----------|
| en_US | English (US) |
| de_DE | German |
| pl_PL | Polish |
| it_IT | Italian |
| es_ES | Spanish |
| fr_FR | French |

## Usage with Repartee

In Repartee, use `/spellcheck list` to see available dictionaries and `/spellcheck get <lang>` to download them automatically.

Or manually: download the `.aff` and `.dic` files for your language and place them in `~/.repartee/dicts/`.

## Adding More Languages

The [wooorm/dictionaries](https://github.com/wooorm/dictionaries) project has 90+ languages. To add one:

1. Find your language code in their repo (e.g., `nl` for Dutch)
2. Download `index.aff` and `index.dic` from `dictionaries/<code>/`
3. Rename to `<locale>.aff` / `<locale>.dic` (e.g., `nl_NL.aff`)
4. Add an entry to `manifest.json`
5. Submit a PR

## License

Dictionary files are licensed under their original licenses (MIT and/or BSD). See [wooorm/dictionaries](https://github.com/wooorm/dictionaries) for details.
