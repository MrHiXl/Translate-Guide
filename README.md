# Translation Customization & Editing Guide

All translation text is externalized — no modding tools required.
Just open a text file, edit, save, and reload.

> This guide applies to the **Wife's Bedroom Multilanguage Mod V2.4** by MrHiXl.
> Supported game versions: 1.5.0.10 / 1.4.0.6 / 1.4.0.5 / 1.4.0.4 / 1.2.0.1 / 1.1.0.1

---

## 1. Interface Text (Buttons, Settings, Menus)

In version **1.5.0.10**, all menu labels, button names, and setting strings are in per-language folders inside `language/` in your game directory.

Example paths:

```text
language/English (US)/lang.txt
language/Russian/lang.txt
language/French/lang.txt
```

**Steps:**
1. Open your game folder and go to `language/`.
2. Open the folder for your language and edit `lang.txt`.
3. Change only the text on the required line. Keep the line order and total number of lines unchanged — the game identifies strings by their position in this file.
   ```text
   Был выбран русский язык   →   Выбран русский язык
   ```
4. Save the file.
5. **Reload in-game:** On the title screen, click the language button (top-right corner) and select your language again. The interface and built-in dialogue reload immediately.

> **Note:** The English values are the built-in fallback. Each translation is read positionally, so do not insert, remove, or reorder lines in `lang.txt`. The folder name is displayed in the language list and is also the persistent language ID.

---

## 2. Dialogue Text

In version **1.5.0.10**, dialogue files are stored inside the corresponding language folder, for example `language/Russian/`.

Available files include:

- `dialogue_bratty.json`
- `dialogue_submissive.json`
- `dialogue_tomboy.json`
- `dialogue_bunny.json`
- `dialogue_alien.json`
- `dialogue_android.json`
- `dialogue_clown.json`
- `dialogue_slime.json`
- `dialogue_priestess.json`

**Steps:**
1. Open `language/` → your language folder → the desired `.json` file.
2. Edit the text inside the quotes. Follow JSON rules carefully:
   - Do **not** delete quotes `"` or commas `,`
   - To use a quote inside text, write `\"` or use single quotes `'`
   ```json
   "hello": "Hi, honey!"   →   "hello": "Hey there!"
   ```
3. Save the file.
4. **Reload in-game:** Switch the language away and back. The active built-in character's dialogue is reloaded immediately — no restart or lover change is required.

> [!WARNING]
> If you see empty dialogue or the game freezes, check your JSON syntax at [jsonlint.com](https://jsonlint.com/). A missing quote or comma is the most common cause.

> [!NOTE]
> Older single-version patches may use a legacy layout (`language/lang_*.txt` or `dialogue/<code>/`). The JSON content and editing rules are the same; the folder location depends on the patch version.

---

## 3. Livestream Chat and Names

For version **1.5.0.10**, these files are in the same language folder:

```text
language/<Language>/livestream.json
language/<Language>/names.json
```

1. Open your language folder and choose `livestream.json`.
2. Edit chat comments the same way as dialogue files (respect JSON quotes and commas).
3. Save the file.
4. Switch the language away and back to apply the changes.

`names.json` contains the names used for generated characters and can be edited in the same way.

---

## 4. Adding a New Language

1. Copy the whole `language/English (US)/` folder and rename the copy to your language name, for example `language/Deutsch/`.
2. The folder name is shown in the selection menu and saved as the language ID.
3. Translate `lang.txt`. Keep the original line order and line count; the first line is the language title shown in-game.
4. Translate all `dialogue_*.json` files, `livestream.json`, and `names.json` in the same folder.
5. Restart the game — any folder under `language/` that contains `lang.txt` appears in the selection list automatically.
6. Select the language once; the choice is stored in `save_data.sav` and restored on the next launch.

> Do not rename the language folder after selecting it unless you are prepared to select the language again. The saved language ID is the folder name.

---

## Links

- **Mod Page (F95zone):** *(https://f95zone.to/threads/wifes-bedroom-multilanguage-v2-2-mrhixl.300172/)*
- **Mod by:** MrHiXl
