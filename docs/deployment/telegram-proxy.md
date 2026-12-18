# Telegram через Xray: KOTOKOD

Актуализация 2026-12-08. Исходный код и локальные файлы проверены; состояние VPS
ниже приведено по заданию владельца, без подключения к production.
Это инструкция для согласованного обслуживания, а не разрешение на деплой.

## Рабочая схема Worker и Xray

Клиенты CRM и процесса бота обращаются к relay по внутреннему
`TELEGRAM_API_BASE`. Relay вызывает `getMe` на Worker напрямую. Если проверка
не прошла, следующий вызов Bot API идёт через HTTP-прокси Xray к
`https://api.telegram.org`. Успех проверки кешируется на 15 секунд, отказ —
на 30 секунд. После восстановления Worker автоматически становится основным.

Worker должен принимать путь `/bot<token>/<method>` только для своего
`BOT_TOKEN` и пересылать запрос с исходным методом и телом на
`api.telegram.org`. Храните `BOT_TOKEN` как секрет Cloudflare, отдельно
для каждой платформы. Запрос с фиктивным токеном должен вернуть 404. При
ротации обновите токен CRM, бота и Worker, затем пересчитайте SHA-256 токена
для relay и перезапустите затронутые процессы.

Настройки relay задаются переменными `TELEGRAM_RELAY_WORKER` (HTTPS origin
своего Worker), `TELEGRAM_RELAY_VPN` (HTTP-адрес Xray),
`TELEGRAM_RELAY_TOKEN_SHA256` и `TELEGRAM_RELAY_LISTEN` (по умолчанию loopback,
порт 18089). Прямой клиент Worker игнорирует proxy-переменные процесса.
VPN использует явно заданный прокси. В `NO_PROXY` клиентов включите локальный
адрес relay, а в Docker также имя его сервиса.

При транспортной ошибке или 5xx Worker relay помечает маршрут недоступным для
следующего запроса. Текущий вызов повторно не отправляется внутри relay:
после таймаута результат отправки может быть неизвестен. Политика повторов
в CRM действует отдельно. Polling ведёт тот же процесс бота, а relay выбирает
маршрут для очередного `getUpdates`.

Для проверки вызовите `getMe` через relay и отдельно через действующий Xray.
Убедитесь, что у бота есть успешные `getUpdates`, а CRM отвечает на /health.
В журнале relay ищите `route=worker` и `route=vpn`, метод и HTTP-статус.
Журнал не выводит токен или полный URL. Восстанавливайте резервный VPN
по разделу «Бэкап, смена VPN и откат» и после замены повторите `getMe`
через Xray.

`kotokod-telegram-relay.service` слушает `127.0.0.1:18089`.
Код и окружение сервиса размещены в `/opt/kotokod/telegram-relay`. Исходник
в репозитории — `deploy/scripts/telegram-relay.py`. Клиенты получают
`TELEGRAM_API_BASE` из `client.env` через systemd drop-in `95-telegram-relay.conf`.

Чтобы вернуться к прежнему подключению через Xray, уберите именно
`95-telegram-relay.conf` у journal-django, journal-celery-worker и kotocode-bot,
выполните `systemctl daemon-reload` и перезапустите эти три сервиса.
Проверьте `getMe` и /health, затем отключите relay через
`systemctl disable --now kotokod-telegram-relay`. Сохраните стандартные
EnvironmentFile и drop-in Xray бота. Для диагностики relay используйте
`journalctl -u kotokod-telegram-relay`.


## Базовая схема прямого подключения через Xray

`Django / Celery / отдельный бот → HTTPS_PROXY → Xray HTTP loopback → VLESS REALITY → api.telegram.org`.
Xray направляет только `full:api.telegram.org` через outbound `proxy`; остальные
домены HTTP-входа — через `direct`. Системная маршрутизация VPS не меняется.
Cloudflare Workers заменены из-за недоступности с VPS; альтернативный
`TELEGRAM_API_BASE` по-прежнему допустим, Worker не является обязательным.

Backend: `/opt/kotokod/journal-backend/.env`, читается через EnvironmentFile
юнитами journal-django, journal-celery-worker, journal-celery-beat:

```dotenv
TELEGRAM_API_BASE=https://api.telegram.org
HTTPS_PROXY=http://127.0.0.1:10809
NO_PROXY=localhost,127.0.0.1,::1
```

