# How to install HL Andreas

[English](#english) | [Русский](#русский)

## English

### WHAT YOU NEED
- **GRAND THEFT AUTO: SAN ANDREAS FOR PC, VERSION 1.0 US OR 1.01 EU.** The Steam / Rockstar Launcher versions (2.0 and
  later) and the Definitive Edition do not work.
- **HALF-LIFE**, installed (Steam or non-Steam).
- **ONLY FOR THE TRILOGY:** Opposing Force to play as Shephard, Blue Shift to play as Barney.
- **WINDOWS 10 OR 11.**

### DOWNLOAD
| Version | Heroes | File |
|---|---|---|
| [HL Andreas](https://github.com/gamefusion23/hl-andreas/releases/tag/v0.4.7) | Gordon | `HL-Andreas-0.5.2.zip` |
| [HL Andreas Trilogy](https://github.com/gamefusion23/hl-andreas/releases/tag/trilogy) | Gordon, Shephard, Barney | `HL-Andreas-Trilogy-0.5.2.zip` |

You need only one of them. The file is under **Assets** at the bottom of the page. Do not take "Source code": the mod
is not in it.

### INSTALL
1. Copy your saves first: `Documents\GTA San Andreas User Files`.
2. Right-click the ZIP, choose **Extract All**, and unpack it into a folder of its own, for example
   `Documents\HL Andreas`. Do not start the mod from inside the ZIP. You do not need to copy anything into the game
   folder.
3. Start `hlandreas.exe` (Trilogy: `HL Andreas Trilogy.exe`). Always start the game with this file.
4. If Windows shows "Windows protected your PC", click **More info**, then **Run anyway**: the file is new and not
   signed.
5. The mod looks for your games by itself. If it asks for a folder, choose:
   - San Andreas: the folder with `gta_sa.exe`;
   - Half-Life: the folder that has the `valve` folder in it (Steam: `steamapps\common\Half-Life`).
6. Start a new game or load your save.
7. On foot, press the key:
   - `]` - Gordon;
   - `\` - Shephard (Trilogy only);
   - `'` - Barney (Trilogy only).

   Press the same key again to go back to San Andreas.

### IF IT DOES NOT WORK
| Problem | What to do |
|---|---|
| "This gta_sa.exe is not supported" | Your San Andreas is another version. You need 1.0 US or 1.01 EU. |
| The antivirus removed `hlandreas.dll` or the exe | The mod loads a DLL into the game, and some antivirus programs warn about that. Compare the ZIP with the SHA-256 sum on the release page, then restore the file. |
| You chose the wrong folder | Delete `%LOCALAPPDATA%\HLAndreas\launcher.ini` and start the mod again. |
| The key does nothing | Be on foot, not in a vehicle, and check that you started the game with the mod's own exe. |
| Shephard or Barney cannot be chosen | His game was not found. Set `OpposingForceDir` or `BlueShiftDir` in `%LOCALAPPDATA%\HLAndreas\hlandreas.ini`. |
| The game crashes | Try without other mods (CLEO, Mod Loader, ENB, widescreen plugins). |

Still broken? [Report it here](https://github.com/gamefusion23/hl-andreas/issues/new?template=bug_report.yml) and
attach `%LOCALAPPDATA%\HLAndreas\hlandreas.log`. The log can show your Windows user name: blank it out first.

### UNINSTALL
Delete the mod's folder and `%LOCALAPPDATA%\HLAndreas`. The game folders were not changed.

## Русский

### ЧТО НУЖНО
- **GRAND THEFT AUTO: SAN ANDREAS ДЛЯ ПК, ВЕРСИЯ 1.0 US ИЛИ 1.01 EU.** Версии из Steam и Rockstar Launcher (2.0 и новее)
  и Definitive Edition не подходят.
- **HALF-LIFE**, установленная (Steam или не Steam).
- **ТОЛЬКО ДЛЯ ТРИЛОГИИ:** Opposing Force, чтобы играть за Шепарда, и Blue Shift, чтобы играть за Барни.
- **WINDOWS 10 ИЛИ 11.**

### СКАЧАТЬ
| Версия | Герои | Файл |
|---|---|---|
| [HL Andreas](https://github.com/gamefusion23/hl-andreas/releases/tag/v0.4.7) | Гордон | `HL-Andreas-0.5.2.zip` |
| [HL Andreas Trilogy](https://github.com/gamefusion23/hl-andreas/releases/tag/trilogy) | Гордон, Шепард, Барни | `HL-Andreas-Trilogy-0.5.2.zip` |

Нужна только одна из них. Файл лежит внизу страницы, в разделе **Assets**. «Source code» не скачивайте: мода там нет.

### УСТАНОВКА
1. Сначала скопируйте свои сохранения: `Документы\GTA San Andreas User Files`.
2. Нажмите на ZIP правой кнопкой, выберите **«Извлечь все»** и распакуйте в отдельную папку, например
   `Документы\HL Andreas`. Не запускайте мод прямо из архива. В папку игры ничего копировать не нужно.
3. Запустите `hlandreas.exe` (в трилогии `HL Andreas Trilogy.exe`). Всегда запускайте игру этим файлом.
4. Если появилось окно «Система Windows защитила ваш компьютер», нажмите **«Подробнее»**, затем **«Выполнить в любом
   случае»**: файл новый и без цифровой подписи.
5. Мод сам ищет игры. Если он попросит папку, выберите:
   - San Andreas: папку, где лежит `gta_sa.exe`;
   - Half-Life: папку, внутри которой есть папка `valve` (в Steam `steamapps\common\Half-Life`).
6. Начните новую игру или загрузите сохранение.
7. Когда персонаж стоит на ногах, нажмите клавишу:
   - `Ъ` (`]`) - Гордон;
   - `\` - Шепард (только в трилогии);
   - `Э` (`'`) - Барни (только в трилогии).

   Та же клавиша ещё раз вернёт обычную San Andreas.

### ЕСЛИ НЕ РАБОТАЕТ
| Проблема | Что делать |
|---|---|
| "This gta_sa.exe is not supported" | У вас другая версия San Andreas. Нужна 1.0 US или 1.01 EU. |
| Антивирус удалил `hlandreas.dll` или exe | Мод загружает DLL в игру, и некоторые антивирусы на это ругаются. Сверьте ZIP с суммой SHA-256 на странице релиза и восстановите файл. |
| Выбрали не ту папку | Удалите `%LOCALAPPDATA%\HLAndreas\launcher.ini` и запустите мод снова. |
| Клавиша не действует | Выйдите из машины и проверьте, что игра запущена через exe мода. |
| Нельзя выбрать Шепарда или Барни | Его игра не найдена. Укажите `OpposingForceDir` или `BlueShiftDir` в `%LOCALAPPDATA%\HLAndreas\hlandreas.ini`. |
| Игра вылетает | Попробуйте без других модов (CLEO, Mod Loader, ENB, широкоэкранные плагины). |

Не помогло? [Напишите сюда](https://github.com/gamefusion23/hl-andreas/issues/new?template=bug_report.yml) и приложите
`%LOCALAPPDATA%\HLAndreas\hlandreas.log`. В логе может быть имя вашего пользователя Windows: сотрите его перед отправкой.

### УДАЛЕНИЕ
Удалите папку мода и `%LOCALAPPDATA%\HLAndreas`. Папки игр мод не менял.
