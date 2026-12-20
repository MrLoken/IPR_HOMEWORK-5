# Отчет по ДЗ 5

Заявленный уровень — **10**. Пункты с контейнером и ассистентом проверены на Mac через Docker Desktop (локальный вариант из таблицы оценивания).

## 4. Готовый инструмент на localhost

Для первой проверки использовался исходный сервер из задания. После `initialize` сервер согласовал протокол `2025-11-25`. В ответ на уведомление без `id` вернулся HTTP 202 с `content-length: 0`.

**initialize**

```bash
curl -sS -i \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  --data '{"jsonrpc":"2.0","method":"initialize","id":1,"params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"hw5-terminal","version":"1.0"}}}' \
  http://127.0.0.1:8000/mcp
```

```text
HTTP/1.1 200 OK

{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "capabilities": {
      "prompts": {
        "listChanged": false
      },
      "resources": {
        "listChanged": false,
        "subscribe": false
      },
      "tools": {
        "listChanged": false
      }
    },
    "protocolVersion": "2025-11-25",
    "serverInfo": {
      "name": "Клубное расписание",
      "version": "0.1.0"
    }
  }
}
```

**notifications/initialized**

```bash
curl -sS -i \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  --data '{"jsonrpc":"2.0","method":"notifications/initialized"}' \
  http://127.0.0.1:8000/mcp
```

```text
HTTP/1.1 202 Accepted
date: Sun, 20 Dec 2026 03:47:01 GMT
server: uvicorn
content-type: application/json
content-length: 0
```

**tools/list**

```bash
curl -sS -i \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  --data '{"jsonrpc":"2.0","method":"tools/list","id":2}' \
  http://127.0.0.1:8000/mcp
```

```text
HTTP/1.1 200 OK

{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "tools": [
      {
        "description": "Проверить связь с сервером",
        "inputSchema": {
          "properties": {},
          "type": "object",
          "title": "pingArguments"
        },
        "name": "ping",
        "outputSchema": {
          "properties": {
            "result": {
              "title": "Result",
              "type": "string"
            }
          },
          "required": [
            "result"
          ],
          "type": "object",
          "title": "pingOutput"
        }
      }
    ]
  }
}
```

**tools/call**

```bash
curl -sS -i \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  --data '{"jsonrpc":"2.0","method":"tools/call","id":3,"params":{"name":"ping","arguments":{}}}' \
  http://127.0.0.1:8000/mcp
```

```text
HTTP/1.1 200 OK

{
  "jsonrpc": "2.0",
  "id": 3,
  "result": {
    "content": [
      {
        "text": "pong",
        "type": "text"
      }
    ],
    "isError": false,
    "structuredContent": {
      "result": "pong"
    }
  }
}
```

У `ping` в `inputSchema` указан тип `object`, `properties` пустой и обязательных полей нет. Поэтому я передал пустой объект `"arguments": {}` и получил `pong`.

## 6. Поиск аудитории на localhost

Функция в [tools.py](starter/tools.py) перебирает расписание и сравнивает `club_id` с учетом регистра. Она зарегистрирована рядом с `ping` в [server.py](starter/server.py). В схеме инструмента `club_id` — обязательная строка.

```bash
.venv/bin/python -m unittest discover -s tests -v
```

```text
test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.000s

OK
```

```bash
curl -sS -i \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  --data '{"jsonrpc":"2.0","method":"tools/list","id":2}' \
  http://127.0.0.1:8000/mcp
```

```text
HTTP/1.1 200 OK

{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "tools": [
      {
        "description": "Проверить связь с сервером",
        "inputSchema": {
          "properties": {},
          "type": "object",
          "title": "pingArguments"
        },
        "name": "ping",
        "outputSchema": {
          "properties": {
            "result": {
              "title": "Result",
              "type": "string"
            }
          },
          "required": [
            "result"
          ],
          "type": "object",
          "title": "pingOutput"
        }
      },
      {
        "description": "Найти аудиторию клуба по точному идентификатору",
        "inputSchema": {
          "properties": {
            "club_id": {
              "title": "Club Id",
              "type": "string"
            }
          },
          "required": [
            "club_id"
          ],
          "type": "object",
          "title": "lookup_club_roomArguments"
        },
        "name": "lookup_club_room",
        "outputSchema": {
          "properties": {
            "result": {
              "title": "Result",
              "type": "string"
            }
          },
          "required": [
            "result"
          ],
          "type": "object",
          "title": "lookup_club_roomOutput"
        }
      }
    ]
  }
}
```

**tools/call для orbit**

```bash
curl -sS -i \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  --data '{"jsonrpc":"2.0","method":"tools/call","id":3,"params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}' \
  http://127.0.0.1:8000/mcp
```

