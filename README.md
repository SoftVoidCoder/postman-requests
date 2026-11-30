# HTTP-запросы: Postman и curl

Установил Postman, тестовый API: https://jsonplaceholder.typicode.com (работает, запасной не понадобился).

## 1. GET-запрос в Postman

Метод **GET**, URL `https://jsonplaceholder.typicode.com/posts/1`, нажал Send.

**Статус:** `200 OK`
**Content-Type:** `application/json; charset=utf-8`

**Тело ответа:**

```json
{
  "userId": 1,
  "id": 1,
  "title": "sunt aut facere repellat provident occaecati excepturi optio reprehenderit",
  "body": "quia et suscipit\nsuscipit recusandae consequuntur expedita et cum\nreprehenderit molestiae ut ut quas totam\nnostrum rerum est autem sunt rem eveniet architecto"
}
```

Сервер вернул пост с `id = 1`: кто его написал (`userId`), заголовок и текст.

## 2. POST-запрос в Postman

Метод **POST**, URL `https://jsonplaceholder.typicode.com/posts`, вкладка Body → raw → JSON:

```json
{
  "title": "Мой пост",
  "body": "Текст поста",
  "userId": 1
}
```

Postman сам добавил заголовок `Content-Type: application/json`.

**Статус:** `201 Created`
**Location:** `https://jsonplaceholder.typicode.com/posts/101`

**Тело ответа:**

```json
{
  "title": "Мой пост",
  "body": "Текст поста",
  "userId": 1,
  "id": 101
}
```

Ответ содержит `id: 101`. Сервер вернул те же поля, что я отправил, и добавил к ним новый id, то есть «создал» запись. На самом деле jsonplaceholder ничего не сохраняет (это фейковый API), и если потом сделать GET `/posts/101`, вернётся 404. Но для проверки работы POST этого достаточно. Статус 201, а не 200, потому что 201 означает именно «ресурс создан».

## 3. Тот же GET через curl

```bash
curl -i https://jsonplaceholder.typicode.com/posts/1
```

Вывод (основное):

```
HTTP/2 200
content-type: application/json; charset=utf-8
...
{
  "userId": 1,
  "id": 1,
  "title": "sunt aut facere repellat provident occaecati excepturi optio reprehenderit",
  "body": "quia et suscipit\nsuscipit recusandae consequuntur expedita et cum\nreprehenderit molestiae ut ut quas totam\nnostrum rerum est autem sunt rem eveniet architecto"
}
```

**Сравнение с Postman:**

- Статус-код и тело ответа полностью совпадают: `200` и тот же JSON. Сервер не важно, кто шлёт запрос, он отвечает одинаково.
- Разница только в удобстве. Postman показывает статус, время и размер ответа отдельно, красиво форматирует JSON и сохраняет историю запросов. В curl всё выводится обычным текстом, а заголовки видно только с флагом `-i`.
- curl удобнее для скриптов и быстрой проверки прямо из терминала, Postman удобнее, когда запросов много и нужно менять тело и заголовки.
- Ещё отличаются заголовки запроса: Postman отправляет `User-Agent: PostmanRuntime/...` и свой `Postman-Token`, curl отправляет `User-Agent: curl/...`. На ответ это здесь не влияет.

POST через curl делается так же:

```bash
curl -X POST https://jsonplaceholder.typicode.com/posts \
  -H "Content-Type: application/json" \
  -d '{"title":"Мой пост","body":"Текст поста","userId":1}'
```

Ответ такой же, как в Postman: `201` и JSON с `"id": 101`.