Бот — отдельный репозиторий `/home/kotocode/kotocode-bot`, его `.env` задаёт
TELEGRAM_API_BASE, а `/etc/systemd/system/kotocode-bot.service.d/20-xray-proxy.conf`:

```ini
[Service]
Environment="HTTPS_PROXY=http://127.0.0.1:10809"
Environment="NO_PROXY=localhost,127.0.0.1,::1"
```

Бот загружает `.env` через python-dotenv без перезаписи уже заданного окружения.
Основной unit не заменять ради proxy. Существующие drop-in сохранять.

## Xray и восстановление

На действующем сервере установлен Xray 26.11.9. Повторная установка при релизе
приложения не нужна. На новом VPS: выбрать официальный релиз XTLS/Xray-core для
архитектуры ОС, скачать архив и опубликованные контрольные суммы, проверить их,
установить бинарник `/usr/local/bin/xray`, создать каталог
`/usr/local/etc/xray` и отдельный systemd unit. Не исполнять удалённый installer
через pipe без просмотра. Учётные данные VLESS/REALITY получить по защищённому
каналу и сохранить только на сервере. Основа unit: `ExecStart=/usr/local/bin/xray
run -config /usr/local/etc/xray/config.json`; права и пользователя согласовать с
поставляемым upstream unit, обеспечить чтение конфига только службой/root.

Фрагменты приватного config.json (не полный рабочий конфиг):

```json
{
  "inbounds": [{"tag":"http-local","listen":"127.0.0.1","port":10809,"protocol":"http","settings":{}}],
  "routing":{"rules":[
    {"type":"field","inboundTag":["http-local"],"domain":["full:api.telegram.org"],"outboundTag":"proxy"},
    {"type":"field","inboundTag":["http-local"],"outboundTag":"direct"}
  ]}
}
```

В полном конфиге должны существовать outbounds `proxy` (секретный VLESS REALITY)
и `direct` (freedom). Не подменять полный конфиг этим фрагментом. HTTP-вход
доступен только loopback; UFW-порт в Интернет не открывать.

`/etc/systemd/system/xray.service.d/20-kotokod-production.conf`:

```ini
[Unit]
Wants=network-online.target
After=network-online.target
StartLimitIntervalSec=0
[Service]
Restart=on-failure
RestartSec=10s
RestartPreventExitStatus=
```

После согласованной установки: `xray run -test -config /usr/local/etc/xray/config.json`,
`systemctl daemon-reload`, `systemctl enable --now xray`. Проверить
`systemctl is-active xray`, `ss -lnt` (только 127.0.0.1:10809), затем сетевые проверки ниже.

## Windows и локальный стенд

По умолчанию использовать официальный API и не задавать HTTPS_PROXY. Системный
VPN не требует изменения кода. Опциональный локальный HTTP-прокси задавать
собственным адресом/портом в окружении процесса; production-адрес не копировать.
Пустое значение в `.env.example` не отменяет прокси, уже установленный родительским
процессом: django-environ не перезаписывает окружение. Для прямого теста убрать
HTTP_PROXY/HTTPS_PROXY/ALL_PROXY и их lowercase-варианты из тестового процесса.
Проверять также системные настройки прокси Windows.

Проверенная локальная `.env` не содержит токена Telegram и proxy-настроек;
изменять секреты не потребовалось. Отдельный локальный бот не имеет `.env`.
Запуск polling разрешён только с выделенным тестовым ботом: одновременный
getUpdates с production-токеном вызовет 409. Не запускать beat/dispatch на копии
боевых данных ради проверки доставки.

## Штатное обновление

Ansible app-role клонирует код с update:false; `.env` меняет только владельца/права,
его содержимое не генерирует. Services-role копирует основные units, не `.service.d`.
Xray не управляется этими ролями. Обновлять код без `git clean -xfd`, без удаления
`.env`, без rsync --delete по каталогу секретов; при rsync исключить `.env` и venv.
Не удалять `/etc/systemd/system/*.service.d`, не применять systemctl revert.
После изменения env перезапустить все три процесса CRM, бота — отдельно.
Полный инфраструктурный playbook затрагивает UFW и требует отдельной проверки.
Репозиторий бота обновлять отдельно: сохранить `.env`, drop-in и версию зависимостей,
проверить `pip check` в его venv; не объединять его с CRM.

## Проверки и диагностика

Без токена безопасно проверить CONNECT/TLS и ответ публичного endpoint:
`curl --proxy http://127.0.0.1:10809 --noproxy '' --connect-timeout 5 --max-time 15 -I https://api.telegram.org`.
Это проверка сети, не доставки и не валидности токена. Прямой путь:
`curl --noproxy '*' --connect-timeout 5 --max-time 15 -I https://api.telegram.org`.
Для getMe читать тестовый токен из окружения внутри Python; не помещать его в
командную строку curl, shell history, логи или скриншоты.

Фактическую доставку проверять отдельным тестовым ботом и контролируемым чатом:
создать одно синтетическое уведомление в изолированной БД, проверить queued → sent,
получение сообщения и отсутствие дубликата. Не разгребать боевую очередь.
В production после согласования проверить CRM и команды бота на служебном аккаунте.
По заданию владельца KOTOKOD: 10/10 запросов (~191 мс), но доставка CRM и reboot
ещё не подтверждены; этот аудит не заменяет эти проверки.

Connection refused: состояние Xray и listen; timeout: DNS/VPN/маршрут/доступность
сервера; 407: авторизация HTTP-прокси; 401: токен; 409: второй polling/webhook;
403 blocked: адресат, не VPN; 429: ограничение Telegram. Проверять журнал Xray и
last_error Outbox без вывода URL с токеном. После длительного сбоя временные ошибки
могут исчерпать 5 попыток — восстановление сети не повторит failed автоматически.

## Бэкап, смена VPN и откат

До обслуживания сохранить в закрытом каталоге с правами 0700: config.json, unit
и все drop-in Xray, env CRM/бота, unit бота; файлы 0600, резервная копия зашифрована,
не в Git. Зафиксировать версию Xray и firewall. При смене VPN менять только outbound
proxy в копии конфига: проверить синтаксис `xray run -test -config <candidate>`,
права и наличие тегов, затем в согласованное окно атомарно заменить конфиг,
перезапустить Xray, проверить Telegram и обычный HTTPS. При провале вернуть
сохранённый конфиг и перезапустить. Синтаксическая проверка не доказывает VPN-связь.
Откат env: восстановить файлы и перезапустить затронутые процессы; откат кода —
предыдущая версия без замены секретов. Не возвращать устаревший Worker автоматически.
После reboot проверить Xray, все четыре сервиса, API и контролируемую доставку.

## Дальнейшая архитектура и риски

Глобальный HTTPS_PROXY связывает доступность сторонних HTTPS-интеграций с Xray,
даже когда outbound direct. Один VPN-сервер общий для двух платформ; условия
подписки и стабильность двух подключений не подтверждены. Restart=on-failure
не обнаруживает живой процесс с неработающим VPN. Предложения по изоляции,
мониторингу и безопасному переходу — [проект](telegram-proxy-proposal.md).
Результаты аудита — [отчёт](telegram-proxy-audit.md).


Источники: [официальные релизы Xray](https://github.com/XTLS/Xray-core/releases),
[командная строка Xray](https://xtls.github.io/en/document/command.html),
[официальный installer](https://github.com/XTLS/Xray-install),
[Compose down](https://docs.docker.com/reference/cli/docker/compose/down/).

## Ручной повтор доставки

Администратор открывает журнал уведомлений и нажимает **Повторить** в строке
со статусом «Не доставлено». Запись возвращается в штатную очередь с новым
лимитом попыток. Повторный клик по той же записи не создаёт второе сообщение.
Доставка зависит от включённой рассылки и очередного запуска диспетчера.


## Состояние production на 14 декабря 2026 года

Рабочий домен CRM — [demo-kotokod.ru](https://demo-kotokod.ru).
После сбоя общего VPN заменено исходящее подключение Xray. Прежняя конфигурация
сохранена в закрытой резервной копии на VPS. Xray и Telegram-бот перезапущены.
Реквизиты VPN хранятся на сервере.

Ручной повтор доставлен коммитом `e1c638c`. Обновлены Django и админская
сборка, миграций нет. Проверены /health, выдача сборки с кнопкой, отказ
в запросе повтора без авторизации и Telegram getMe через Xray.
За сутки в журнале было 10 успешных доставок, на момент проверки в очереди
не было записей и оставалось 61 недоставленное сообщение. Новую рассылку для
проверки не запускали. Вкладка смены VPN из CRM пока не реализована.