```text
HTTP/1.1 200 OK

{
  "jsonrpc": "2.0",
  "id": 3,
  "result": {
    "content": [
      {
        "text": "Б-204",
        "type": "text"
      }
    ],
    "isError": false,
    "structuredContent": {
      "result": "Б-204"
    }
  }
}
```

**tools/call для ORBIT**

```bash
curl -sS -i \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  --data '{"jsonrpc":"2.0","method":"tools/call","id":4,"params":{"name":"lookup_club_room","arguments":{"club_id":"ORBIT"}}}' \
  http://127.0.0.1:8000/mcp
```

```text
HTTP/1.1 200 OK

{
  "jsonrpc": "2.0",
  "id": 4,
  "result": {
    "content": [
      {
        "text": "Клуб не найден",
        "type": "text"
      }
    ],
    "isError": false,
    "structuredContent": {
      "result": "Клуб не найден"
    }
  }
}
```

## 8. Сервер в Docker

Образ собран по [Dockerfile](starter/Dockerfile). В контейнере сервер слушает `0.0.0.0:8000`. Docker публикует порт на `127.0.0.1:8000` Mac. Сборка, запуск и проверка выполнены на этом Mac в контексте Docker Desktop `desktop-linux`.

Команды из каталога `starter`

```bash
docker build -t hw5-club-mcp .
docker run -d --name hw5-club-mcp -p 127.0.0.1:8000:8000 hw5-club-mcp
```

После запуска проведена инициализация теми же командами из пункта 4. Ниже — фактический вывод `docker ps`, списка инструментов и поиска в контейнере.

```bash
docker ps --filter name=^/hw5-club-mcp$
```

```text
CONTAINER ID   IMAGE          COMMAND                  CREATED        STATUS                  PORTS                      NAMES
e8e88aaf142b   hw5-club-mcp   "python server.py --…"   1 second ago   Up Less than a second   127.0.0.1:8000->8000/tcp   hw5-club-mcp
```

```bash
curl -sS -i \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  --data '{"jsonrpc":"2.0","method":"tools/list","id":2}' \
  http://127.0.0.1:8000/mcp
```

```text
HTTP/1.1 200 OK

{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "tools": [
      {
        "description": "Проверить связь с сервером",
        "inputSchema": {
          "properties": {},
          "type": "object",
          "title": "pingArguments"
        },
        "name": "ping",
        "outputSchema": {
          "properties": {
            "result": {
              "title": "Result",
              "type": "string"
            }
          },
          "required": [
            "result"
          ],
          "type": "object",
          "title": "pingOutput"
        }
      },
      {
        "description": "Найти аудиторию клуба по точному идентификатору",
        "inputSchema": {
          "properties": {
            "club_id": {
              "title": "Club Id",
              "type": "string"
            }
          },
          "required": [
            "club_id"
          ],
          "type": "object",
          "title": "lookup_club_roomArguments"
        },
        "name": "lookup_club_room",
        "outputSchema": {
          "properties": {
            "result": {
              "title": "Result",
              "type": "string"
            }
          },
          "required": [
            "result"
          ],
          "type": "object",
          "title": "lookup_club_roomOutput"
        }
      }
    ]
  }
}
```

**tools/call для orbit**

```bash
curl -sS -i \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  --data '{"jsonrpc":"2.0","method":"tools/call","id":3,"params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}' \
  http://127.0.0.1:8000/mcp
```

```text
HTTP/1.1 200 OK

{
  "jsonrpc": "2.0",
  "id": 3,
  "result": {
    "content": [
      {
        "text": "Б-204",
        "type": "text"
      }
    ],
    "isError": false,
    "structuredContent": {
      "result": "Б-204"
    }
  }
}
```

[Скриншот запущенного контейнера](доква/docker.png).

## 10. Вопрос ассистенту

Клиент — **Codex CLI** `0.174.0-alpha.17`. Он подключался по MCP Streamable HTTP напрямую к локальному контейнеру на `http://127.0.0.1:8000/mcp`. Конфигурация MCP задана для одного запуска.

```bash
codex exec --ignore-user-config --ephemeral --skip-git-repo-check --approve-for-me --json \
  -c 'mcp_servers.clubs.url="http://127.0.0.1:8000/mcp"' \
  'Где встречается клуб с идентификатором orbit?'
```

**Вопрос:** Где встречается клуб с идентификатором orbit?

**Фактический вызов:** `lookup_club_room`, аргументы `{"club_id":"orbit"}`, результат `Б-204`.

**Итоговый ответ Codex**

> Клуб `orbit` встречается в аудитории **Б-204**.

[Записи вызова и ответа из одного сеанса Codex CLI](доква/codex-dialogue.jsonl).
