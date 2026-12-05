---
source: https://yandex.ru/support/direct/ru/thematic-section/loans/request-offers
---


# Запрос предложений

- [Формат запроса](..\../thematic-section/loans/request-offers.md#request-format)
  - [ClientInfo](..\../thematic-section/loans/request-offers.md#clientinfo)
  - [Term](..\../thematic-section/loans/request-offers.md#term)
  - [Identification](..\../thematic-section/loans/request-offers.md#identification)
  - [PersonalDataAgree](..\../thematic-section/loans/request-offers.md#personaldataagree)
- [Успешный ответ](..\../thematic-section/loans/request-offers.md#200-ok)

Метод запроса предложений по полной анкете.

## Формат запроса

```
POST /request-offers
```

Пример запроса

```
{
  "request_id": "123e4567-e89b-12d3-a456-426614174000",
  "ip_address": null,
  "client_info": {
    "last_name": "example",
    "first_name": "example",
    "middle_name": "example",
    "gender": "male",
    "marital_status": "divorced",
    "amount_of_children": 0,
    "education": "elementary",
    "contacts": {
      "phone_number": "example",
      "email": "user@example.com"
    },
    "documents": {
      "snils": "example",
      "inn": "example",
      "passport": {
        "number": "example",
        "series": "example",
        "birthday": "2025-01-01",
        "issued_at": "2025-01-01",
        "issuer": "example",
        "subdivision": "example",
        "birthplace": "example",
        "reg_address": "example",
        "reg_address_obj": {},
        "reg_at": "2025-01-01",
        "reg_address_flat": "example",
        "res_address_flat": "example",
        "res_address": "example",
        "res_address_obj": {},
        "reg_address_fias_code": "00a77cd5-e431-46df-8832-f9f462c15205",
        "res_address_fias_code": "00a77cd5-e431-46df-8832-f9f462c15205"
      }
    },
    "employment": {
      "type": "employee",
      "start_date": "2025-01-01",
      "incomes": 0.5
    }
  },
  "amount": 0.5,
  "term": {
    "value": 0.5,
    "type": "day"
  },
  "loan_type": "pdl",
  "filter": [
    "no_additional_services"
  ],
  "personal_data_agree": [
    {
      "agreement_id": "example",
      "agreement_type": "personal_data_processing",
      "sign_date": "2025-01-01"
    }
  ],
  "identification": [
    {
      "is_passed": true,
      "identification_date": "2025-01-01",
      "identification_provider": "example",
      "identification_id": "example"
    }
  ],
  "props": {}
}
```

|  |  |  |  |  |
| --- | --- | --- | --- | --- |
| **Параметр** | **Описание** | **Тип** | **Обязательно** | **Комментарий** |
| `amount` | Сумма займа. | `number` | Да |  |
| `client_info` | Объект с информацией о клиенте. | [ClientInfo](..\../thematic-section/loans/request-offers.md#clientinfo) | Да |  |
| `loan_type` | Тип продукта. | `string` | Да | Возможные значения:   - `pdl`; - `il`. |
| `request_id` | Идентификатор запроса. | `string` | Да | `UUID`. Пример: `123e4567-e89b-12d3-a456-426614174000`. |
| `term` | Срок займа. | [Term](..\../thematic-section/loans/request-offers.md#term) | Да |  |
| `filter` | Массив фильтров клиента. | `string[]` | Нет | Возможные значения:   - `no_additional_services` — без дополнительных услуг; - `no_overpayment` — без переплат. |
| `identification` | Объект с идентификациями клиента. | [Identification](..\../thematic-section/loans/request-offers.md#identification) | Нет |  |
| `ip_address` | IP‑адрес клиента. | `string` | Нет |  |
| `personal_data_agree` | Массив с данными о согласии на обработку персональных данных. | [PersonalDataAgree](..\../thematic-section/loans/request-offers.md#personaldataagree) | Нет |  |
| `props` | Опциональный объект для поддержания совместимости API. | `object` | Нет |  |

### ClientInfo

|  |  |  |  |  |
| --- | --- | --- | --- | --- |
| **Параметр** | **Описание** | **Тип** | **Обязательно** | **Комментарий** |
| `contacts` | Объект с контактами клиента. | [Contacts](..\../thematic-section/loans/request-offers.md#contacts) | Да |  |
| `documents` | Объект с документами клиента. | [Documents](..\../thematic-section/loans/request-offers.md#documents) | Да |  |
| `employment` | Объект с данными о трудоустройстве. | [Employment](..\../thematic-section/loans/request-offers.md#employment) | Да |  |
| `first_name` | Имя. | `string` | Да |  |
| `gender` | Пол. | `string` | Да | Возможные значения:   - `male`; - `female`. |
| `last_name` | Фамилия. | `string` | Да |  |
| `marital_status` | Семейный статус. | `string` | Да | Возможные значения:   - `divorced`; - `married`; - `single`; - `widow`. |
| `amount_of_children` | Количество детей | `integer` | Нет | 0 — без детей. |
| `education` | Образование. | `string` | Нет | Возможные значения:   - `elementary`; - `secondary`; - `incomplete_higher`; - `higher`. |
| `middle_name` | Отчество. | `string` | Нет |  |

#### Contacts

|  |  |  |  |  |
| --- | --- | --- | --- | --- |
| **Параметр** | **Описание** | **Тип** | **Обязательно** | **Комментарий** |
| `email` | Электронная почта. | `string` | Да | Формат: `email`. Пример: `user@example.com`. |
| `phone_number` | Номер телефона. | `string` | Да | Формат: `^9\d{9}$`. |

#### Documents

|  |  |  |  |  |
| --- | --- | --- | --- | --- |
| **Параметр** | **Описание** | **Тип** | **Обязательно** | **Комментарий** |
| `inn` | ИНН. | `string` | Да | Формат: `^(([0-9]{12})&#124;([0-9]{10}))?$`. |
| `passport` | Паспорт РФ. | [Passport](..\../thematic-section/loans/request-offers.md#passport) | Да |  |
| `snils` | СНИЛС. | `string` | Да | Формат: `^(?:[- ]*\d){11}$`. |

#### Passport

|  |  |  |  |  |
| --- | --- | --- | --- | --- |
| **Параметр** | **Описание** | **Тип** | **Обязательно** | **Комментарий** |
| `birthday` | Дата рождения. | `string` | Да | `date`. Формат: `yyyy-mm-dd`. Пример: `2025-01-01`. |
| `birthplace` | Место рождения. | `string` | Да |  |
| `issued_at` | Дата выдачи документа. | `string` | Да | `date`. Формат: `yyyy-mm-dd`. Пример: `2025-01-01`. |
| `issuer` | Кем выдан. | `string` | Да |  |
| `number` | Номер паспорта. | `string` | Да |  |
| `reg_address` | Адрес регистрации. | `string` | Да |  |
| `reg_address_obj` | Адрес регистрации в виде структурированного объекта. | `object` | Нет |  |
| `reg_at` | Дата регистрации. | `string` | Да | `date`. Формат: `yyyy-mm-dd`. Пример: `2025-01-01`. |
| `res_address` | Адрес проживания. | `string` | Да |  |
| `res_address_obj` | Адрес проживания в виде структурированного объекта. | `object` | Нет |  |
| `series` | Серия паспорта. | `string` | Да |  |
| `subdivision` | Код подразделения. | `string` | Да | Формат: `^\d{3}-\d{3}$`. |
| `reg_address_fias_code` | ФИАС‑код регистрации (до дома). | `string` | Нет | Пример: `00a77cd5-e431-46df-8832-f9f462c15205`. |
| `reg_address_flat` | Квартира в адресе регистрации. | `string` | Нет |  |
| `res_address_fias_code` | ФИАС‑код проживания (до дома). | `string` | Нет | Пример: `00a77cd5-e431-46df-8832-f9f462c15205`. |
| `res_address_flat` | Квартира в адресе проживания. | `string` | Нет |  |

#### Employment

|  |  |  |  |  |
| --- | --- | --- | --- | --- |
| **Параметр** | **Описание** | **Тип** | **Обязательно** | **Комментарий** |
| `incomes` | Ежемесячный доход. | `number` | Да |  |
| `start_date` | Дата начала работы. | `string` | Да | `date`. Шаблон: `yyyy-mm-dd`. Пример: `2025-01-01`. |
| `type` | Тип занятости. | `string` | Да | Возможные значения:   - `employee`; - `business_owner`; - `self_employed`; - `pensioner`; - `unemployed`; - `preferential`; - `maternity`; - `student`; - `housewife`; - `other`. |

### Term

|  |  |  |  |  |
| --- | --- | --- | --- | --- |
| **Параметр** | **Описание** | **Тип** | **Обязательно** | **Комментарий** |
| `type` | Тип периодичности. | `string` | Да | Возможные значения:   - `day` — день; - `month` — месяц; - `week` — неделя; - `year` — год. |
| `value` | Срок / Сумма в рублях / Процентная ставка. | `number` | Да |  |

### Identification

|  |  |  |  |  |
| --- | --- | --- | --- | --- |
| **Параметр** | **Описание** | **Тип** | **Обязательно** | **Комментарий** |
| `identification_date` | Дата прохождения УПРИД. | `string` | Нет | `date`. Формат: `yyyy-mm-dd`. Пример: `2025-01-01`. |
| `identification_id` | ID сессии у провайдера. | `string` | Нет |  |
| `identification_provider` | Провайдер УПРИД. | `string` | Нет |  |
| `is_passed` | УПРИД пройден. | `boolean` | Нет |  |

### PersonalDataAgree

|  |  |  |  |  |
| --- | --- | --- | --- | --- |
| **Параметр** | **Описание** | **Тип** | **Обязательно** | **Комментарий** |
| `agreement_id` | ID согласия. | `string` | Да |  |
| `agreement_type` | Тип согласия. | `string` | Да | Возможные значения:   - `personal_data_processing` — согласие на обработку персональных данных; - `credit_score_access` — согласие на доступ в БКИ. |
| `sign_date` | Дата подписания соглашения. | `string` | Да | `date`. Формат: `yyyy-mm-dd`. Пример: `2025-01-01`. |

## Успешный ответ

**200 OK**

Формат ответа

```
{
  "request_id": "123e4567-e89b-12d3-a456-426614174000",
  "created_at": "2025-01-01T00:00:00Z",
  "status": "success",
  "reason": "example"
}
```

|  |  |  |  |  |
| --- | --- | --- | --- | --- |
| **Параметр** | **Описание** | **Тип** | **Обязательно** | **Комментарий** |
| `created_at` | Дата и время генерации предложений. | `string` | Да | `date-time`. Формат: `yyyy-mm-ddTHH:mm:ssZ`. Пример: `2025-01-01T00:00:00Z`. |
| `request_id` | Идентификатор запроса. | `string` | Да | `UUID`. Пример: `123e4567-e89b-12d3-a456-426614174000`. |
| `status` | Статус предложения. | `string` | Да | Возможные значения:   - `success` — предложение успешно; - `blacklist` — предложение отклонено, пользователь находится в черном списке; - `client_moratorium` — предложение отклонено из‑за моратория на выдачу займов; - `rejected` — предложение отклонено партнером; - `client_has_active_application` — предложение отклонено, у клиента уже имеется активная заявка. |
| `reason` | Причина отказа. | `string` | Нет |  |
