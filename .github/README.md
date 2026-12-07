# Голосовой ассистент

Говоришь iPhone «Привет, Siri, ассистент…» — ассистент делает дело и отвечает в Telegram. Заметки хранятся в
твоём закрытом репозитории и открываются в Obsidian. Улучшения общего кода приходят сами.

- [Что умеет](#что-умеет)
- [Подключение](#подключение-30-минут) — 30 минут, программировать не нужно
- [Интеграции](#интеграции) — напоминания, сообщения от твоего имени, Obsidian
- [Настройки и помощь](#настройки-и-помощь)

> 🤖 **Проще с нейросетью.** Открой [SETUP_FOR_AI.md](SETUP_FOR_AI.md) → «Copy raw file» (два квадратика справа
> сверху) → вставь в ChatGPT, Claude или Gemini и напиши «Помоги мне это настроить». Она проведёт по шагам.
> Ключи и токены в чат **не вставляй** — только в настройки GitHub.

## Что умеет

| Скажи | Что будет | Нужно |
|---|---|---|
| «Заметка: …», любая мысль | заметка в нужной папке | — |
| «У меня идея: …» | идея в список по категории | — |
| «Добавь в продукты молоко» | список-чеклист | — |
| «Запомни, что Маша любит пионы», «Что подарить маме?» | карточка человека, факты, дни рождения | — |
| «Добавь фильм Сияние», «Что посмотреть?» | фильмы по жанрам, сериалы, аниме | — |
| «Сохрани книгу Дюна», «Сохрани ссылку …» | закладки «на потом» | — |
| «Изучи, как работает блокчейн, кратко» | статья «на потом» | — |
| «В поездку взять палатку», «Создай папку Отпуск» | папки-проекты со списками | — |
| «Следи за долларом, сообщи, если вырастет на 5%» | слежение по расписанию, раз в день | — |
| «Что я просил вчера?» | ответ по журналу команд | — |
| «Напомни завтра в 17:00 …», «Что у меня на завтра?» | пуш-напоминание на телефон | [Todoist](docs/todoist.md) |
| «Напиши Маше, что я подхожу» | сообщение с твоего аккаунта Telegram | [Telegram](docs/telegram.md) |
| Читать и править заметки с телефона | хранилище Obsidian | [Obsidian](docs/obsidian.md) |

Полный каталог с описаниями: https://github.com/chinakkk/assistant/blob/main/addons/README.md

## Подключение (30 минут)

Понадобятся: iPhone, компьютер (один раз, на 5 минут), аккаунт GitHub, Telegram и «мозг» ассистента —
твоя подписка **Gemini** (Google AI Pro/Ultra; без подписки тоже работает, с меньшим лимитом) или **Claude**
(Pro/Max). [Подробнее и сравнение →](docs/engine.md)

**1. Репозиторий.** На этой странице: **Use this template** → **Create a new repository** → имя
`assistant-data` → обязательно **Private** → **Create repository**. Дальше всё — в новом репозитории.

**2. Вход в «мозг»** (ключ №1) — на компьютере:
- **Gemini:** установи Node.js (https://nodejs.org → Download LTS) → в «Терминале» `npx -y @google/gemini-cli`
  → **Sign in with Google** аккаунтом с подпиской → `/quit` → скопируй файл входа: Mac —
  `cat ~/.gemini/oauth_creds.json | pbcopy`, Windows — `Get-Content $HOME\.gemini\oauth_creds.json | Set-Clipboard`.
- **Claude:** `curl -fsSL https://claude.ai/install.sh | bash` (Windows: `irm https://claude.ai/install.ps1 | iex`),
  затем `claude setup-token` → скопируй `sk-ant-oat…`.

[Подробнее и вариант без компьютера →](docs/engine.md)

**3. Telegram-бот.** [@BotFather](https://t.me/BotFather) → `/newbot` → токен `123456:ABC…` (ключ №2).
Открой своего бота → **Start**. [@userinfobot](https://t.me/userinfobot) → твой **Id** (ключ №3).

**4. Секреты.** В репозитории: **Settings** → **Secrets and variables** → **Actions** → **New repository secret**:

| Name | Значение |
|---|---|
| `GEMINI_OAUTH_CREDS` (для Gemini) или `CLAUDE_CODE_OAUTH_TOKEN` (для Claude) | ключ №1 |
| `TELEGRAM_BOT_TOKEN` | ключ №2 |
| `TELEGRAM_CHAT_ID` | ключ №3 |

Для Gemini ещё: вкладка **Variables** → **New repository variable** → `AI_ENGINE` = `gemini`.

**5. Проверка.** **Actions** → (если спросит — «I understand my workflows, go ahead and enable them») →
**assistant** → **Run workflow** → `Создай заметку: проверка связи` → **Run workflow**. Через 1–2 минуты бот
ответит. Не ответил — [что делать](docs/troubleshooting.md).

**6. Токен для iPhone** (ключ №4). GitHub → аватарка → **Settings** → **Developer settings** → **Personal access
tokens** → **Fine-grained tokens** → **Generate new token**: доступ **Only select repositories** →
`assistant-data`; Permissions → **Contents: Read and write**; срок — максимальный → скопируй `github_pat_…`.

**7. Быстрая команда.** На iPhone открой https://www.icloud.com/shortcuts/d7f4cdec629b4f039789e045461f2b09 →
**Добавить команду** → открой её (**⋯**) и в действии «Получить содержимое URL» замени:
`ИМЯГИТХАБАККАУНТА` → свой ник GitHub; в **Заголовках** `ТУТ ВАШ ТОКЕН ГИТХАБ` → ключ №4 (должно получиться
`Bearer github_pat_…`). Ссылка не открывается — [собери вручную](docs/shortcut-manual.md).

Скажи «Привет, Siri, ассистент» → «Запомни, что я люблю пионы». Через 30–90 секунд бот ответит. **Готово!**
Удобный запуск: кнопка действия или Настройки → Универсальный доступ → Касание → Касание задней панели.

## Интеграции

Необязательно — подключай, что нужно:

- [**Напоминания с пушем (Todoist)**](docs/todoist.md) — 3 минуты, бесплатно.
- [**Сообщения людям от твоего имени (Telegram)**](docs/telegram.md) — 10 минут, нужен компьютер.
- [**Заметки в Obsidian на телефоне**](docs/obsidian.md) — 10 минут, бесплатно.
- [**Сменить «мозг»: Gemini ↔ Claude**](docs/engine.md)

## Настройки и помощь

- [Свои настройки](docs/settings.md): какие возможности включены, свои правила, свои жанры кино, стиль сообщений.
- [Если что-то не работает](docs/troubleshooting.md).
