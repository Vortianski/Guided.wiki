# Working with Localization
Guided uses Minecraft's built-in localization system. Instead of using plain text you can use translation keys, allowing your guidebook to support multiple languages.

## Translation keys
Translation keys can be used in guidebook names, category names, entry names, page text, landing page text and supported tooltips.

Example `book.json` definition:
```json
{
  "name": "book.example.name",
  "landing_text": "book.example.intro"
}
```

## Language files
Language files are stored inside `assets/<modid>/lang/`.

Example `en_us.json` definition:
```json
{
  "book.example.name": "Example Guidebook",
  "book.example.intro": "Welcome to my guidebook!",
  "entry.example.welcome": "Welcome"
}
```

## Fallback language
If a translation key is missing from the currently selected language, Minecraft will use its English (`en_us`) translation.

In the example above, `entry.example.welcome` will display "Welcome" even if other language is selected.

If no translation exists, the original text or translation key will be displayed.

## Text formatting
You can also use Guided's formatting tags inside language files.

Example definition:
```json
{
  "book.example.intro": "<b>Welcome!</b><br>Enjoy your adventure."
}
```

Guided translates text before applying formatting, allowing each language to have its own formatting.

For more information see [Text Formatting](https://github.com/Vortianski/Guided/wiki/Text-Formatting).