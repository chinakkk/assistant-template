# Интеграция: заметки в Obsidian на телефоне (бесплатно)

Все заметки ассистента — обычные файлы в твоём репозитории. Obsidian показывает их удобно: папки, ссылки между
людьми и заметками, граф. Правки с телефона тоже уходят в репозиторий, и ассистент их видит.

**Время:** 10 минут.

1. App Store → **Obsidian** → «Создать новое хранилище», имя `assistant-data`, **не** в iCloud.
2. Настройки → **Сторонние плагины** → включить → **Обзор** → найти **Git** → Установить → Включить.
3. Токен: GitHub → Settings → Developer settings → Fine-grained tokens → Generate new token → доступ только к
   `assistant-data`, **Contents: Read and write** (можно использовать токен из Быстрой команды).
4. Настройки плагина Git → **Authentication**: Username — логин GitHub, пароль — токен.
   Commit author: своё имя и почта.
5. Палитра команд (свайп вниз) → **Git: Clone an existing remote repo** →
   `https://github.com/<твой ник>/assistant-data.git` → папка — корень хранилища → глубина — пусто.
   Перезапусти Obsidian.
6. В настройках плагина: **Pull on startup** — вкл., **Auto commit-and-sync interval** — например 10 минут.

Если клонирование прошло, а Pull пишет «Authorization failed»: перезапусти Obsidian; не помогло —
**Git: Edit remotes** → `origin` → `https://<ник>:<токен>@github.com/<ник>/assistant-data.git`.

[← Назад к инструкции](../README.md)
