# Working with Text Formatting
Guided offers its own text formatting system, allowing you to change the appearance of text and create clickable links between entries.

## Formatting tags

| Tag | Description |
|---|---|
| `<b>text</b>` | Bold text |
| `<i>text</i>` | Italic text |
| `<u>text</u>` | Underlined text |
| `<s>text</s>` | Strikethrough text |
| `<obf>text</obf>` | Obfuscated text |
| `<color=red>text</color>` | Text with a named Minecraft color |
| `<color=#FF8800>text</color>` | Text with a custom HEX color |
| `<br>` or `<br/>` | Line break |
| `<entry=entry_id>text</entry>` | Clickable link to another entry |

## Combining tags
Formatting tags can be combined to apply multiple formatting effects to the same text.

Example definition:
```json
{
  "text": "<b><color=gold>Important information!</color></b>"
}
```

## Colors
Guided supports both named Minecraft colors and custom HEX colors.

Available Minecraft colors:
- `black`
- `dark_blue`
- `dark_green`
- `dark_aqua`
- `dark_red`
- `dark_purple`
- `gold`
- `gray`
- `dark_gray`
- `blue`
- `green`
- `aqua`
- `red`
- `light_purple`
- `yellow`
- `white`

Example definition:
```json
{
  "text": "<color=gold>Golden text</color><br><color=#FF8800>Orange text</color>"
}
```

## Line breaks
To move text to a new line you can use `<br>`, `<br/>` or `\n`.

Example definition:
```json
{
  "text": "First line<br>Second line\nThird line"
}
```

## Entry links
Guided allows you to create clickable links that redirect players to other entries within the same guidebook.

To create a link use the `<entry=entry_id>` tag, where `entry_id` is the identifier of the entry you want to open.

Example definition:
```json
{
  "text": "For more information see <entry=crafting>Crafting</entry>."
}
```

The target entry must be visible to the player.

## Localization
Formatting tags can also be used inside language files. Guided translates text before applying formatting.

Example `en_us.json` definition:
```json
{
  "entry.example.intro": "<b>Welcome!</b><br>Let's get started."
}
```

For more information see [Localization](Localization).

## Custom formatting tags
Developers can register their own formatting tags through Guided's Java API.

For more information see [Addon Development](Addon-Development).