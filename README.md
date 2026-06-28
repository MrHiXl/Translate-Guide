# Translation Customization & Editing Guide

All translation text is externalized — no modding tools required.
Just open a text file, edit, save, and reload.

> This guide applies to the **Wife's Bedroom Multilanguage Mod V2.2** by MrHiXl.
> Supported game versions: 1.1.0.1 / 1.2.0.1 / 1.4.0.4 / 1.4.0.5 / 1.4.0.6

---

## 1. Interface Text (Buttons, Settings, Menus)

All menu labels, button names, and setting strings are in the `language/` folder inside your game directory.

**Steps:**
1. Open your game folder and go to `language/`.
2. Open the file for your language, e.g. `lang_russian.txt`, `lang_spanish.txt`.
3. Edit the text to the **right** of the `=` sign. Never change the left side (it's a system key).
   ```
   btn_start=Start Game   →   btn_start=Let's Go!
   ```
4. Save the file.
5. **Reload in-game:** On the title screen, click the language button (top-right corner) and reselect your language. Changes apply instantly.

> **Note:** `lang_english.txt` is always loaded first. All other files only override lines they define — missing lines fall back to English.

---

## 2. Dialogue Text

> [!NOTE]
> **Versions 1.1.0.1 and 1.2.0.1** do not have a `dialogue/` folder.
> All dialogue for those versions is inside `language/lang_*.txt`.
> JSON dialogue editing only applies to versions **1.4.0.4, 1.4.0.5, and 1.4.0.6**.

Dialogues are in the `dialogue/` folder, organized by language code (`en`, `ru`, `es`, etc.).

**Steps:**
1. Open `dialogue/` → find your language folder (e.g. `ru`, `es`, `fr`).
2. Open the desired `.json` file:
   - `dialogue_bratty.json`
   - `dialogue_submissive.json`
   - `dialogue_tomboy.json`
   - `dialogue_bunny.json`
   - `dialogue_alien.json`
   - `dialogue_android.json`
   - `dialogue_clown.json`
   - `dialogue_slime.json`
3. Edit the text inside the quotes. Follow JSON rules carefully:
   - Do **not** delete quotes `"` or commas `,`
   - To use a quote inside text, write `\"` or use single quotes `'`
   ```json
   "hello": "Hi, honey!"   →   "hello": "Hey there!"
   ```
4. Save the file.
5. **Reload in-game:** Switch language away and back — dialogues reload instantly, no restart needed.

> [!WARNING]
> If you see empty dialogue or the game freezes, check your JSON syntax at [jsonlint.com](https://jsonlint.com/). A missing quote or comma is the most common cause.

---

## 3. Livestream Chat Text

> [!NOTE]
> **Versions 1.1.0.1 and 1.2.0.1** — chat comments are in `language/lang_*.txt`.
> `livestream.json` only exists in versions 1.4.0.4, 1.4.0.5, and 1.4.0.6.

1. Open `dialogue/` → your language folder → `livestream.json`.
2. Edit chat comments the same way as dialogue files (respect JSON quotes and commas).
3. Save and reload language in-game to apply.

---

## 4. Adding a New Language

1. Copy `language/lang_english.txt` and rename it to `language/lang_yourlanguage.txt`.
2. The **first line** of the file must be the display name shown in the selection menu (e.g. `Deutsch`, `Français`, `My Language`).
3. Translate each line below it.
4. Restart the game — your language will appear in the selection list automatically.

For versions **1.4.x**, also:
- Create a folder `dialogue/xx/` (where `xx` is your two-letter language code)
- Copy all `.json` files from `dialogue/en/` into it
- Translate the strings in those files

---

## Links

- **Mod Page (F95zone):** *(https://f95zone.to/threads/wifes-bedroom-multilanguage-v2-2-mrhixl.300172/)*
- **Mod by:** MrHiXl
