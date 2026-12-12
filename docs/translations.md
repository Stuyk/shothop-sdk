# Translations (Custom Languages)

You can translate Shothop into any language with a single JSON file. No code, no fonts to bundle, no Godot editor needed.

Translation mods are **cosmetic**: leaderboards, ghosts and achievements stay on, and players can switch languages live without restarting.

## Quick start

1. Grab [`locale/en_template.json`](../locale/en_template.json) from this SDK, or generate a fresh one straight from your installed game:

```
shothop --headless -- mod export-locale
```

That writes `en_template.json` into your `user://locale` folder with every translatable UI string, menu label and Lounge email.

2. Make a mod folder (or test locally first by dropping the file in `user://locale/`):

```
mods/
  polish_translation/
    mod.json
    preview.png
    locale/
      pl.json
```

3. Open `pl.json`, set `locale` and `name`, and translate the values on the right side of each key. **Don't change the keys on the left.**

```json
{
  "locale": "pl",
  "name": "Polski",
  "font": "auto",
  "author": "YourName",
  "strings": {
    "ui_short": {
      "UI_START": "START",
      "UI_OPTIONS": "OPCJE",
      "UI_BACK": "WRÓĆ"
    },
    "ui_descriptions": {
      "TEXT_PLACE_CUSTOM_MAP_FILES_9F9D": "Umieść pliki .map w folderze user maps."
    },
    "emails": {
      "EMAIL_RADIO_REQUEST_EMAIL_SUBJECT": "Wniosek o wymianę radia",
      "EMAIL_RADIO_REQUEST_EMAIL_BODY": "Zarząd wykrył zniszczenie mienia firmy..."
    }
  }
}
```

4. Check it with `mod check polish_translation`, start Shothop, open **OPTIONS → CONFIG → LANGUAGE**, and pick **POLSKI**.

## JSON format

| Field | Required | What it does |
|---|---|---|
| `locale` | yes | Language code (`pl`, `pt_BR`, `es`, `ja`, `ru`, `uk`, etc.). Letters, digits and underscores only |
| `name` | yes | Display name shown in **OPTIONS → LANGUAGE** (e.g. `Polski`, `Português (BR)`, `日本語`) |
| `font` | no | `auto` (default), `default`, or `universal`. See **Fonts** below |
| `author` | no | Your name or handle |
| `strings` | yes | Object mapping English keys to translated text. Can be flat or grouped into sub-objects like `ui_and_menus` and `emails` |

Tips:

- Any key starting with `_` (like `_instructions` or `_note`) is ignored, so you can leave translator notes.
- Any missing or empty key automatically falls back to English. You don't have to finish all 1,300+ strings before testing.
- Use `\n` for line breaks in multi-line emails.
- If two enabled mods translate the same `locale` code, the one with higher `priority` in `mod.json` wins per key. Files in `user://locale/` always win over mods (handy while you're working on a translation).

## Fonts (Cyrillic, CJK, accents, etc.)

**Do not include `.ttf` or `.otf` font files in your mod.** Font files are blocked by `mod check` / `mod publish`.

Shothop ships with **GNU Unifont 18** built in, covering Latin, Cyrillic, Greek, Japanese, Korean, Chinese and most other scripts:

- Missing glyphs automatically fall back to GNU Unifont everywhere, so players never see `□□□` boxes.
- Under **OPTIONS → CONFIG → UI FONT**, players can pick `AUTO`, `DEFAULT`, or `UNIVERSAL`.
- With `UI FONT: AUTO` (the default), Shothop automatically switches the menu font to GNU Unifont for non-Latin locales (`ja`, `ko`, `zh`, `ru`, `uk`, `bg`, `sr`, `be`, `el`, `ar`, `he`, `th`, `hi`, `ka`, `hy`), or whenever your JSON sets `"font": "universal"`.

## Sharing on Steam Workshop

Run `mod check` and `mod publish` like any other mod:

```
shothop --headless -- mod check polish_translation
shothop --headless -- mod publish polish_translation --note "Initial Polish translation"
```

Mods with a `locale/` folder are automatically tagged **`Translations`** on Steam Workshop.
