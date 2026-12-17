# Проверка и границы

## Обновление desktop · 2026-12-17

Пробный перенос на macOS объединил 45 баз Stable и 1 базу Next. Проверены контрольные суммы файлов, целостность SQLite, наличие 46 идентификаторов в обоих индексах и вывод официального CLI на временной копии. Сохранены 5 файлов проектов. Три симлинка остались только в резервной копии. Проверка с временным файлом выбора версии прошла от 2.35.2 к 2.41.2 и обратно. Рабочая версия не переключалась. Восстановление при изменении старой истории проверено на тестовых данных. Открытие перенесённых бесед в desktop и продолжение генерации требуют отдельной проверки.

## Изолированный режим `--next` · 2026-12-17

- Подтверждены размер и SHA-256 образа [App 2.41.2](https://antigravity.google/download/), проверка DMG, подпись Google и SHA-256 исходного language_server на macOS arm64. Образ смонтирован только для чтения. Установка проверена через `--next prepare`.
- Из 25 совпадений выбраны 13 с прежним контекстом. Остальные 12, включая новые поля квот и статуса аккаунта, сохранены. Обратная замена 13 полей и одного имени прокси в памяти до переподписи восстановила исходный файл побайтно.
- Проверены подписи и соответствие файлов записям установки через `doctor` для обеих копий. Старые бинарники, конфигурация и записи установки сохранили исходные контрольные суммы. Новое приложение и language_server запустились. У language_server наблюдалось соединение с локальным SSH SOCKS.
- SHA-512 обоих архивов CLI 1.5.32 совпали с манифестами Google для [macOS](https://antigravity-cli-auto-updater-974169037036.us-central1.run.app/manifests/darwin_arm64.json) и [Linux](https://antigravity-cli-auto-updater-974169037036.us-central1.run.app/manifests/linux_amd64.json). Проверены подпись macOS и вывод `--next cli -- --version` через туннель. Linux CLI не запускался.
- 32 теста прошли на macOS с Python 3.11. Вход в Google и завершённый ответ модели требуют отдельной проверки.

## История стабильной сборки

Дата: 2026-11-28. Этот файл описывает конкретный исходный Mac, а не результат для всех пользователей.

## Optional Linux x64 eligibility patch

- On 2026-11-28, the installed Linux x64 CLI 1.5.19 was patched locally: four bytes at file offset `0x0a2340b2`, from `80 79 08 00` to `48 85 c9 90`. The backup SHA-256 matches `original_sha256` in `supported-builds.json`; the changed executable matches `patched_sha256`. Every byte outside that range was compared and remained unchanged; executable permissions remained present.
- The patched CLI process started through the existing SSH SOCKS launcher in a separate terminal. A completed model response and server eligibility after this change have not been verified.
- These observations concern the local executable patch. The `cli-patch` / `--restore` implementation was additionally exercised locally with synthetic pinned files (apply, backup integrity, permissions, restore, idempotence, refusal of unknown hashes); the real pinned binary path is covered by the recorded hash checks above. Its checks reject unknown hashes and verify both the backup and staged replacement before replacing the target.

## Основной официальный CLI

- Закреплённый CLI 1.5.19 скачан из официального архива. SHA-512 и оригинальная подпись Google проверены; бинарник не изменялся.
- Через новый launcher команда `--version` завершилась с `1.5.19`; SSH-выход показал NL и TLS 1.3. Штатный `--help` прочитан отдельно.
- Обычный интерактивный запуск в PTY показал штатное приветствие и выбор цветовой схемы. CLI сообщил, что вход ещё не выполнен. После SIGTERM launcher закрыл свой CLI и SOCKS-порт; модельный запрос не отправлялся.
- Основной запускатель вызывает сам CLI без `--agent` и headless-режима; соответствующие флаги отклоняются. Переменные API-ключей и сторонних API endpoints не передаются дочернему процессу.
- 26 offline-тестов проходят: дополнительно проверяются аргументы CLI, отсутствие API fallback в окружении, отказ при изменении бинарника, запрет непроверенного resume и контракт quota hook.
- Завершённая генерация через новый CLI и изменение квоты до/после пока не проверены. Устранение множителя ×4 не заявляется; старый успешный desktop-эксперимент не заменяет проверку CLI.
- После чтения issue #1890 добавлен проектный PreToolUse hook против custom-субагентов. Прямой запуск его зарегистрированного обработчика проверен на builtin/custom/mixed/malformed payload. Загрузка hook в TUI и событие настоящего tool call требуют отдельной проверки после входа; unit-тесты её не заменяют.

## Исходный эксперимент

- Официальный App 2.35.2 arm64 сохранён без изменений, строгая проверка подписи прошла.
- В отдельной тестовой копии изменён language_server: 13 локальных eligibility-полей и 1 имя переменной прокси; language_server и внешняя копия подписаны ad hoc.
- Добавление disable-library-validation только у внешней копии позволило прямой запуск executable. Нормальный Finder-запуск оставался с ошибкой -10810, поэтому используется launcher.
- Через прежний VPN Google возвращал unsupported location. Через отдельный SSH SOCKS с выходом NL приложение прошло вход.
- Пользователь прислал скриншот двух законченных ответов при выборе **Gemini 4 Hydrogen High** в интерфейсе. Это подтверждает работу выбранного маршрута приложения, но самоописание модели не устанавливает независимую backend-идентичность.
- OmniRoute проверен отдельно: Gemini 3.8 Flash завершил SSE с DONE и usage. Это другой клиент и другой маршрут; TeoGravity его не меняет.

## Приёмка установщика

- Установщик создал новую `~/Applications/TeoGravity.app`; строгая проверка подписи и receipt прошли.
- Doctor поднял отдельный SSH-туннель, подтвердил выход NL и TLS 1.3, затем закрыл свой туннель.
- Новый launcher запустил отдельную копию и профиль; через 12 секунд процесс был жив. При SIGTERM launcher корректно остановил свою копию и туннель. Существующие процессы не завершались.
- Offline-тесты проверяют pin/signature guards, точность патча, конфигурацию, защиту от symlink, SSH-политику и очистку своих процессов.
- Реальный вход и генерация с новым отдельным профилем требуют действий владельца аккаунта. Исходный успешный эксперимент не выдаётся за такую новую проверку.
- Полный официальный DMG скачан заново: read-only mount, проверка подписи Google, создание второй временной копии и строгая проверка её подписи прошли. Временные тестовые файлы удалены после проверки.
