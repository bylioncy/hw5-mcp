# Отчет по ДЗ 5

Я нарешал на **10 баллов**

## 4. Готовый инструмент на localhost

Запустил MCP-сервер на localhost и проверил его работу с помощью curl.

### initialize

```powershell
$body = '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"curl","version":"1.0"}}}'
$body | curl.exe -i http://127.0.0.1:8000/mcp --json "@-" -H "Accept: application/json, text/event-stream"
```

Получил HTTP 200 OK, информацию о сервере и поддерживаемую версию протокола.

[Команда и ответ](screenshots/01_initialize.jpg)

### notifications/initialized

```powershell
$body = '{"jsonrpc":"2.0","method":"notifications/initialized"}'
$body | curl.exe -i http://127.0.0.1:8000/mcp --json "@-" -H "Accept: application/json, text/event-stream" -H "MCP-Protocol-Version: 2025-11-25"
```

Получил HTTP 202 Accepted с пустым телом ответа.

[Команда и ответ](screenshots/02_initialized.jpg)

### tools/list

```powershell
$body = '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'
$body | curl.exe -i http://127.0.0.1:8000/mcp --json "@-" -H "Accept: application/json, text/event-stream" -H "MCP-Protocol-Version: 2025-11-25"
```

Получил HTTP 200 OK и список инструментов, содержащий ping.

[Команда и ответ](screenshots/03_tools_list.jpg)

### tools/call

```powershell
$body = '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"ping","arguments":{}}}'
$body | curl.exe -i http://127.0.0.1:8000/mcp --json "@-" -H "Accept: application/json, text/event-stream" -H "MCP-Protocol-Version: 2025-11-25"
```

Получил HTTP 200 OK, результат `pong` и `isError: false`.

[Команда и ответ](screenshots/04_ping.jpg)

В inputSchema инструмента ping поле properties пустое, поэтому в arguments передал пустой объект.

## 6. Поиск аудитории на localhost

Реализовал инструмент lookup_club_room в файле tools.py и зарегистрировал его в server.py. Инструмент ищет аудиторию клуба по точному идентификатору в schedule.json.

### Вывод тестов

```powershell
.\.venv\Scripts\python.exe -m unittest discover -s tests -v
```

Все четыре теста успешно пройдены.

[Результат тестов](screenshots/05_tests.jpg)

### Список инструментов после регистрации поиска

После регистрации lookup_club_room запрос tools/list возвращает два инструмента: ping и lookup_club_room.

[Список инструментов](screenshots/06_tools_list.jpg)

### Вызов для orbit

```powershell
$body = '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}'
$body | curl.exe -i http://127.0.0.1:8000/mcp --json "@-" -H "Accept: application/json, text/event-stream" -H "MCP-Protocol-Version: 2025-11-25"
```

Результат: `Б-204`, `isError: false`.

[Команда и ответ](screenshots/07_orbit.png)

### Вызов для ORBIT

```powershell
$body = '{"jsonrpc":"2.0","id":4,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"ORBIT"}}}'
$body | curl.exe -i http://127.0.0.1:8000/mcp --json "@-" -H "Accept: application/json, text/event-stream" -H "MCP-Protocol-Version: 2025-11-25"
```

Результат: `Клуб не найден`, `isError: false`.

[Команда и ответ](screenshots/08_ORBIT.jpg)

Поиск учитывает регистр символов идентификатора клуба.

## 8. Контейнер на ВМ

Создал виртуальную машину с Ubuntu 24.04 в Yandex Cloud, установил Docker и перенес файлы сервера на ВМ.

Создал Dockerfile на основе образа python:3.14-slim.

[Dockerfile](starter/Dockerfile)

[Скриншот Dockerfile](screenshots/09_dockerfile.png)

### Команды сборки и запуска

```bash
sudo docker build -t hw5-mcp .
sudo docker run -d --name hw5-mcp -p 127.0.0.1:8000:8000 hw5-mcp
sudo docker ps
```

Docker-образ успешно собран, контейнер запущен на порту 8000. Доступ к серверу ограничен localhost виртуальной машины.

[Сборка образа](screenshots/10_docker_build.jpg)

[Запуск контейнера](screenshots/11_docker_run.jpg)

[Проверка после ограничения доступа к localhost](screenshots/20_vm_localhost.jpg)

### Проверка работоспособности сервера

Проверил endpoint /healthz на ВМ и по публичному IP. Получил HTTP 200 OK и ответ `{"status":"ok"}`.
Проверки по публичному IP проводились до ограничения доступа к серверу через localhost.

[Проверка на ВМ](screenshots/12_healthz_local.jpg)

[Проверка по публичному IP](screenshots/13_healthz_public.jpg)

### Вывод одного сеанса на ВМ

```bash
sudo docker ps
```

```bash
curl -i http://127.0.0.1:8000/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "MCP-Protocol-Version: 2025-11-25" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

```bash
curl -i http://127.0.0.1:8000/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "MCP-Protocol-Version: 2025-11-25" \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}'
```

Контейнер имеет статус Up. Сервер возвращает список из двух инструментов. Вызов lookup_club_room для orbit возвращает `Б-204` и `isError: false`.

[Вывод одного сеанса на ВМ](screenshots/19_vm_session.jpg)

### Дополнительные проверки

- [Список инструментов на ВМ](screenshots/14_mcp_local.jpg)
- [Список инструментов по публичному IP](screenshots/15_remote_tools_list.jpg)
- [Вызов ping по публичному IP](screenshots/16_remote_ping.jpg)
- [Поиск клуба orbit на ВМ](screenshots/17_lookup_club_room.jpg)
- [Поиск клуба ORBIT на ВМ](screenshots/18_lookup_club_not_found.jpg)

## 10. Вопрос ассистенту

Подключил MCP-сервер, запущенный на виртуальной машине к GitHub Copilot в VS Code через HTTP и SSH-туннель.

Клиент: GitHub Copilot в VS Code.

Способ подключения: SSH-туннель с локального порта 18000 на порт 8000 виртуальной машины.

Задал ассистенту вопрос: «Где встречается клуб с идентификатором orbit?»

Ассистент самостоятельно вызвал инструмент `hw5-mcp-lookup_club_room` с аргументом `club_id: "orbit"`.

Инструмент вернул результат `Б-204`. Ассистент ответил: «Клуб orbit встречается в аудитории Б-204».

[Диалог с вызовом инструмента](screenshots/21_assistant_tool_call.jpg)

[Раскрытый вызов инструмента с аргументами и результатом](screenshots/22_assistant_tool_details.jpg)