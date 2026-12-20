# Отчет по ДЗ 5

Я нарешал на 4

## 4. Готовый инструмент на localhost

- `initialize`:

Команда:
```bash
curl --include -X POST http://127.0.0.1:8000/mcp \
  --header "Content-Type: application/json" \
  --header "Accept: application/json, text/event-stream" \
  --data '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"curl-client","version":"1.0"}}}'
```

Ответ:
```http
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 19:53:09 GMT
server: uvicorn
content-type: application/json
content-length: 275

{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}
```

- `notifications/initialized`:

Команда:
```bash
curl --include -X POST http://127.0.0.1:8000/mcp \
  --header "Content-Type: application/json" \
  --header "Accept: application/json, text/event-stream" \
  --header "MCP-Protocol-Version: 2025-11-25" \
  --data '{"jsonrpc":"2.0","method":"notifications/initialized"}'
```

Ответ (HTTP-статус):
```http
HTTP/1.1 202 Accepted
date: Sun, 20 Dec 2026 19:58:20 GMT
server: uvicorn
content-type: application/json
content-length: 0
```

- `tools/list`:

Команда:
```bash
curl --include -X POST http://127.0.0.1:8000/mcp \
  --header "Content-Type: application/json" \
  --header "Accept: application/json, text/event-stream" \
  --header "MCP-Protocol-Version: 2025-11-25" \
  --data '{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}'
```

Ответ:
```http
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 19:58:35 GMT
server: uvicorn
content-type: application/json
content-length: 334

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}}]}}
```

- `tools/call`:

Команда:
```bash
curl --include -X POST http://127.0.0.1:8000/mcp \
  --header "Content-Type: application/json" \
  --header "Accept: application/json, text/event-stream" \
  --header "MCP-Protocol-Version: 2025-11-25" \
  --data '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"ping","arguments":{}}}'
```

Ответ:
```http
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 19:58:50 GMT
server: uvicorn
content-type: application/json
content-length: 131

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"pong","type":"text"}],"isError":false,"structuredContent":{"result":"pong"}}}
```

- На что я посмотрел в `inputSchema`, чтобы выбрать аргументы:
  В ответе `tools/list` у инструмента `ping` поле `inputSchema` содержит пустой объект свойств (`"properties":{}`) и не содержит списка обязательных полей (`required`). Это значит, что инструмент не принимает аргументов, поэтому в `tools/call` я передал пустой объект `"arguments": {}`.

## 6. Поиск аудитории на localhost

- Вывод тестов:
- Список инструментов после регистрации поиска:
- Мои вызовы для `orbit` и `ORBIT` и оба результата:

## 8. Контейнер на ВМ

- Мои команды сборки и запуска:
- Вывод одного сеанса на ВМ: `docker ps`, список инструментов и вызов поиска с результатом:

## 10. Вопрос ассистенту

- Название клиента и способ подключения к серверу на ВМ (без секретов):
- Запись диалога или скриншоты: вопрос, имя вызванного инструмента, аргументы, результат, итоговый ответ: