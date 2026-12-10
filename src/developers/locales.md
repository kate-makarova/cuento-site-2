---
title: Locales
nav_order: 7
---

<p class="docs-lead">Cuento ships with English and Russian. A forum can add more languages, or adjust the shipped translations, by uploading two plain text files in the admin panel. Nothing is rebuilt: a language becomes available on the next page load.</p>

## How it works

Each locale consists of two files:

- A **frontend `.ts` file**: every UI string the Angular app can display.
- A **backend `.json` file**: strings the Go backend produces before they reach the browser, such as date formatting rules, currency income descriptions and notification texts.

Both files must share the same base name, for example `fr.ts` and `fr.json` for French.

The translations a forum uses come from two places:

- **Shipped files.** English and Russian are part of every release, in the backend's `locales/` directory. All forums share them, and they update when the forum is updated.
- **The forum's own uploads.** A locale an admin uploads, or a replacement for a shipped one, is stored in that forum's database. It is layered over the shipped strings key by key: keys the upload contains win, and keys it lacks still come from the shipped file. So a forum that customised Russian still gets the keys added by later releases.

Every forum has its own uploads, even when several forums run on one server.

### In the browser

English is the language the templates are written in, so it needs no translation file. For any other language:

1. The page loads `/api/locale/runtime.js`, which lists the forum's installed languages.
2. The app picks one:
   - the language the user chose in their account settings, if the forum offers it;
   - otherwise, for a visitor without a choice, the first installed language matching the browser's languages.
3. It fetches that language's strings from `/api/locale/translations/<code>`, then starts.

If the chosen language is no longer installed, or its strings cannot be loaded, the app starts in English. Both responses are cached by the browser and revalidated in the background, so a change can take one extra page load to show.

### On the server

Backend strings are looked up in the language of the user they are for. A key missing from that language falls back to English.

---

## Preinstalled locales

| Code | Language | Notes |
|---|---|---|
| `en-CA` | English | Default. Cannot be uninstalled or deleted. |
| `ru-RU` | Russian | Preinstalled and installed. |

---

## Creating a locale: the frontend `.ts` file

The file exports one object of `"key": "text"` pairs:

```ts
export const TRANSLATIONS_FR = {
  "home.forum": "Forum",
  "home.topics": "Sujets",
  "postform.writeMessage": "Écrivez votre message et cliquez sur \"Envoyer\""
};
```

- The constant's name doesn't matter to Cuento. By convention it is `TRANSLATIONS_` followed by the file's base name in uppercase.
- **Every key and every value must be a double-quoted string.** Escape a quote inside a value as `\"`. Single quotes, unquoted keys, comments and template strings are rejected on upload. One trailing comma is allowed.
- Keys are dot-separated, in `namespace.key` format, ordered alphabetically within each namespace.
- The full set of keys is in `cuento-frontend/src/locale/en.ts`, the English source of truth. Translate every key in it. A key you leave out is shown in English.

---

## Creating a locale: the backend `.json` file

The backend file is a flat JSON object. **Its file name must be a language code**, such as `fr.json` or `pt-BR.json`: the backend takes the language from the name, and refuses a file like `french.json`.

It must include the **date formatting keys** at minimum, since those control how every timestamp in the forum is rendered:

```json
{
  "date.format": "2 Jan 2006",
  "date.today": "Today",
  "date.yesterday": "Yesterday",
  "date.usePm": "true"
}
```

### Date key reference

| Key | Purpose | English value | Russian value |
|---|---|---|---|
| `date.format` | Go time layout for dates | `"2 Jan 2006"` | `"02.01.2006"` |
| `date.today` | Substituted when the date is today | `"Today"` | `"Сегодня"` |
| `date.yesterday` | Substituted when the date is yesterday | `"Yesterday"` | `"Вчера"` |
| `date.usePm` | `"true"` = 12-hour AM/PM, `"false"` = 24-hour | `"true"` | `"false"` |

Set `date.today` or `date.yesterday` to `""` to disable the substitution and always show the formatted date instead.

### Go time layout reference

Go uses a fixed reference time, `Mon Jan 2 15:04:05 MST 2006`, to describe format patterns. Each component maps to its position in that reference:

