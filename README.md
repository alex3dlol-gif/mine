# Контент для лаунчера (GitHub)

Сюда кладёте моды, шейдеры и ресурспаки. Лаунcher скачивает их по `manifest.json` с GitHub.

## Структура

```
content/
  manifest.json      ← список файлов (генерируется скриптом)
  mods/              ← .jar моды NeoForge
  shaders/           ← .zip шейдеры
  resourcepacks/     ← .zip ресурспаки
```

## Быстрый старт

1. Положите `.jar` в `mods/` (и при необходимости файлы в `shaders/`, `resourcepacks/`).
2. Укажите свой GitHub в `electron/main/constants.ts` (`CONTENT_REPO`) или через переменные окружения.
3. Сгенерируйте манифест:

```bash
node scripts/generate-manifest.mjs --owner ВАШ_НИК --repo shuekraft-mods
```

4. Создайте на GitHub **публичный** репозиторий (например `shuekraft-mods`).
5. Залейте содержимое папки `content/` в корень репозитория:

```bash
cd content
git init
git add .
git commit -m "Initial modpack"
git branch -M main
git remote add origin https://github.com/ВАШ_НИК/shuekraft-mods.git
git push -u origin main
```

6. Проверьте в браузере:

`https://raw.githubusercontent.com/ВАШ_НИК/shuekraft-mods/main/manifest.json`

7. Запустите лаунчер — моды подтянутся автоматически.

## Обновление модов

1. Добавьте/замените файлы в `mods/`.
2. Снова запустите `node scripts/generate-manifest.mjs ...`.
3. `git add . && git commit -m "Update mods" && git push`

Лаунчер при следующем запуске скачает новые файлы и удалит моды, которых больше нет в манифесте.

## Лимиты GitHub

- Один файл до **100 МБ** (рекомендуется до 50 МБ).
- Для очень больших файлов используйте Git LFS или отдельный хостинг.
