<div align="center">

<a href="installer/assets/icon.png"><img src="installer/assets/icon.png" width="96" alt="Иконка русификатора"></a>

# Русификатор King of the Bridge

---

<p align="center">
<b>Русский перевод игры King of the Bridge: тексты, диалоги тролля, книга правил, достижения и шрифт с кириллицей в одном установщике</b><br>
<b>Russian translation of King of the Bridge: texts, troll dialogue, rulebook, achievements and a Cyrillic font in one installer</b>
</p>

<p align="center">
<a href="https://github.com/Mahiron-hq/Russifier_King_of_the_bridge/releases/latest"><img src="https://img.shields.io/github/v/release/Mahiron-hq/Russifier_King_of_the_bridge?style=flat-square" alt="Release"></a>
<a href="https://github.com/Mahiron-hq/Russifier_King_of_the_bridge/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/Mahiron-hq/Russifier_King_of_the_bridge/ci.yml?branch=main&style=flat-square&label=CI" alt="CI"></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/license-CC%20BY--NC--SA%204.0-green?style=flat-square" alt="License"></a>
<a href="#установка"><img src="https://img.shields.io/badge/platform-Windows%20%7C%20Steam-555?style=flat-square" alt="Platform"></a>
<a href="https://www.rust-lang.org"><img src="https://img.shields.io/badge/Rust-1.95-orange?style=flat-square" alt="Rust"></a>
<a href="#статус"><img src="https://img.shields.io/badge/status-beta-yellow?style=flat-square" alt="Status"></a>
</p>

<p align="center">
<a href="https://github.com/Mahiron-hq/Russifier_King_of_the_bridge/releases/latest"><img src="https://img.shields.io/badge/Download-latest-blue?style=for-the-badge" alt="Download"></a>
</p>

<p align="center">
<b><a href="#русский">Русский</a></b> · <b><a href="#english">English</a></b>
</p>

</div>

---

## Русский

