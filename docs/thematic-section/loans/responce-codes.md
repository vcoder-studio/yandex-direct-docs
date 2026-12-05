---
source: https://yandex.ru/support/direct/ru/thematic-section/loans/responce-codes
---


# Стандартные коды ответов

**400 Bad Request**

Ошибка в запросе.

Формат ответа

```
{
  "request_id": "123e4567-e89b-12d3-a456-426614174000",
  "message": "example",
  "properties": [
    {
      "property": "example",
      "message": "example"
    }
  ]
}
```

|  |  |  |  |  |
| --- | --- | --- | --- | --- |
| **Параметр** | **Описание** | **Тип** | **Обязательно** | **Комментарий** |
| `message` | Сообщение об ошибке. | `string` | Да |  |
| `request_id` | Идентификатор запроса. | `string` | Да | `UUID`. Пример: `123e4567-e89b-12d3-a456-426614174000`. |
| `properties` | Массив полей, содержащих ошибку. Объект подробностей об ошибке. | [ErrorDetail](..\../thematic-section/loans/responce-codes.md#errordetail) | Нет |  |

### ErrorDetail

Объект подробностей об ошибке.

|  |  |  |  |
| --- | --- | --- | --- |
| **Параметр** | **Описание** | **Тип** | **Комментарий** |
| `message` | Сообщение об ошибке. | `string` |  |
| `property` | Поле, содержащее ошибку. | `string` |  |

**403 Access Forbidden**

Ошибка доступа.

Формат ответа

```
{
  "request_id": "123e4567-e89b-12d3-a456-426614174000",
  "message": "example"
}
```

|  |  |  |  |  |
| --- | --- | --- | --- | --- |
| **Параметр** | **Описание** | **Тип** | **Обязательно** | **Комментарий** |
| `message` | Сообщение об ошибке. | `string` | Да |  |
| `request_id` | Идентификатор запроса. | `string` | Да | `UUID`. Пример: `123e4567-e89b-12d3-a456-426614174000`. |

**500 Internal Server Error**

Ошибка сервера.

Формат ответа

```
{
  "request_id": "123e4567-e89b-12d3-a456-426614174000",
  "message": "example",
  "properties": [
    {
      "property": "example",
      "message": "example"
    }
  ]
}
```

|  |  |  |  |  |
| --- | --- | --- | --- | --- |
| **Параметр** | **Описание** | **Тип** | **Обязательно** | **Комментарий** |
| `message` | Сообщение об ошибке. | `string` | Да |  |
| `request_id` | Идентификатор запроса. | `string` | Да | `UUID`. Пример: `123e4567-e89b-12d3-a456-426614174000`. |
| `properties` | Массив полей, содержащих ошибку. Объект подробностей об ошибке. | [ErrorDetail](..\../thematic-section/loans/responce-codes.md#errordetail) | Нет |  |
