# «Мозг» ассистента: Gemini или Claude

| | **Gemini** (Google) | **Claude** (Anthropic) |
|---|---|---|
| Стоимость | бесплатно (ключ Google AI Studio), есть дневные лимиты | подписка Claude Pro или Max |
| Компьютер | не нужен | нужен один раз, на 5 минут |
| Качество | хорошее | лучше всего справляется со сложными командами |

## Gemini

1. https://aistudio.google.com/apikey → войти Google-аккаунтом → **Create API key** → скопировать `AIza…`.
2. Секрет `GEMINI_API_KEY` = этот ключ.
3. Вкладка **Variables** → переменная `AI_ENGINE` = `gemini`.

Google может использовать запросы бесплатного тарифа для улучшения своих моделей: не диктуй ассистенту пароли и
то, что совсем не хочешь отдавать. Можно задать модель переменной `GEMINI_MODEL` (по умолчанию — автоматический
выбор Gemini CLI).

## Claude

1. На компьютере установи Claude Code: Mac / Linux — `curl -fsSL https://claude.ai/install.sh | bash`;
   Windows (PowerShell) — `irm https://claude.ai/install.ps1 | iex`.
2. Выполни `claude setup-token`, войди подпиской в браузере, скопируй токен `sk-ant-oat…`.
3. Секрет `CLAUDE_CODE_OAUTH_TOKEN` = этот токен. Переменную `AI_ENGINE` удали или поставь `claude`.

Ассистент расходует лимиты подписки: обычная команда — как одно короткое сообщение в Claude.

## Переключиться

Добавь секрет нового «мозга» и поменяй переменную `AI_ENGINE`. Заметки и настройки остаются те же.

[← Назад к инструкции](../README.md)
