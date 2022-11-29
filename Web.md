# **Web - сокеты**

Протокол WebSocket обеспечивает двустороннюю связь между клиентом, выполняющим ненадежный код в контролируемой среде, и удаленным хостом
,который согласился на обмен данными с помощью этого кода. Протокол состоит из вступительного рукопожатия, за которым следует базовое обрамление сообщений, наложенное поверх TCP. Цель этой технологии - предоставить механизм для приложений на основе браузера, которым требуется двусторонняя связь с серверами.

У этого протокола есть два этапа:

1. Рукопожатие (установление соединений)
2. Обмен данными

Запрос рукопожатия со стороны клиента: 
```HTTP
GET /chat HTTP/1.1
Host: server.example.com
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==
Origin: http://example.com
Sec-WebSocket-Protocol: chat, superchat
Sec-WebSocket-Version: 13
```

Ответ на него со стороны сервера:
```HTTP
HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
Sec-WebSocket-Protocol: chat
```

После успешного рукопожатия, начинается этап обмена данными, представленными в виде сообщений. Сообщения состоят из одного или более кадров.

