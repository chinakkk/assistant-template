# «Мозг» ассистента: Gemini или Claude

Ассистент работает на твоей подписке — так же, как ты пользуешься Gemini или Claude сам.

| | **Gemini** — аккаунт Google | **Claude** — подписка Claude |
|---|---|---|
| Подписка | Google AI Pro / Ultra (лимит 1500–2000 запросов в день); без подписки тоже работает — ~1000 в день | Claude Pro или Max |
| Компьютер | нужен один раз, на 5 минут | нужен один раз, на 5 минут |

Одна команда ассистенту — это несколько запросов (обычно 3–10).

## Gemini (вход Google-аккаунтом)

1. Установи **Node.js**: https://nodejs.org → большая кнопка **Download (LTS)** → установи как обычную программу.
2. Открой «Терминал» (Mac: Программы → Утилиты → Терминал; Windows: PowerShell) и выполни:
   ```
   npx -y @google/gemini-cli
   ```
   Выбери **Sign in with Google** → в браузере войди аккаунтом **с подпиской** Google AI Pro/Ultra (или любым
   своим, если подписки нет). Когда Gemini напишет, что готов, — введи `/quit`.
3. Скопируй файл входа:
   - Mac: `cat ~/.gemini/oauth_creds.json | pbcopy`
   - Windows (PowerShell): `Get-Content $HOME\.gemini\oauth_creds.json | Set-Clipboard`
4. В репозитории `assistant-data` → **Settings** → **Secrets and variables** → **Actions**:
   - **Secrets** → **New repository secret** → `GEMINI_OAUTH_CREDS`, вставь скопированное (текст в фигурных скобках `{…}`);
   - **Variables** → **New repository variable** → `AI_ENGINE` = `gemini`.

Если потом на этом компьютере выйти из Gemini (`/auth` → выйти), вход в GitHub тоже перестанет работать — повтори
шаги 2–4. Рабочий/учебный аккаунт Google может потребовать проект Google Cloud: тогда добавь секрет
`GOOGLE_CLOUD_PROJECT` с его ID.

**Без компьютера** можно на бесплатном ключе API (меньше лимит — ~250 запросов в день, и Google может использовать
запросы для улучшения моделей): https://aistudio.google.com/apikey → **Create API key** → секрет `GEMINI_API_KEY`
вместо `GEMINI_OAUTH_CREDS` (переменная `AI_ENGINE` = `gemini` — так же).

## Claude (подписка Claude Pro / Max)

1. На компьютере установи Claude Code: Mac / Linux — `curl -fsSL https://claude.ai/install.sh | bash`;
   Windows (PowerShell) — `irm https://claude.ai/install.ps1 | iex`.
2. Выполни `claude setup-token`, войди подпиской в браузере, скопируй токен `sk-ant-oat…`.
3. Секрет `CLAUDE_CODE_OAUTH_TOKEN` = этот токен. Переменную `AI_ENGINE` не создавай (или поставь `claude`).

## Переключиться

Добавь секрет нового «мозга» и поменяй переменную `AI_ENGINE`. Заметки и настройки остаются те же.

[← Назад к инструкции](../README.md)
