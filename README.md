<!-- NEORU_EN_START -->
[Русский ↓](#user-content-ru) · [English Showcase](https://neoru-droid.github.io/en/games/probably-stolen/)

# Probably Stolen - Pawn Terminal Mod Menu v1.0 [EN / RU]

In-game mod menu (`Mods/NeoruPawnTerminal`), dynamic Cheat Engine table (`.CT`, `+18`), and optional Rich Start save file for **Probably Stolen** (tested on patch `0.46D` / `VERSION 100-REV13`, Steam build `26525552`). Built as a native plugin for the game's own ModLoader with instant `RU / EN` language switching in the header. Support on [Boosty](https://boosty.to/cd_tixo) is completely voluntary.

**[Video demo, screenshots & download on the Showcase](https://neoru-droid.github.io/en/games/probably-stolen/)**

Mirror: [GitHub Releases](https://github.com/neoru-droid/probably-stolen-mod-ru/releases/latest) · Optional support & patch alerts: [Boosty](https://boosty.to/cd_tixo/posts/24e80506-871d-4223-887a-0b25a9d9389a)

Included packages:
- **`ProbablyStolen-PawnTerminal-Mod-v1.0.zip`**: native `Mods/` plugin (`NeoruPawnTerminal.dll`, `manifest.xml`, `install-steamdeck.sh`, `README_EN.txt`, `README_RU.txt`).
- **`ProbablyStolen_RU_v1.0.CT`** / **`ProbablyStolen-CheatTable-RU-v1.0.zip`**: Cheat Engine 7.5+ dynamic Unity Mono table (`+18` bilingual RU / EN scripts with clean rollback).
- **`ProbablyStolen-Save-RichStart-RU-v1.0.zip`**: optional early-day save (`500,000 Credits`, `1,500 Wild Favor`, starting debt cleared, zero Security evidence, Luck `100`).

![Pawn Terminal v1.0 - Live Deal X-Ray Visor with VIP customer at the counter](docs/screenshots/01_xray_live_en.png)

## Features

- **Live Deal X-Ray Visor (`F2`)**: draggable corner HUD showing the client's hidden budget, live markup chance, Augment and Wanted alerts, sting operation warning, exact Appraisal Service value, and 1-click actions (`100% Deal`, `Launder All`, `Reveal All`, `Repair`).
- **Shop & Economy**: add or freeze Credits (`+1,000` / `+10,000` / `+100,000`), add Wild Favor, clear starting debt, free rent and power, `100%` markup and blackmail chance, hide flaws from clients, client budget multiplier (`x1..x5`), retail markup bonus, zero Security evidence, combat invincibility, heal wounds and addictions, Luck `100`, No Game Over, No Night Hazards, Infinite Safe Scavenging, and native save slot backup.
- **Underground Item Workbench**: inspect items across Front Counter, Inventory, Showcase, and Stash; strip `Stolen` heat, clear defects and wear, multiply value or stack size, clone items, expand storage tabs, and spawn expansion kits.
- **Item Catalog & Crafting**: 507 items with native pixel sprites, RU/EN search, category filters, favorites, instant spawn to Front Counter / Inventory / Showcase, and 1-click crafting recipes.
- **Station, Wild Network & Factions**: summon VIP, Supplier, Gun Buyer, Appraisal, Barter, or Wanted clients; freeze Security inspections; instant machines (`1 tick` and `Finish Machines`); trigger station afterhour events; unlock all 35 Wild Network upgrades, Master Appraiser rank, Exchange permit, faction controls, and today's winning lottery number.
- **Presets & Clean Reset**: 1-click `Comfort`, `Tycoon`, and `Ghost (0 Heat)` presets plus `Alt+0` full reset, `80% / 100% / 125%` UI scale for Steam Deck and 4K, and `L3 + R3` gamepad toggle.
- **Cheat Engine Table (`.CT v1.0`, `+18`)**: credits freeze/add, Wild Favor, free rent and zero debt, `+50%` markups, `100%` bargain bonus, `1000+` store attractiveness, `50,000` counter client budget, zero evidence/inspections, safe nights, no wounds/withdrawal, Luck `100` + infinite scavenging, all 8 factions `+200`, Master Appraiser, permits/vending/shooting unlock, and Endless/F9 Dev Panel.

## Screenshots

| Live Deal X-Ray Visor & VIP Customer | Shop & Economy Tab (Tycoon Preset) |
| :---: | :---: |
| ![Live Deal X-Ray Visor over live counter](docs/screenshots/01_xray_live_en.png) | ![Pawn Terminal Shop and Economy tab](docs/screenshots/02_shop_en.png) |

| Underground Item Workbench | 507-Item Catalog & Crafting Recipes |
| :---: | :---: |
| ![Underground Item Workbench with live inventory](docs/screenshots/03_workbench_en.png) | ![Catalog with native pixel sprites and recipes](docs/screenshots/04_catalog_en.png) |

| Station Director & 35 Wild Upgrades | Cheat Engine Table v1.0 (+18) |
| :---: | :---: |
| ![Station Director and Wild Network upgrades](docs/screenshots/05_station_wild_en.png) | ![Cheat Engine table v1.0 over live shop with 427259 credits](docs/screenshots/ce_01_table_live.png) |

| Counter Client Budget 50,000 (.CT) | Rich Start Save (500,000 Credits, Vanilla) |
| :---: | :---: |
| ![Rich counter client 50000 budget from Cheat Engine table](docs/screenshots/ce_02_rich_client_50k.png) | ![Rich Start save with 500000 credits on wall ledger](docs/screenshots/save_01_customer_500k.png) |

## Install

### Mod Menu (Windows)
1. Download `ProbablyStolen-PawnTerminal-Mod-v1.0.zip` from [GitHub Releases](https://github.com/neoru-droid/probably-stolen-mod-ru/releases/latest).
2. Extract the archive and copy the `Mods` folder into your `Probably Stolen` game folder (next to `Probably Stolen.exe`).
3. Launch the game, open the built-in **Mods** menu, enable **Pawn Terminal**, and restart the game.
4. Press `F1` (or `L3 + R3` on gamepad / Steam Deck) to open the terminal, `F2` to toggle the X-Ray visor, and `Alt+0` to reset active modes.

### Mod Menu (Steam Deck / Linux)
1. Extract `ProbablyStolen-PawnTerminal-Mod-v1.0.zip` and run `sh install-steamdeck.sh`.
2. Enable **Pawn Terminal** in the in-game **Mods** menu and restart.
3. To uninstall: `sh install-steamdeck.sh --uninstall` (or delete `Mods/NeoruPawnTerminal`).

### Cheat Engine Table (`.CT`)
1. Launch the game and load your shop save.
2. Open `ProbablyStolen_RU_v1.0.CT` in Cheat Engine 7.5+ and attach to `Probably Stolen.exe`.
3. Enable only the scripts you need one by one (do not press `Ctrl+A`).

### Rich Start Save (Optional)
1. Close the game, press `Win+R`, paste `%USERPROFILE%\AppData\LocalLow\Questing Goose Studio\Probably Stolen\`, and press Enter (create the folder if it does not exist yet) to back up your current saves.
2. Download `ProbablyStolen-Save-RichStart-RU-v1.0.zip` and copy `save_0.es3` and `saves_index.es3` into that folder.
3. Launch the game and load Slot #1 (Day 9, `500,000 Credits`, `1,500 Wild Favor`, `0` debt, `0` evidence).

## VirusTotal & SHA-256

| File | Result | SHA-256 | Report |
| :--- | :---: | :--- | :--- |
| `ProbablyStolen-PawnTerminal-Mod-v1.0.zip` | 0 / 65 | `7c02fe60f234150364d43e42fee9f92a61c85f10ebb42d835f6d4be027ffaec5` | [Open](https://www.virustotal.com/gui/file/7c02fe60f234150364d43e42fee9f92a61c85f10ebb42d835f6d4be027ffaec5) |
| `NeoruPawnTerminal.dll` (inside mod ZIP) | 0 / 69 | `6b41c335f12b0106a7f4f0ccd2f46d67b79251ad102216a0e2afff7e6c4005ed` | [Open](https://www.virustotal.com/gui/file/6b41c335f12b0106a7f4f0ccd2f46d67b79251ad102216a0e2afff7e6c4005ed) |
| `ProbablyStolen-Save-RichStart-RU-v1.0.zip` | 0 / 63 | `758d64f497eaacefbcc2f94a1362e1f33c4e3a547acac1258966b8b2223c56ee` | [Open](https://www.virustotal.com/gui/file/758d64f497eaacefbcc2f94a1362e1f33c4e3a547acac1258966b8b2223c56ee) |
| `ProbablyStolen_RU_v1.0.CT` | 0 / 59 | `3baf2158bbbcfc67f4c74bd071a10bae242b54fc87b43b6b50fb9499a1419c01` | [Open](https://www.virustotal.com/gui/file/3baf2158bbbcfc67f4c74bd071a10bae242b54fc87b43b6b50fb9499a1419c01) |
| `ProbablyStolen-CheatTable-RU-v1.0.zip` | 0 / 64 | `0aba4eae4812cb26670efba9f164d9c1368df87a4a6bf7d2d18e805c8cbf55b0` | [Open](https://www.virustotal.com/gui/file/0aba4eae4812cb26670efba9f164d9c1368df87a4a6bf7d2d18e805c8cbf55b0) |

## Links

- [GitHub Releases](https://github.com/neoru-droid/probably-stolen-mod-ru/releases/latest)
- [Game page with live demo video and screenshots](https://neoru-droid.github.io/en/games/probably-stolen/)
- [Boosty (voluntary support)](https://boosty.to/cd_tixo)

Author: **neoru-droid**
<!-- NEORU_EN_END -->

---

<a id="user-content-ru"></a>

# Probably Stolen - Мод-меню «Терминал Скупщика» v1.0 [EN / RU]

Сделал внутриигровое мод-меню для **Probably Stolen** (проверено на патче `0.46D` / `VERSION 100-REV13`, сборка Steam `26525552`), динамическую таблицу Cheat Engine (`.CT`, `+18`) и отдельное стартовое сохранение «Богатый старт». Мод работает как штатный плагин через встроенную папку `Mods` самой игры, язык `RU / EN` переключается прямо в шапке. Поддержка на [Boosty](https://boosty.to/cd_tixo) добровольная.

**[Видео-демо, скриншоты и файлы на витрине](https://neoru-droid.github.io/games/probably-stolen/)**

Зеркало: [GitHub Releases](https://github.com/neoru-droid/probably-stolen-mod-ru/releases/latest) · Обновления и поддержка: [Boosty](https://boosty.to/cd_tixo/posts/24e80506-871d-4223-887a-0b25a9d9389a) · [Telegram @neoru_droid](https://t.me/neoru_droid)

В [GitHub Releases](https://github.com/neoru-droid/probably-stolen-mod-ru/releases/latest) лежат файлы:
- `ProbablyStolen-PawnTerminal-Mod-v1.0.zip` - мод-меню «Терминал Скупщика» (Windows и Steam Deck / Linux).
- `ProbablyStolen_RU_v1.0.CT` и `ProbablyStolen-CheatTable-RU-v1.0.zip` - таблица Cheat Engine 7.5+ (`+18` динамических скриптов с откатом).
- `ProbablyStolen-Save-RichStart-RU-v1.0.zip` - стартовое сохранение (`500 000` кредитов, `1 500` Wild Favor, без долга и улик).

![Терминал Скупщика v1.0 - Кибер-визор сделки с VIP-клиентом у прилавка](docs/screenshots/01_xray_live_ru.png)

## Что умеет «Терминал Скупщика»

- **Живой Кибер-визор сделки (`F2`):** перетаскиваемая панель в углу экрана показывает скрытый бюджет клиента, реальный шанс торга, метки Аугментов и Розыска, предупреждение о контрольной закупке, точную оценку Appraisal Service и кнопки в один клик (`100% сделка`, `Отмыть всё`, `Вскрыть всё`, `Ремонт`).
- **Ломбард и экономика:** выдача и заморозка кредитов, Wild Favor, закрытие ипотеки и бесплатная аренда, `100%` шанс наценки и шантажа, скрытие дефектов от покупателей, множитель бюджета клиентов (`x1..x5`), бонус розничной наценки, чистое досье Security, неуязвимость, лечение ран и ломки, удача `100`, защита от Game Over, спокойные ночи без краж и вандализма, бесконечная безопасная свалка и бэкап слота.
- **Подпольный верстак предметов:** осмотр вещей на прилавке, в инвентаре, витрине и тайнике; снятие статуса «Краденое», очистка дефектов и потёртости, клонирование, изменение цены и стека, добавление вкладок склада.
- **Каталог и Крафт:** 507 предметов с родными пиксельными иконками, поиском на русском и английском (с учётом ё/е), фильтрами, избранным, выдачей на прилавок, в инвентарь или витрину и справочником рецептов крафта.
- **Станция, Сеть Wild и фракции:** призыв VIP, поставщиков, оружейников, оценщиков, бартера и разыскиваемых, заморозка инспекций, мгновенные станки, запуск ночных событий станции, все 35 апгрейдов Сети Wild, ранг Мастера-оценщика, биржа, управление фракциями и сегодняшний номер лотереи.
- **Пресеты и сброс:** пресеты `Комфорт`, `Магнат` и `Призрак`, сброс всех режимов по `Alt+0`, масштаб `80% / 100% / 125%` под Steam Deck и 4K, открытие с геймпада по `L3 + R3`.
- **Таблица Cheat Engine (`.CT v1.0`, `+18`):** заморозка и выдача кредитов, Wild Favor, аренда и долги = 0, наценки `+50%`, `100%` торг, привлекательность `1000+`, богатый клиент у прилавка (`50 000`), ноль улик и 99 дней до инспекции, безопасные ночи, без ран и ломки, удача `100%` и бесконечная свалка, все 8 фракций `+200`, ранг Мастера-оценщика, лицензии/вендинг/стрельба и панель `F9`.

## Скриншоты

| Кибер-визор сделки и VIP-клиент | Вкладка «Ломбард» и пресет «Магнат» |
| :---: | :---: |
| ![Кибер-визор сделки с VIP-клиентом](docs/screenshots/01_xray_live_ru.png) | ![Вкладка Ломбард в Терминале Скупщика](docs/screenshots/02_shop_ru.png) |

| Подпольный верстак предметов | Каталог 507 предметов и крафт |
| :---: | :---: |
| ![Подпольный верстак с инвентарём](docs/screenshots/03_workbench_ru.png) | ![Каталог предметов с пиксельными иконками](docs/screenshots/04_catalog_ru.png) |

| Режиссёр клиентов и 35 апгрейдов Wild | Таблица Cheat Engine v1.0 (+18) |
| :---: | :---: |
| ![Вкладка Станция и Сеть Wild](docs/screenshots/05_station_wild_ru.png) | ![Таблица Cheat Engine поверх живого магазина с 427259 кредитов](docs/screenshots/ce_01_table_live.png) |

| Богатый клиент 50 000 (.CT) | Сохранение «Богатый старт» (500 000 кредитов) |
| :---: | :---: |
| ![Бюджет клиента 50000 кредитов после скрипта .CT](docs/screenshots/ce_02_rich_client_50k.png) | ![Стартовое сохранение с 500000 кредитов на табло](docs/screenshots/save_01_customer_500k.png) |

## Установка и удаление

### Мод-меню на Windows
1. Скачай `ProbablyStolen-PawnTerminal-Mod-v1.0.zip` из [GitHub Releases](https://github.com/neoru-droid/probably-stolen-mod-ru/releases/latest).
2. Распакуй архив и скопируй папку `Mods` в папку с игрой (рядом с `Probably Stolen.exe`).
3. Запусти игру, зайди во встроенное меню **«Модификаторы»** / **«Моды»**, включи **«Терминал Скупщика»** и перезапусти игру.
4. Нажми `F1` (или `L3 + R3` на геймпаде), чтобы открыть терминал, `F2` для X-Ray визора и `Alt+0` для сброса режимов. Удаляется обычным удалением папки `Mods\NeoruPawnTerminal`.

### Мод-меню на Steam Deck / Linux
1. Распакуй архив и выполни `sh install-steamdeck.sh`.
2. Включи мод во встроенном меню **«Модификаторы»** и перезапусти игру. Удаление: `sh install-steamdeck.sh --uninstall`.

### Таблица Cheat Engine (`.CT`)
1. Запусти игру и загрузи сохранение в магазине.
2. Открой `ProbablyStolen_RU_v1.0.CT` в Cheat Engine 7.5+ и выбери процесс `Probably Stolen.exe`.
3. Включай нужные пункты по одному, не выделяя всю таблицу через `Ctrl+A`.

### Стартовое сохранение «Богатый старт» (по желанию)
1. Закрой игру, нажми `Win+R`, вставь `%USERPROFILE%\AppData\LocalLow\Questing Goose Studio\Probably Stolen\` и нажми Enter (создай папку, если её ещё нет), затем сделай копию текущих файлов.
2. Распакуй `ProbablyStolen-Save-RichStart-RU-v1.0.zip` и скопируй `save_0.es3` и `saves_index.es3` в эту папку с заменой.
3. Запусти игру и загрузи слот #1 (День 9, `500 000` кредитов, `1 500` Wild Favor, долг закрыт, `0` улик).

## Ссылки

- [Скачать в GitHub Releases](https://github.com/neoru-droid/probably-stolen-mod-ru/releases/latest)
- [Страница игры с видео-демо и скриншотами](https://neoru-droid.github.io/games/probably-stolen/)
- [Telegram @neoru_droid - обновления и фиксы под патчи](https://t.me/neoru_droid)
- [Поддержать проект на Boosty (добровольно)](https://boosty.to/cd_tixo)
