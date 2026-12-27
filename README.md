# Singularity Protocol — Modpack (`packwiz`)

Репозиторий сборки **Singularity Protocol** (**Minecraft 1.21.1**, **NeoForge `21.1.269`**).
В Git не хранятся `.jar`-файлы модов — только лёгкие метаданные `*.pw.toml`, скрипты `kubejs/` и конфиги `config/`.

## Работа с `packwiz`

Локальный бинарник лежит рядом в `..\tools\packwiz.exe` (для удобства можно добавить `E:\SingularityProtocol\tools` в `PATH` или вызывать напрямую).

Из папки `E:\SingularityProtocol\modpack`:

```powershell
# Добавить мод с Modrinth
..\tools\packwiz.exe modrinth add mekanism

# Добавить мод с CurseForge
..\tools\packwiz.exe curseforge add extended-crafting

# Подключить свежий релиз Core-мода по прямой ссылке с GitHub Releases
..\tools\packwiz.exe url add singularitycore https://github.com/<ORG>/<CORE_REPO>/releases/download/v0.1.0/singularitycore-0.1.0.jar

# Обновить все моды
..\tools\packwiz.exe update --all

# Пересчитать index.toml и pack.toml (обязательно перед коммитом!)
..\tools\packwiz.exe refresh
```

> **Важно:** CI (`.github/workflows/modpack-ci.yml`) проверяет, что `packwiz refresh` не меняет `index.toml` и `pack.toml`.
> При конфликте в `index.toml` после `git merge` / `git rebase` не правьте его вручную — примите любую сторону и выполните `packwiz refresh`.

## Структура для параллельной работы

- `kubejs/startup_scripts/` — регистрация кастомных предметов/блоков (нужен перезапуск).
- `kubejs/client_scripts/` — тултипы, скрытие/инфо в JEI и EMI.
- `kubejs/server_scripts/` — **строго по отдельным файлам на каждый мод** (`mekanism.js`, `ae2_qio.js`, `flux_networks.js`, `hnn_extra_hnn.js`, `draconic.js`, `ad_astra.js`, `extended_crafting.js`, `core_mod.js`), чтобы команда не конфликтовала в одном файле. Проверка в игре: `/reload`.
- `config/ftbquests/quests/chapters/` — каждая глава FTB Quests в отдельном `.snbt` файле (удобно делить по главам или править совместно на общем тестовом сервере через `/ftbquests editing_mode`).
- `config/paxi/datapacks/` — глобальные датапаки (например, кастомная дата-модель Chaos Guardian для HNN/ExtraHNN).

## Автообновление у команды (Prism Launcher)

1. Загрузите этот репозиторий на GitHub (например, `main`).
2. Скопируйте `E:\SingularityProtocol\tools\packwiz-installer-bootstrap.jar` в папку `.minecraft` вашего инстанса Prism Launcher (рядом с `options.txt`).
3. В Prism Launcher: **Edit Instance → Settings → Custom Commands → Pre-launch command**:

```text
"$INST_JAVA" -jar packwiz-installer-bootstrap.jar https://raw.githubusercontent.com/<ORG>/<MODPACK_REPO>/main/pack.toml
```

*(Можно также использовать ссылку на GitHub Pages или свой веб-хостинг.)*
После каждого пуша в `main` вся команда получает обновлённые моды, конфиги и скрипты при нажатии **Play**.

## Автосборка релизов

При пуше тега `v*` (например, `git tag v0.1.0; git push origin v0.1.0`) или ручном запуске workflow **Modpack CI** автоматически экспортируются:
- `SingularityProtocol.mrpack` (Modrinth)
- `SingularityProtocol-curseforge.zip` (CurseForge)