| Component | Reference | Example |
|---|---|---|
| Day, no leading zero | `2` | 7 |
| Day, leading zero | `02` | 07 |
| Month abbreviation | `Jan` | Apr |
| Month number, no leading zero | `1` | 4 |
| Month number, leading zero | `01` | 04 |
| Four-digit year | `2006` | 2025 |
| Two-digit year | `06` | 25 |
| Hour 24h | `15` | 14 |
| Hour 12h | `3` | 2 |
| Minute | `04` | 09 |

So `"2 Jan 2006"` produces `7 Apr 2025`, and `"02.01.2006"` produces `07.04.2025`.

### Other backend keys

The `.json` file also carries currency income names and descriptions, permission labels and notification texts. Copy the structure from `cuento-backend/locales/en.json` and translate the values.

---

## Adding a locale

1. In the admin panel, go to **Locales**.
2. Under **Upload new locale**, fill in:
   - **Language name**, shown in the language picker (e.g. "Français").
   - **Locale code**, a language tag such as `fr-FR`. It is stored in `users.interface_language` for users who pick this language.
   - **Frontend file (.ts)** and **Backend file (.json)**, with the same base name.
3. Click **Upload**. The upload is checked and stored, but not yet offered to users. It is refused if:
   - either file cannot be parsed;
   - the `.json` file name is not a language code;
   - a file is larger than 2 MiB;
   - the base names differ;
   - the code or a file name is already used by another locale of the forum.
4. Click **Install** next to the new locale. Users can choose it in their account settings from their next page load.

**Angular locale data.** For Russian, Chinese, German, French, Spanish, Portuguese, Italian, Japanese, Korean, Polish, Ukrainian, Turkish and Arabic, the app also loads Angular's own locale data, which formats numbers and dates the way that language does. The language comes from the first part of the locale code (`fr` in `fr-FR`). Other languages use English number formatting; dates rendered by the backend still follow `date.format`.

---

## Changing a locale

Click **Reupload files** next to any locale except English, and choose a new `.ts` file, a new `.json` file, or both. A file you don't choose stays as it is. The new strings are served immediately.

For Russian, the upload becomes this forum's own Russian. It is layered over the shipped file, so it only needs the keys you want to change. Other forums keep the shipped Russian.

To download a locale's file, click its name in the **Frontend file** or **Backend file** column. You get what the forum currently uses: its own upload if there is one, otherwise the shipped file. That makes a good starting point for a new language or a change.

---

## Uninstalling and deleting

**Uninstall** withdraws the language. It disappears from the language picker, and users who had chosen it see the forum in English. Its translations stay, so installing it again restores it.

**Delete** removes an uninstalled locale and the forum's translations for it. The shipped files are never deleted: other forums use them. The default English locale (`en-CA`) cannot be uninstalled or deleted.

---

## Key files

| File | Purpose |
|---|---|
| `cuento-frontend/src/locale/en.ts` | Complete list of all UI string keys (source of truth) |
| `cuento-frontend/src/app/runtime-locales/runtime-locales.ts` | Picks the language at startup and loads its strings |
| `cuento-frontend/src/main.ts` | `ANGULAR_LOCALES`, the bundled Angular locale data |
| `cuento-backend/locales/en.ts` | Copy of the frontend English file, kept in sync manually |
| `cuento-backend/locales/en.json` | Backend strings and date formatting for English |
| `cuento-backend/locales/ru.ts` / `ru.json` | Shipped Russian translations |
| `cuento-backend/src/Services/locales.go` | Upload parsing, storage, per-forum caches, the runtime script and translations |
| `cuento-backend/src/Services/i18n.go` | `InitI18n`, `NewLocalizer(db, lang)`, `T`, `TData`, `TPlural` |
| `cuento-backend/src/Controllers/locale.go` | Upload, reupload, install, uninstall, delete, download and runtime endpoints |
| `cuento-backend/src/Middlewares/locale.go` | `UserLocaleMiddleware`, which attaches the user's locale to every request |
| `cuento-backend/src/Services/user_service.go` | `UserLocale.Localizer()`, `LocalizeTime`, `LocalizeDateOnly` |

The forum's own uploads are stored in the `locales` table, in `frontend_translations` and `backend_translations`. An empty value means "the shipped file only".
