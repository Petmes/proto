# messenger-proto

Shared контракты для всех сервисов мессенджера.

## Структура

```
messenger-proto/
├── common/
│   ├── common.proto      # PageRequest, PageMeta, OperationResult
│   └── events.proto      # RabbitMQ event типы
├── auth/
│   └── auth.proto        # AuthService gRPC
├── user/
│   └── user.proto        # UserService gRPC
└── chat/
    ├── chat.proto         # ChatService gRPC
    └── ws_events.proto    # WebSocket событий (документация + типизация)
```

## Использование в C# (.NET)

### Подключение как submodule
```bash
git submodule add https://github.com/your-org/messenger-proto proto
```

### .csproj — добавить Protobuf items
```xml
<ItemGroup>
  <PackageReference Include="Grpc.AspNetCore" Version="2.62.0" />
  <PackageReference Include="Google.Protobuf" Version="3.26.0" />
  <PackageReference Include="Grpc.Tools" Version="2.62.0" PrivateAssets="All" />
</ItemGroup>

<ItemGroup>
  <!-- Сервер (сервис реализует) -->
  <Protobuf Include="proto/auth/auth.proto" GrpcServices="Server" />

  <!-- Клиент (Gateway вызывает сервисы) -->
  <Protobuf Include="proto/auth/auth.proto" GrpcServices="Client" />
  <Protobuf Include="proto/user/user.proto" GrpcServices="Client" />
  <Protobuf Include="proto/chat/chat.proto" GrpcServices="Client" />
</ItemGroup>
```

## Версионирование

- Все изменения — через Pull Request
- Добавление полей — обратно совместимо (новые field numbers)
- Удаление/переименование полей — **breaking change**, требует мажорной версии
- Теги версий: `v1.0.0`, `v1.1.0` и т.д.

## Правила нумерации полей

- `1-15` — часто используемые поля (1 байт в wire format)
- `16-2047` — редкие поля (2 байта)
- Зарезервировать `90-99` в каждом message для будущих полей

## WebSocket события

`chat/ws_events.proto` — не gRPC сервис.  
Используется как документация и источник типов для JSON сериализации WS фреймов.

Пример WS фрейма (JSON):
```json
{
  "type": 1,
  "send": {
    "to_user_id": "uuid-b",
    "body": "Привет!",
    "client_msg_id": "client-uuid-123"
  }
}
```

## RabbitMQ события

`common/events.proto` — контракты событий.  
Сериализация: **JSON** через `System.Text.Json`.

Exchange: `messenger.events` (topic)

| Routing key | Тип | Продюсер | Консьюмер |
|---|---|---|---|
| `message.sent` | `MessageSentEvent` | Chat Service | Chat Service (delivery) |
| `message.delivered` | `MessageDeliveredEvent` | Chat Service | — (v2: аналитика) |
| `message.read` | `MessageReadEvent` | Chat Service | — (v2: аналитика) |
| `user.online` | `UserOnlineEvent` | Chat Service | — (v2: уведомления) |
| `user.offline` | `UserOfflineEvent` | Chat Service | — (v2: уведомления) |