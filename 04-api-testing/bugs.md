# Баг-репорты (API Booking)

| ID | Заголовок | Severity | Priority | Связано с | Issue |
|---|---|---|---|---|---|
| BUG-006 | POST /auth: неверные учётные данные возвращают 200 OK вместо кода ошибки | Minor | Low | — | [#1](https://github.com/dmitry12049588-png/qa-portfolio/issues/1) |
| BUG-007 | POST /booking: отрицательная стоимость принимается | Major | High | REQ-003 | [#2](https://github.com/dmitry12049588-png/qa-portfolio/issues/2) |
| BUG-008 | POST /booking: выезд раньше заезда | Major | High | REQ-005 | [#3](https://github.com/dmitry12049588-png/qa-portfolio/issues/3) |
| BUG-009 | POST /booking: мусор вместо даты | Major | High | REQ-006 | [#4](https://github.com/dmitry12049588-png/qa-portfolio/issues/4) |
| BUG-010 | POST /booking: API преобразует строку "false" в поле depositpaid в true | Major | High | REQ-008 | [#5](https://github.com/dmitry12049588-png/qa-portfolio/issues/5) |
| BUG-011 | POST /booking: пропущенное обязательное поле и отсутствие Content-Type возвращают 500 вместо 4xx | Major | Medium | REQ-011, REQ-014 | [#6](https://github.com/dmitry12049588-png/qa-portfolio/issues/6) |
| BUG-012 | POST /booking: запрос без заголовка Accept отклоняется с кодом 418 | Minor | Low | REQ-013 | [#7](https://github.com/dmitry12049588-png/qa-portfolio/issues/7) |

## Базовое тело запроса

```json
{
  "firstname": "Ivan",
  "lastname": "Testov",
  "totalprice": 100,
  "depositpaid": true,
  "bookingdates": { "checkin": "2027-01-01", "checkout": "2027-01-10" },
  "additionalneeds": "Breakfast"
}
```

---

## BUG-006

- **Заголовок:** POST /auth: неверные учётные данные возвращают 200 OK вместо кода ошибки
- **Окружение:** Postman 12.25, macOS 15.7.7, https://restful-booker.herokuapp.com
- **Предусловия:** нет
- **Шаги:**
  1. Создать запрос POST /auth
  2. Заголовок Content-Type: application/json
  3. Тело: `{ "username": "admin", "password": "111password123456" }`
  4. Нажать Send
- **Ожидаемый результат:** код ошибки аутентификации (401), в теле нет токена.
- **Фактический результат:** 200 OK, тело `{"reason": "Bad credentials"}`. Токен не выдан. Для сравнения: с верными данными 200 и поле token.
- **Severity:** Minor: токен не выдан, доступ не получен, нарушена только семантика ответа
- **Priority:** Low: сервис работает, клиент может отличить неудачный вход по телу ответа
- **Воспроизводимость:** 3 из 3
- **Связано с:** —
- **Issue:** [#1](https://github.com/dmitry12049588-png/qa-portfolio/issues/1)

---

## BUG-007

- **Заголовок:** POST /booking: отрицательная стоимость принимается
- **Окружение:** Postman 12.25, macOS 15.7.7, https://restful-booker.herokuapp.com
- **Предусловия:** нет
- **Шаги:**
  1. Создать запрос POST /booking
  2. Заголовок Content-Type: application/json
  3. Тело: базовое тело, но `"totalprice": -100`
  4. Нажать Send
- **Ожидаемый результат:** 400 Bad Request, запись не создаётся
- **Фактический результат:** 200 OK, тело:
  ```json
  {
    "bookingid": 1974,
    "booking": {
      "firstname": "Ivan",
      "lastname": "Testov",
      "totalprice": -100,
      "depositpaid": true,
      "bookingdates": { "checkin": "2027-01-01", "checkout": "2027-01-10" },
      "additionalneeds": "Breakfast"
    }
  }
  ```
- **Severity:** Major: отрицательная цена искажает финансовые данные, обхода на уровне API нет
- **Priority:** High: ошибка воспроизводится одним запросом и затрагивает финансовые данные
- **Воспроизводимость:** 3 из 3
- **Связано с:** REQ-003
- **Issue:** [#2](https://github.com/dmitry12049588-png/qa-portfolio/issues/2)

---

## BUG-008

- **Заголовок:** POST /booking: выезд раньше заезда
- **Окружение:** Postman 12.25, macOS 15.7.7, https://restful-booker.herokuapp.com
- **Предусловия:** нет
- **Шаги:**
  1. Создать запрос POST /booking
  2. Заголовок Content-Type: application/json
  3. Тело: базовое тело, но `"bookingdates": { "checkin": "2027-01-10", "checkout": "2027-01-09" }`
  4. Нажать Send
- **Ожидаемый результат:** 400 Bad Request, запись не создаётся
- **Фактический результат:** 200 OK, тело:
  ```json
  {
    "bookingid": 2966,
    "booking": {
      "firstname": "Ivan",
      "lastname": "Testov",
      "totalprice": 100,
      "depositpaid": true,
      "bookingdates": { "checkin": "2027-01-10", "checkout": "2027-01-09" },
      "additionalneeds": "Breakfast"
    }
  }
  ```
- **Severity:** Major: бронь с отрицательной длительностью нельзя использовать в расчётах
- **Priority:** High: бронь с отрицательной длительностью ломает расчёты, обхода нет
- **Воспроизводимость:** 3 из 3
- **Связано с:** REQ-005
- **Issue:** [#3](https://github.com/dmitry12049588-png/qa-portfolio/issues/3)

---

## BUG-009

- **Заголовок:** POST /booking: мусор вместо даты
- **Окружение:** Postman 12.25, macOS 15.7.7, https://restful-booker.herokuapp.com
- **Предусловия:** нет
- **Шаги:**
  1. Создать запрос POST /booking
  2. Заголовок Content-Type: application/json
  3. Тело: базовое тело, но `"bookingdates": { "checkin": "asdasd", "checkout": "asdasd" }`
  4. Нажать Send
- **Ожидаемый результат:** 400 Bad Request, запись не создаётся
- **Фактический результат:** 200 OK, в теле `"bookingdates": { "checkin": "0NaN-aN-aN", "checkout": "0NaN-aN-aN" }`
- **Severity:** Major: в хранилище попадают нечитаемые даты
- **Priority:** High: в хранилище попадают нечитаемые даты, данные непригодны для использования
- **Воспроизводимость:** 3 из 3
- **Связано с:** REQ-006
- **Issue:** [#4](https://github.com/dmitry12049588-png/qa-portfolio/issues/4)

---

## BUG-010

- **Заголовок:** POST /booking: API преобразует строку "false" в поле depositpaid в true
- **Окружение:** Postman 12.25, macOS 15.7.7, https://restful-booker.herokuapp.com
- **Предусловия:** нет
- **Шаги:**
  1. Создать запрос POST /booking
  2. Заголовок Content-Type: application/json
  3. Тело: базовое тело, но `"depositpaid": "false"` (строка)
  4. Нажать Send
- **Ожидаемый результат:** 400 Bad Request, так как значение не является boolean.
- **Фактический результат:** 200 OK. В теле ответа `depositpaid: true`. Строка "false" интерпретирована как true.
- **Severity:** Major: смысл поля меняется на противоположный без ошибки
- **Priority:** High: риск неверных бизнес-решений
- **Воспроизводимость:** 3 из 3
- **Связано с:** REQ-008
- **Issue:** [#5](https://github.com/dmitry12049588-png/qa-portfolio/issues/5)

---

## BUG-011

- **Заголовок:** POST /booking: пропущенное обязательное поле и отсутствие Content-Type возвращают 500 вместо 4xx
- **Окружение:** Postman 12.25, macOS 15.7.7, https://restful-booker.herokuapp.com
- **Предусловия:** нет
- **Шаги:**
  1. Создать запрос POST /booking
  2. Кейс 1: базовое тело без поля `firstname`, заголовок Content-Type: application/json. Нажать Send. Повторить без `totalprice` и без `bookingdates`
  3. Кейс 2: базовое тело без заголовка Content-Type. В Postman Console убедиться, что Content-Type в Request Headers отсутствует. Нажать Send
- **Ожидаемый результат:** Кейс 1: 400 Bad Request. Кейс 2: 415 Unsupported Media Type (допустимо 400).
- **Фактический результат:** в обоих случаях 500 Internal Server Error, тело "Internal Server Error".
- **Severity:** Major: ошибки клиента выглядят как сбои сервера
- **Priority:** Medium: засоряет мониторинг и диагностику, но пользователей не блокирует
- **Воспроизводимость:** 3 из 3
- **Связано с:** REQ-011, REQ-014
- **Issue:** [#6](https://github.com/dmitry12049588-png/qa-portfolio/issues/6)

---

## BUG-012

- **Заголовок:** POST /booking: запрос без заголовка Accept отклоняется с кодом 418
- **Окружение:** Postman 12.25, macOS 15.7.7, https://restful-booker.herokuapp.com
- **Предусловия:** нет
- **Шаги:**
  1. Создать запрос POST /booking с базовым телом и заголовком Content-Type: application/json
  2. В Headers нажать hidden и снять галочку с Accept
  3. В Postman Console убедиться, что Accept в Request Headers отсутствует
  4. Нажать Send
- **Ожидаемый результат:** запрос обрабатывается как с `Accept: */*` (отсутствие Accept означает «принимаю любой формат»): 200 OK, запись создаётся.
- **Фактический результат:** 418, тело "I'm a Teapot" (content-type: text/plain), запись не создана.
- **Severity:** Minor: запрос отклонён, но обход есть (отправлять Accept)
- **Priority:** Low: стандартные клиенты отправляют Accept автоматически
- **Воспроизводимость:** 3 из 3
- **Связано с:** REQ-013
- **Issue:** [#7](https://github.com/dmitry12049588-png/qa-portfolio/issues/7)
