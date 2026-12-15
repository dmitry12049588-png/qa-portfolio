# Баг-репорты (API Booking)

| ID | Заголовок | Severity | Priority | Связано с | Issue |
|---|---|---|---|---|---|
| BUG-006 | POST /auth: неверные учётные данные возвращают 200 OK вместо кода ошибки | Minor | Low | — | https://github.com/dmitry12049588-png/qa-portfolio/issues/1 |
| BUG-007 | POST /booking: отрицательная стоимость принимается | Major | High | REQ-003 | https://github.com/dmitry12049588-png/qa-portfolio/issues/2 |
| BUG-008 | POST /booking: выезд раньше заезда | Major | High | REQ-005 | https://github.com/dmitry12049588-png/qa-portfolio/issues/3 |
| BUG-009 | POST /booking: мусор вместо даты | Major | High | REQ-006 | https://github.com/dmitry12049588-png/qa-portfolio/issues/4 |
| BUG-010 | POST /booking: API преобразует строку "false" в поле depositpaid в true | Major | High | REQ-008 | https://github.com/dmitry12049588-png/qa-portfolio/issues/5 |
| BUG-011 | POST /booking: API не обрабатывает ошибки клиента и возвращает 500 / нестандартные коды вместо 4xx | Major | Medium | REQ-011, REQ-013, REQ-014 | https://github.com/dmitry12049588-png/qa-portfolio/issues/6 |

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

BUG-006
Заголовок: POST /auth: неверные учётные данные возвращают 200 OK вместо кода ошибки
Окружение: Postman 12.25, macOS 15.7.7, https://restful-booker.herokuapp.com
Предусловия: нет
Шаги:
1. Создать запрос POST /auth
2. Заголовок Content-Type: application/json
3. Тело: { "username": "admin", "password": "111password123456" }
4. Нажать Send
Ожидаемый результат: Код ошибки аутентификации (401), в теле нет токена.
Фактический результат: 200 OK, тело {"reason": "Bad credentials"}. Токен не выдан. Для сравнения: с верными данными 200 и поле token.
Severity: Minor: токен не выдан, доступ не получен, нарушена только семантика ответа
Priority: Low
Воспроизводимость: 3 из 3
https://github.com/dmitry12049588-png/qa-portfolio/issues/1

BUG-007
Заголовок: POST /booking: отрицательная стоимость принимается
Окружение: Postman 12.25, macOS 15.7.7, https://restful-booker.herokuapp.com
Предусловия: нет
Шаги:
1. Создать запрос POST /booking
2. Заголовок Content-Type: application/json
3. Тело: базовое тело, но "totalprice": -100
4. Нажать Send
Ожидаемый результат: 400 Bad Request, запись не создаётся
Фактический результат: 200 OK, тело { "bookingid": 1974, "booking": { "firstname": "Ivan", "lastname": "Testov", "totalprice": -100, "depositpaid": true, "bookingdates": { "checkin": "2027-01-01", "checkout": "2027-01-10" }, "additionalneeds": "Breakfast" } }
Severity: Major: отрицательная цена искажает финансовые данные, обхода на уровне API нет
Priority: High
Воспроизводимость: 3 из 3
REQ-003
https://github.com/dmitry12049588-png/qa-portfolio/issues/2

BUG-008
Заголовок: POST /booking: выезд раньше заезда
Окружение: Postman 12.25, macOS 15.7.7, https://restful-booker.herokuapp.com
Предусловия: нет
Шаги:
1. Создать запрос POST /booking
2. Заголовок Content-Type: application/json
3. Тело: базовое тело, но "bookingdates": { "checkin": "2027-01-10", "checkout": "2027-01-09" }
4. Нажать Send
Ожидаемый результат: 400 Bad Request, запись не создаётся
Фактический результат: 200 OK, тело { "bookingid": 2966, "booking": { "firstname": "Ivan", "lastname": "Testov", "totalprice": 100, "depositpaid": true, "bookingdates": { "checkin": "2027-01-10", "checkout": "2027-01-09" }, "additionalneeds": "Breakfast" } }
Severity: Major: бронь с отрицательной длительностью нельзя использовать в расчётах
Priority: High
Воспроизводимость: 3 из 3
REQ-005
https://github.com/dmitry12049588-png/qa-portfolio/issues/3

BUG-009
Заголовок: POST /booking: мусор вместо даты
Окружение: Postman 12.25, macOS 15.7.7, https://restful-booker.herokuapp.com
Предусловия: нет
Шаги:
1. Создать запрос POST /booking
2. Заголовок Content-Type: application/json
3. Тело: базовое тело, но "bookingdates": { "checkin": "asdasd", "checkout": "asdasd" }
4. Нажать Send
Ожидаемый результат: 400 Bad Request, запись не создаётся
Фактический результат: 200 OK, тело "bookingdates": { "checkin": "0NaN-aN-aN", "checkout": "0NaN-aN-aN" }
Severity: Major: в хранилище попадают нечитаемые даты
Priority: High
Воспроизводимость: 3 из 3
REQ-006
https://github.com/dmitry12049588-png/qa-portfolio/issues/4

BUG-010
Заголовок: POST /booking: API преобразует строку "false" в поле depositpaid в true
Окружение: Postman 12.25, macOS 15.7.7, https://restful-booker.herokuapp.com
Предусловия: нет
Шаги:
1. Создать запрос POST /booking
2. Заголовок Content-Type: application/json
3. Тело: базовое тело, но "depositpaid": "false" (строка)
4. Нажать Send
Ожидаемый результат: API должен отклонить запрос (400 Bad Request) с сообщением о неверном типе данных, либо, в крайнем случае, сохранить false.
Фактический результат: 200 OK. В теле ответа depositpaid: true. Строка "false" интерпретирована как true.
Severity: Major: смысл поля меняется на противоположный без ошибки
Priority: High
Воспроизводимость: 3 из 3
REQ-008
https://github.com/dmitry12049588-png/qa-portfolio/issues/5

BUG-011
Заголовок: POST /booking: API не обрабатывает ошибки клиента и возвращает 500 / нестандартные коды вместо 4xx
Окружение: Postman 12.25, macOS 15.7.7, https://restful-booker.herokuapp.com
Предусловия: нет
Шаги:
Создать запрос POST /booking
Кейс 1 (REQ-011): Отправить тело без обязательного поля firstname (или totalprice, или bookingdates).
Кейс 2 (REQ-013): отправить POST /booking с базовым телом и заголовком Content-Type: application/json. В Postman снять галочку с автоматического заголовка Accept (Headers → hidden). В Postman Console убедиться, что в Request Headers нет Accept.
Кейс 3 (REQ-014): Отправить валидное тело без заголовка Content-Type.
Ожидаемый результат: Во всех трёх случаях API должен вернуть код из группы 4xx (ошибка клиента), например: 400 Bad Request — для отсутствующих полей. Запрос без Accept обрабатывается как с Accept: */*: 200 OK, запись создаётся. 415 Unsupported Media Type — для отсутствующего Content-Type.
Фактический результат: Кейс 1: 500 Internal Server Error. Кейс 2: 418, тело "I'm a Teapot" (content-type: text/plain), запись не создана. В Request Headers заголовок Accept отсутствует (скриншот в issue). Кейс 3: 500 Internal Server Error.
Severity: Major: ошибки клиента выглядят как сбои сервера, но валидные запросы не страдают
Priority: Medium
Воспроизводимость: 3 из 3
REQ-011, REQ-013, REQ-014
https://github.com/dmitry12049588-png/qa-portfolio/issues/6
