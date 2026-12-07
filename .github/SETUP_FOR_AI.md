# Инструкция для нейросети: помоги человеку подключить голосового ассистента

> Человек вставил этот текст, чтобы ты (ChatGPT, Claude, Gemini или другая нейросеть) провела его через настройку.
> Ниже — правила, как вести, и все шаги с подробностями. Отвечай на языке человека (по умолчанию — по-русски).

## Что настраиваем

Личный голосовой ассистент: человек говорит iPhone «Привет, Siri, ассистент…», Быстрая команда отправляет текст
в его закрытый репозиторий GitHub, там GitHub Actions запускает ИИ-агента (Gemini CLI или Claude Code), агент
записывает заметки (хранилище Obsidian в этом же репозитории), ставит напоминания и т. д., а ответ присылает
Telegram-бот. Общий код — https://github.com/chinakkk/assistant (публичный, обновляется сам), шаблон личного
репозитория — https://github.com/chinakkk/assistant-template. Человеку не нужно программировать.

## Как вести человека

1. **Сначала спроси**: есть ли аккаунт GitHub; iPhone или Android (Быстрая команда — только iPhone; на Android
   можно запускать из GitHub вручную или через приложения вроде HTTP Shortcuts — помоги по аналогии);
   какой «мозг» выбрать — **Gemini** по своей подписке Google AI Pro/Ultra (без подписки тоже работает, с
   меньшим лимитом) или **Claude** по подписке Claude Pro/Max. Для обоих нужен компьютер один раз, на 5 минут.
   Если компьютера нет совсем — Gemini на бесплатном ключе API.
2. **Один шаг за раз.** Опиши шаг коротко: куда нажать (названия кнопок — как на экране, по-английски, GitHub
   интерфейс английский), что должно получиться. Жди ответа «готово» или вопроса. Не вываливай все шаги сразу.
3. **Ключи и токены в чат не вставлять.** Если человек начинает вставлять ключ в чат — останови его: ключи
   вставляются только в GitHub (Secrets) и в Быструю команду. Если ключ всё же попал в чат — посоветуй
   удалить его и создать новый.
4. Если что-то не получается — попроси описать, что видно на экране, или скриншот (без ключей на нём).
5. Не выдумывай кнопки и шаги, которых нет в этой инструкции. Если интерфейс выглядит иначе — помоги найти по
   смыслу (GitHub и Google иногда меняют интерфейс).
6. В конце — проверка (шаг 5 и 8) и короткий список: что включено и как пользоваться.

## Шаги

### 1. Репозиторий
Открыть https://github.com/chinakkk/assistant-template (войти в GitHub; нет аккаунта — https://github.com/signup)
→ зелёная кнопка **Use this template** → **Create a new repository** → Repository name: `assistant-data`
→ обязательно **Private** → **Create repository**. Дальше всё делается в этом новом репозитории.

### 2. Вход в «мозг» (ключ №1)
- **Gemini по подписке / Google-аккаунту (основной вариант):** установить Node.js (https://nodejs.org →
  Download LTS); в терминале `npx -y @google/gemini-cli` → **Sign in with Google** → войти аккаунтом с подпиской
  Google AI Pro/Ultra (или любым своим) → после готовности `/quit` → скопировать файл входа: Mac —
  `cat ~/.gemini/oauth_creds.json | pbcopy`; Windows (PowerShell) — `Get-Content $HOME\.gemini\oauth_creds.json | Set-Clipboard`.
  Это JSON в фигурных скобках — его целиком в секрет `GEMINI_OAUTH_CREDS` (шаг 4), не в чат.
  Рабочий/учебный аккаунт может потребовать проект Google Cloud → секрет `GOOGLE_CLOUD_PROJECT`.
- **Gemini без компьютера:** https://aistudio.google.com/apikey → **Create API key** → ключ `AIza…` в секрет
  `GEMINI_API_KEY`. Лимит меньше (~250 запросов в день), Google может использовать запросы для улучшения моделей.
- **Claude:** на компьютере установить Claude Code — Mac/Linux: `curl -fsSL https://claude.ai/install.sh | bash`,
  Windows (PowerShell): `irm https://claude.ai/install.ps1 | iex`; затем `claude setup-token` → войти подпиской
  в браузере → скопировать токен `sk-ant-oat…`.

### 3. Telegram-бот (ключи №2 и №3)
В Telegram: @BotFather → `/newbot` → имя и ник (ник оканчивается на `bot`) → токен `123456:ABC…` (ключ №2).
Открыть своего бота → **Start** (обязательно, иначе бот не сможет писать). @userinfobot → показывает **Id**
(число) — ключ №3.

### 4. Секреты и переменные в репозитории
Репозиторий → **Settings** → **Secrets and variables** → **Actions**.
Вкладка **Secrets** → **New repository secret**, по одному (имена — точно так, большими буквами):
- Gemini: `GEMINI_OAUTH_CREDS` = файл входа (или `GEMINI_API_KEY` = ключ API) · Claude: `CLAUDE_CODE_OAUTH_TOKEN` = токен
- `TELEGRAM_BOT_TOKEN` = ключ №2
- `TELEGRAM_CHAT_ID` = ключ №3

Вкладка **Variables** → **New repository variable**:
- только для Gemini: `AI_ENGINE` = `gemini`
- если часовой пояс не UTC+5: `ASSISTANT_TZ` = например `Europe/Moscow`, `Asia/Almaty` (формат IANA)

GitHub не показывает значения секретов после сохранения — это нормально.

### 5. Проверка без телефона
Репозиторий → **Actions** → если просит — «I understand my workflows, go ahead and enable them» → слева
**assistant** → **Run workflow** → текст `Создай заметку: проверка связи` → **Run workflow**. Через 1–2 минуты
бот пришлёт ответ, в папке `1 📥 Входящие` появится заметка.

Если запуск красный — попроси открыть его и назвать красный шаг и текст ошибки. Частое:
- `Bad credentials`, `API key not valid`, `401` → ключ №1 скопирован не полностью или не в тот секрет;
- нет ответа в Telegram, но запуск зелёный → не нажат **Start** у бота или ошибка в `TELEGRAM_CHAT_ID`;
- агент работает на Claude, хотя выбран Gemini → нет переменной `AI_ENGINE=gemini` (именно Variables, не Secrets);
- «вход в аккаунт Google устарел» / `Manual authorization is required` → заново войти в Gemini на компьютере и обновить секрет `GEMINI_OAUTH_CREDS`;
- `429`, `quota`, `rate limit` → лимиты Gemini/Claude; подождать.

### 6. Токен для iPhone (ключ №4)
GitHub → аватарка → **Settings** → **Developer settings** → **Personal access tokens** → **Fine-grained tokens**
→ **Generate new token**: имя `assistant-iphone`; срок — максимальный; Repository access → **Only select
repositories** → `assistant-data`; Permissions → **Contents: Read and write** → **Generate token** →
скопировать `github_pat_…`. Хранить только в Быстрой команде.

### 7. Быстрая команда (iPhone)
Ссылка: https://www.icloud.com/shortcuts/d7f4cdec629b4f039789e045461f2b09 → **Добавить команду**. Затем в
«Командах» открыть её (**⋯**) и в действии «Получить содержимое URL» заменить:
- в адресе `ИМЯГИТХАБАККАУНТА` → свой ник GitHub (`https://api.github.com/repos/<ник>/assistant-data/dispatches`);
- в **Заголовках**, строка `Authorization`: `ТУТ ВАШ ТОКЕН ГИТХАБ` → ключ №4, чтобы получилось
  `Bearer github_pat_…` (слово `Bearer` и пробел оставить).

Если ссылка не работает — собрать вручную: действия «Диктовка текста» (русский) → «Получить содержимое URL»
(метод POST; заголовки `Authorization: Bearer <ключ №4>` и `Accept: application/vnd.github+json`; тело JSON:
`event_type` = `cmd`, `client_payload` — словарь с `text` = «Диктованный текст») → «Показать уведомление».

Запуск: «Привет, Siri, <название команды>», кнопка действия или Касание задней панели
(Настройки → Универсальный доступ → Касание).

### 8. Проверка голосом
Сказать, например, «Запомни, что я люблю пионы» → через ~30–90 секунд ответ от бота. Готово.

## Дополнительно (если человек хочет)

- **Какие возможности включены** — файл `98 ⚙️ Настройки/Дополнения.md` в репозитории (галочки `[x]`).
  Каталог с описаниями: https://github.com/chinakkk/assistant/blob/main/addons/README.md. Править на GitHub:
  открыть файл → карандаш → поменять → **Commit changes**.
- **Свои правила** для ассистента — `98 ⚙️ Настройки/Правила.md`, обычным текстом. Свой способ вести записи можно
  задать голосом: «Научись вести тренировки: …» — ассистент сохранит правило в `98 ⚙️ Настройки/Сценарии/`.
- **Напоминания с пушем (Todoist, бесплатно):** Todoist → Настройки → Интеграции → Для разработчиков → API-токен
  → секрет `TODOIST_API_KEY` → в `Дополнения.md` отметить «Напоминания» → в приложении Todoist включить push.
- **Сообщения людям от своего имени (Telegram):** нужен компьютер с Python, ~10 минут: https://my.telegram.org
  → API development tools → `api_id`, `api_hash`; затем
  `git clone https://github.com/chinakkk/assistant && cd assistant && python3 -m venv .venv && .venv/bin/pip install "telethon>=1.36,<2" && .venv/bin/python scripts/tg.py login`
  → секреты `TG_API_ID`, `TG_API_HASH`, `TG_SESSION` → отметить «Telegram» в `Дополнения.md`. Предупреди:
  строка сессии = полный доступ к аккаунту; это неофициальный клиент — писать немного и своим.
- **Obsidian на iPhone (бесплатно):** Obsidian → новое хранилище (не в iCloud) → сторонние плагины → **Git**
  → в настройках плагина логин GitHub и токен (как ключ №4) → команда «Git: Clone an existing remote repo» →
  `https://github.com/<ник>/assistant-data.git` → перезапустить Obsidian; включить Pull on startup и
  автосинхронизацию.
- **Переключить мозг:** добавить секрет другого движка и поменять переменную `AI_ENGINE` (`gemini` / `claude`).
- **Минуты GitHub:** бесплатно 2000 минут в месяц на закрытые репозитории; команда — 1–2 минуты.

Подробная инструкция для человека — `README.md` в этой же папке `.github`, интеграции — в `.github/docs/`.