Русификатор для игры [King of the Bridge](https://store.steampowered.com/app/2523120/) от игрока
**lion.burmistrov, он же Lev Burmistrov (он же ваш Mahiron-hq)**.

Русский язык встраивается в систему локализации самой игры и появляется в настройках третьим, рядом с
английским и нидерландским. Переключать его можно в любой момент, как и на родные языки игры. Установщик
проверяет версию игры, сохраняет оригиналы изменённых файлов и одной кнопкой возвращает всё как было.
История изменений: [CHANGELOG.md](CHANGELOG.md).

### Содержание

- [Статус](#статус)
- [Что переведено](#что-переведено)
- [Возможности установщика](#возможности-установщика)
- [Установка](#установка)
- [Как это устроено](#как-это-устроено)
- [Обратная связь и ошибки](#обратная-связь-и-ошибки)
- [Конфиденциальность](#конфиденциальность)
- [Отказ от ответственности](#отказ-от-ответственности)

### Статус

**Beta 0.1.** Перевод закончен полностью: тексты, диалоги, книга правил вместе с оглавлением, рисованные
надписи на страницах и достижения. Бета, потому что русификатор переехал с плагина BepInEx на собственный
установщик, и этот способ установки ещё молодой. Если что-то пойдёт не так, напишите мне, ссылки
[внизу](#обратная-связь-и-ошибки).

### Что переведено

- **Все тексты игры:** диалоги тролля, меню и настройки, подсказки, нарушения правил, финальные карточки и
  титры.
- **Книга правил:** все 40 страниц, секретные страницы, оглавление с 33 кнопками и надпись «ИЛИ» на мосту.
  Рисованные от руки надписи перерисованы от руки.
- **Достижения:** названия и описания внутри игры.
- **Шрифт:** пиксельный шрифт игры с кириллицей, многоточием, кавычками-ёлочками и тире. Строки, которые
  не помещаются, уменьшаются, а не переносятся.

<a href="docs/screenshots/game-troll.webp"><img src="docs/screenshots/game-troll.webp" width="380" alt="Диалог с троллем на русском"></a> <a href="docs/screenshots/game-rulebook.webp"><img src="docs/screenshots/game-rulebook.webp" width="380" alt="Страница книги правил на русском"></a>
<a href="docs/screenshots/game-settings.webp"><img src="docs/screenshots/game-settings.webp" width="380" alt="Русский язык в настройках игры"></a> <a href="docs/screenshots/game-ending.webp"><img src="docs/screenshots/game-ending.webp" width="380" alt="Финальные титры"></a>

Все переводы собраны в одном файле: [docs/ПЕРЕВОД.md](docs/ПЕРЕВОД.md). Там же указано, что оставлено на
английском и почему.

### Возможности установщика

- **Сам находит игру** в библиотеках Steam. Если игра стоит в другом месте, папку можно указать вручную.
- **Проверяет, а не надеется.** До того как что-то менять, установщик сверяет файлы игры по SHA-256. Если
  Steam обновил игру и файлы другие, он ничего не трогает и об этом сообщает.
- **Оригиналы сохраняются** в папке `RussianMod_backup` внутри папки игры. Если запись прервётся на
  середине, установщик вернёт игру к исходному состоянию.
- **Обновляет предыдущие версии,** включая альфа-версии на BepInEx: плагин альфы удаляется, а вместе с ним и
  BepInEx, если других модов в нём нет.
- **Сразу выбирает русский язык** в настройках игры, отдельно ничего включать не нужно.
- **Удаление возвращает игру к оригиналу** язык в настройках также переключает на английский.
- **Работает без интернета** и ничего никуда не отправляет.

<a href="docs/screenshots/installer-start.webp"><img src="docs/screenshots/installer-start.webp" width="380" alt="Первая страница установщика: установить или удалить русификатор"></a> <a href="docs/screenshots/installer-license.webp"><img src="docs/screenshots/installer-license.webp" width="380" alt="Лицензионное соглашение"></a>
<a href="docs/screenshots/installer-folder.webp"><img src="docs/screenshots/installer-folder.webp" width="380" alt="Выбор папки игры, игра найдена в Steam"></a> <a href="docs/screenshots/installer-done.webp"><img src="docs/screenshots/installer-done.webp" width="380" alt="Установка завершена"></a>

### Установка

Нужны Windows 10 или 11 (64-бит) и King of the Bridge из Steam. Больше ничего ставить не нужно.

1. **Скачайте установщик** `KotB_Russian_Beta_0.1.exe` на странице
   [релизов](https://github.com/Mahiron-hq/Russifier_King_of_the_bridge/releases). Берите самый верхний релиз
   и именно файл `.exe`, а не `Source code`.

2. **Закройте игру и запустите установщик.** Установщик не подписан платным сертификатом, поэтому Windows
   может показать окно «Windows защитил ваш компьютер». Нажмите **«Подробнее»**, затем
   **«Выполнить в любом случае»**.

3. **Выберите «Установить русификатор»,** примите лицензионное соглашение и проверьте папку игры.
   Обычный путь для Steam:

   ```
   C:\Program Files (x86)\Steam\steamapps\common\King of the Bridge
   ```

4. **Нажмите «Установить»** и дождитесь надписи «Готово!».

5. **Запустите игру.** Русский язык уже выбран. Сменить язык можно в игре: «Настройки» → «Текст» → «Язык».

Если установщик пишет «Нет прав на запись», игра стоит в защищённой папке. Запустите установщик от имени
администратора.

Подробная инструкция с картинками есть в
[руководстве Steam](https://steamcommunity.com/sharedfiles/filedetails/?id=3662724406).

#### Обновление

Скачайте новую версию и запустите её так же, как при установке: установщик сам заменит старую версию.
Альфа-версии 0.1–0.3 на BepInEx он тоже уберёт сам, удалять их вручную не нужно.

Если игра обновилась в Steam, а установщик пишет, что файл не совпадает ни с одной известной версией,
значит, нужна новая версия русификатора (если её нет, значит я либо этого не увидел и вы можете мне напомнить, либо я уже этим занимаюсь).

#### Удаление

Запустите установщик и выберите **«Удалить русификатор»**. Файлы игры вернутся к оригиналу, папка
`RussianMod_backup` удалится, язык переключится на английский. Не удаляйте `RussianMod_backup` вручную,
пока русификатор установлен: в ней лежат оригиналы.

#### Что меняется в папке игры

| Файл | Что с ним происходит |
|---|---|
| `King of the Bridge_Data/StreamingAssets/aa/catalog.json` | изменяется: в каталог добавляется русский язык |
| `King of the Bridge_Data/sharedassets0.assets` | изменяется: «Русский» в списке языков, кириллица в шрифте |
| `King of the Bridge_Data/Managed/Assembly-CSharp.dll` | изменяется: вызовы `KotbRussian.dll` |
| `King of the Bridge_Data/Managed/KotbRussian.dll` | добавляется: склонения, подгонка строк, оглавление, подпись в титрах |
| `King of the Bridge_Data/StreamingAssets/aa/StandaloneWindows64/localization-*-russian(ru)*` | добавляются: 4 файла с русскими таблицами и страницами книги |
| `King of the Bridge_Data/StreamingAssets/ru/` | добавляется: спрайты оглавления и моста, тексты достижений |
| `RussianMod_backup/` | добавляется: оригиналы изменённых файлов и запись об установке |

### Как это устроено

Русификатор собирается из файлов самой игры. В репозитории и в установщике нет ни одного файла игры
целиком: установщик хранит только разницу между оригиналом и переведённой версией.

```
 translations/, assets/              переводы, страницы книги, спрайты, шрифт
   │ tools/build_mod.py (UnityPy)
 переведённая копия игры             русская локаль в Addressables, таблицы, текстуры, шрифт
   │ mod/KotbPatcher (Mono.Cecil)    вызовы KotbRussian.dll в коде игры
   │ build-payload (Rust)
 payload.tar                         bsdiff-патчи и SHA-256 каждого файла
   │ installer (Rust, egui)
 KotB_Russian_Beta_0.1.exe           проверка, резервные копии, установка и откат
```

| Что | Где | Зачем |
|---|---|---|
| `translations/ru.json` | тексты | таблицы локализации, склонения, род фигур, достижения |
| `translations/images.json` | тексты на картинках | что написано на каждой странице и кнопке, для `docs/ПЕРЕВОД.md` |
| `assets/pages_ru` | 40 страниц книги правил | переведённые текстуры страниц |
| `assets/sprites_ru` | оглавление и мост | подписи 33 кнопок оглавления и надпись «ИЛИ» |
| `assets/fonts` | шрифты | `alagard-unicode-tmp` с кириллицей, `BubbleSans-Regular.otf` для надписей на страницах |
| `mod/KotbRussian` | C#, netstandard2.1 | склонения, подгонка строк, замена спрайтов, подпись в титрах |
| `mod/KotbPatcher` | C#, Mono.Cecil | вписывает вызовы `KotbRussian.dll` в `Assembly-CSharp.dll` |
| `tools` | Python | сборка мода, шрифтов, иконки, оглавления и `docs/ПЕРЕВОД.md` |
| `patchset` | Rust | формат патча, проверка версии игры, установка, удаление, откат |
| `installer` | Rust, egui | окно установщика в стиле игры |
| `scripts/build.ps1` | PowerShell | полная сборка установщика из установленной игры |

### Обратная связь и ошибки

Если вы нашли ошибку в переводе, у вас не получается установить русификатор или вы перевели бы
какую-то фразу иначе, напишите мне в телеграм-чате:
[t.me/mahiron_hq](https://t.me/mahiron_hq), или откройте
[issue](https://github.com/Mahiron-hq/Russifier_King_of_the_bridge/issues). Я с радостью прочитаю ваши
сообщения и внесу изменения.

### Конфиденциальность

Установщик работает без интернета и ничего никуда не отправляет. Он меняет только файлы в папке игры из
таблицы выше и хранит оригиналы в `RussianMod_backup`.

### Отказ от ответственности

Русификатор неофициальный и не связан с разработчиком игры. Игра King of the Bridge, её оригинальные
тексты и графика принадлежат их правообладателям.

---

## English

A Russian translation of [King of the Bridge](https://store.steampowered.com/app/2523120/) by the player
**lion.burmistrov, also known as Lev Burmistrov (also known as your Mahiron-hq)**.

Russian is built into the game's own localization system and shows up third in the settings, next to
English and Dutch. You can switch to it at any time, just like to the game's own languages. The installer
checks the game version, keeps the originals of the changed files and restores everything with one button.
Changes: [CHANGELOG.md](CHANGELOG.md).

### Contents

- [Status](#status)
- [What is translated](#what-is-translated)
- [Installer features](#installer-features)
- [Installation](#installation)
- [How it works](#how-it-works)
- [Feedback and bugs](#feedback-and-bugs)
- [Privacy](#privacy)
- [Disclaimer](#disclaimer)

### Status

**Beta 0.1.** The translation is complete: texts, dialogue, the rulebook with its table of contents, the
hand-drawn lettering on the pages and the achievements. It is a beta because the translation moved from a
BepInEx plugin to its own installer, and this way of installing is still young. If something goes wrong,
write to me, the links are [below](#feedback-and-bugs).

### What is translated

- **All game texts:** the troll's dialogue, menus and settings, hints, rule violations, the final cards and
  the credits.
- **The rulebook:** all 40 pages, the secret pages, the table of contents with 33 buttons and the "OR" sign
  on the bridge. Hand-drawn lettering is redrawn by hand.
- **Achievements:** names and descriptions inside the game.
- **Font:** the game's pixel font with Cyrillic, an ellipsis, guillemets and dashes. Lines that do not fit
  are scaled down, not wrapped.

<a href="docs/screenshots/game-troll.webp"><img src="docs/screenshots/game-troll.webp" width="380" alt="Troll dialogue in Russian"></a> <a href="docs/screenshots/game-rulebook.webp"><img src="docs/screenshots/game-rulebook.webp" width="380" alt="A rulebook page in Russian"></a>
<a href="docs/screenshots/game-settings.webp"><img src="docs/screenshots/game-settings.webp" width="380" alt="Russian in the game settings"></a> <a href="docs/screenshots/game-ending.webp"><img src="docs/screenshots/game-ending.webp" width="380" alt="Final credits"></a>

All translations are collected in one file: [docs/ПЕРЕВОД.md](docs/ПЕРЕВОД.md) (in Russian). It also lists
what is left in English and why.

### Installer features

- **Finds the game by itself** in the Steam libraries. If the game is somewhere else, you can pick the
  folder by hand.
- **Checks instead of hoping.** Before changing anything, the installer verifies the game files by SHA-256.
  If Steam has updated the game and the files differ, it touches nothing and tells you so.
- **Originals are kept** in the `RussianMod_backup` folder inside the game folder. If writing stops
  halfway, the installer returns the game to its original state.
- **Updates earlier versions,** including the BepInEx alpha versions: the alpha plugin is removed, and
  BepInEx with it if it holds no other mods.
- **Selects Russian right away** in the game settings, nothing else needs to be turned on.
- **Removal returns the game to the original** and switches the language in the settings back to English.
- **Works offline** and sends nothing anywhere.

<a href="docs/screenshots/installer-start.webp"><img src="docs/screenshots/installer-start.webp" width="380" alt="First installer page: install or remove the translation"></a> <a href="docs/screenshots/installer-license.webp"><img src="docs/screenshots/installer-license.webp" width="380" alt="License agreement"></a>
<a href="docs/screenshots/installer-folder.webp"><img src="docs/screenshots/installer-folder.webp" width="380" alt="Choosing the game folder, the game is found in Steam"></a> <a href="docs/screenshots/installer-done.webp"><img src="docs/screenshots/installer-done.webp" width="380" alt="Installation finished"></a>

### Installation

You need Windows 10 or 11 (64-bit) and King of the Bridge from Steam. Nothing else has to be installed.

1. **Download the installer** `KotB_Russian_Beta_0.1.exe` from the
   [releases](https://github.com/Mahiron-hq/Russifier_King_of_the_bridge/releases) page. Take the topmost
   release and the `.exe` file itself, not `Source code`.

2. **Close the game and run the installer.** The installer is not signed with a paid certificate, so
   Windows may show "Windows protected your PC". Click **"More info"**, then **"Run anyway"**.

3. **Choose "Установить русификатор" (Install),** accept the license agreement and check the game folder.
   The usual Steam path:

   ```
   C:\Program Files (x86)\Steam\steamapps\common\King of the Bridge
   ```

4. **Click "Установить" (Install)** and wait for "Готово!" (Done).

5. **Start the game.** Russian is already selected. You can change the language in the game: Settings →
   Text → Language.

If the installer says "Нет прав на запись" (no write access), the game is in a protected folder. Run the
installer as administrator.

A detailed guide with pictures is in the
[Steam guide](https://steamcommunity.com/sharedfiles/filedetails/?id=3662724406) (in Russian).

#### Updating

Download the new version and run it the same way as for installation: the installer replaces the old
version by itself. It also removes the BepInEx alpha versions 0.1–0.3, there is no need to delete them by
hand.

If the game was updated in Steam and the installer says that a file matches no known version, a new
version of the translation is needed (if there is none yet, either I have not noticed and you can remind
me, or I am already working on it).

#### Removal

Run the installer and choose **"Удалить русификатор" (Remove)**. The game files return to the original,
the `RussianMod_backup` folder is deleted and the language switches to English. Do not delete
`RussianMod_backup` by hand while the translation is installed: it holds the originals.

#### What changes in the game folder

| File | What happens to it |
|---|---|
| `King of the Bridge_Data/StreamingAssets/aa/catalog.json` | changed: Russian is added to the catalog |
| `King of the Bridge_Data/sharedassets0.assets` | changed: "Русский" in the language list, Cyrillic in the font |
| `King of the Bridge_Data/Managed/Assembly-CSharp.dll` | changed: calls into `KotbRussian.dll` |
| `King of the Bridge_Data/Managed/KotbRussian.dll` | added: declensions, line fitting, table of contents, credits line |
| `King of the Bridge_Data/StreamingAssets/aa/StandaloneWindows64/localization-*-russian(ru)*` | added: 4 files with the Russian tables and rulebook pages |
| `King of the Bridge_Data/StreamingAssets/ru/` | added: table of contents and bridge sprites, achievement texts |
| `RussianMod_backup/` | added: originals of the changed files and the install record |

### How it works

The translation is built from the game's own files. Neither the repository nor the installer contains any
complete game file: the installer stores only the difference between the original and the translated
version.

```
 translations/, assets/              translations, rulebook pages, sprites, font
   │ tools/build_mod.py (UnityPy)
 translated copy of the game         Russian locale in Addressables, tables, textures, font
   │ mod/KotbPatcher (Mono.Cecil)    calls into KotbRussian.dll in the game code
   │ build-payload (Rust)
 payload.tar                         bsdiff patches and the SHA-256 of every file
   │ installer (Rust, egui)
 KotB_Russian_Beta_0.1.exe           checks, backups, install and rollback
```

| What | Where | Why |
|---|---|---|
| `translations/ru.json` | texts | localization tables, declensions, piece genders, achievements |
| `translations/images.json` | texts on images | what is written on each page and button, for `docs/ПЕРЕВОД.md` |
| `assets/pages_ru` | 40 rulebook pages | translated page textures |
| `assets/sprites_ru` | table of contents and bridge | labels of the 33 table of contents buttons and the "OR" sign |
| `assets/fonts` | fonts | `alagard-unicode-tmp` with Cyrillic, `BubbleSans-Regular.otf` for the lettering on pages |
| `mod/KotbRussian` | C#, netstandard2.1 | declensions, line fitting, sprite replacement, credits line |
| `mod/KotbPatcher` | C#, Mono.Cecil | writes calls into `KotbRussian.dll` into `Assembly-CSharp.dll` |
| `tools` | Python | builds the mod, fonts, icon, table of contents and `docs/ПЕРЕВОД.md` |
| `patchset` | Rust | patch format, game version check, install, removal, rollback |
| `installer` | Rust, egui | installer window in the game's style |
| `scripts/build.ps1` | PowerShell | full build of the installer from the installed game |

### Feedback and bugs

If you found a mistake in the translation, cannot install it or would translate a phrase differently,
write to me in the Telegram chat: [t.me/mahiron_hq](https://t.me/mahiron_hq), or open an
[issue](https://github.com/Mahiron-hq/Russifier_King_of_the_bridge/issues). I will be glad to read your
messages and make changes.

### Privacy

The installer works offline and sends nothing anywhere. It changes only the game files listed in the table
above and keeps the originals in `RussianMod_backup`.

### Disclaimer

The translation is unofficial and not affiliated with the game's developer. King of the Bridge, its
original texts and graphics belong to their owners.

---

## License / Лицензия

- Русификатор / Translation: [CC BY-NC-SA 4.0](LICENSE)
- Альфа-версии 0.1–0.3 / Alpha versions 0.1–0.3: [Apache License 2.0](https://github.com/Mahiron-hq/Russifier_King_of_the_bridge/blob/alpha/LICENSE)
- Шрифты и библиотеки / Fonts and libraries: [NOTICE](NOTICE)

---

<div align="center">
<sub>Copyright © 2026 Lev Burmistrov (Mahiron-hq)</sub>
<br>
<sub>Mahiron.HQ@protonmail.com | <a href="https://t.me/mahiron_hq">t.me/mahiron_hq</a></sub>
</div>
