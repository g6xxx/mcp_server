# Отчет по ДЗ 5

Я нарешала на **<8>**

## 4. Готовый инструмент на localhost

- `initialize`: моя команда и ответ

```bash
curl -i -X POST http://localhost:8000/mcp \
  --header "Content-Type: application/json" \
  --header "Accept: application/json, text/event-stream" \
  --data '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"curl","version":"1.0"}}}'
```

Ответ (согласованная версия протокола - `2025-11-25`):
```text
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 10:28:31 GMT
server: uvicorn
content-type: application/json
content-length: 275

{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}
```

- `notifications/initialized`: моя команда и HTTP-статус

```bash
curl -i -X POST http://localhost:8000/mcp \
  --header "Content-Type: application/json" \
  --header "Accept: application/json, text/event-stream" \
  --header "MCP-Protocol-Version: 2025-11-25" \
  --data '{"jsonrpc":"2.0","method":"notifications/initialized"}'
```

Ответ (http 202 без тела):
```text
HTTP/1.1 202 Accepted
date: Sun, 20 Dec 2026 10:34:29 GMT
server: uvicorn
content-type: application/json
content-length: 0
```

- `tools/list`: моя команда и ответ

```bash
curl -i -X POST http://localhost:8000/mcp \
  --header "Content-Type: application/json" \
  --header "Accept: application/json, text/event-stream" \
  --header "MCP-Protocol-Version: 2025-11-25" \
  --data '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'
```

Ответ:
```text
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 10:37:21 GMT
server: uvicorn
content-type: application/json
content-length: 334

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}}]}}
```

- `tools/call`: моя команда и ответ

```bash
curl -i -X POST http://localhost:8000/mcp \
  --header "Content-Type: application/json" \
  --header "Accept: application/json, text/event-stream" \
  --header "MCP-Protocol-Version: 2025-11-25" \
  --data '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"ping","arguments":{}}}'
```

Ответ:
```text
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 10:41:00 GMT
server: uvicorn
content-type: application/json
content-length: 131

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"pong","type":"text"}],"isError":false,"structuredContent":{"result":"pong"}}}
```

- На что я посмотрела в `inputSchema` чтобы выбрать аргументы: на поле `properties` (оказалось пустым `{}`), на отсутствие списка обязательных полей `required`. Следовательно `ping` не принимает аргументы, поэтому я передала пустой объект `{}`.


## 6. Поиск аудитории на localhost

- Вывод тестов:

```text
$ .venv/bin/python -m unittest discover -s tests -v
test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.001s

OK
```

- Список инструментов после регистрации поиска:

Команда:
```bash
curl -i -X POST http://localhost:8000/mcp \
  --header "Content-Type: application/json" \
  --header "Accept: application/json, text/event-stream" \
  --header "MCP-Protocol-Version: 2025-11-25" \
  --data '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

Ответ (в списке теперь есть и `ping`, и `lookup_club_room`):
```text
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 12:49:43 GMT
server: uvicorn
content-type: application/json
content-length: 767

{"jsonrpc":"2.0","id":1,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}
```

- Мои вызовы для `orbit` и `ORBIT` и оба результата:

1. Вызов для `orbit`:
```bash
curl -i -X POST http://localhost:8000/mcp \
  --header "Content-Type: application/json" \
  --header "Accept: application/json, text/event-stream" \
  --header "MCP-Protocol-Version: 2025-11-25" \
  --data '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}'
```

Результат (аудитория `Б-204`, `isError: false`):
```text
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 12:49:59 GMT
server: uvicorn
content-type: application/json
content-length: 135

{"jsonrpc":"2.0","id":2,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
```

2. Вызов для `ORBIT`:
```bash
curl -i -X POST http://localhost:8000/mcp \
  --header "Content-Type: application/json" \
  --header "Accept: application/json, text/event-stream" \
  --header "MCP-Protocol-Version: 2025-11-25" \
  --data '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"ORBIT"}}}'
```

Результат (`Клуб не найден`, `isError: false`):
```text
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 12:50:17 GMT
server: uvicorn
content-type: application/json
content-length: 175

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Клуб не найден","type":"text"}],"isError":false,"structuredContent":{"result":"Клуб не найден"}}}
```

## 8. Контейнер на ВМ

- Мои команды сборки и запуска:

Мой Dockerfile (`starter/Dockerfile`):

```
FROM python:3.14-slim
WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY server.py tools.py schedule.json ./

EXPOSE 8000

CMD ["python", "server.py", "--host", "0.0.0.0", "--port", "8000"]
```

Сборка Docker-образа из папки `starter/` (сам `Dockerfile` лежит в `starter/Dockerfile`):
```bash
docker build -t club-mcp .
```

Запуск контейнера (запускала в GitHub Codespaces, это облачная виртуальная машина с Docker):
```bash
docker run -d --name club-mcp-server -p 127.0.0.1:8000:8000 club-mcp
```

- Вывод одного сеанса на ВМ: `docker ps`, список инструментов и вызов поиска с результатом:

1. Проверка запущенного контейнера (`docker ps`):
```text
$ docker ps
CONTAINER ID   IMAGE      COMMAND                  CREATED          STATUS          PORTS                      NAMES
1798e7cd332f   club-mcp   "python server.py --…"   21 seconds ago   Up 20 seconds   127.0.0.1:8000->8000/tcp   club-mcp-server
```

2. Запрос списка инструментов (`tools/list`):
```bash
curl -i -X POST http://localhost:8000/mcp \
  --header "Content-Type: application/json" \
  --header "Accept: application/json, text/event-stream" \
  --header "MCP-Protocol-Version: 2025-11-25" \
  --data '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

Ответ:
```text
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 12:59:00 GMT
server: uvicorn
content-type: application/json
content-length: 767

{"jsonrpc":"2.0","id":1,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}
```

3. Вызов поиска аудитории для `orbit` (`tools/call`):
```bash
curl -i -X POST http://localhost:8000/mcp \
  --header "Content-Type: application/json" \
  --header "Accept: application/json, text/event-stream" \
  --header "MCP-Protocol-Version: 2025-11-25" \
  --data '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}'
```

Результат:
```text
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 12:59:18 GMT
server: uvicorn
content-type: application/json
content-length: 135

{"jsonrpc":"2.0","id":2,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
```

