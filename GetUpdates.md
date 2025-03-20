# GetUpdates

Метод `GetUpdates` используется для получения обновлений от Telegram через механизм long polling. Он позволяет боту запрашивать новые события, такие как сообщения, callback-запросы и другие действия пользователей.

## Параметры

| Параметр          | Тип          | Обязательный | Описание                                                                 |
|-------------------|--------------|--------------|--------------------------------------------------------------------------|
| `offset`          | `Integer`    | Нет          | Идентификатор первого обновления для получения. Обновления с меньшим ID игнорируются. |
| `limit`           | `Integer`    | Нет          | Количество обновлений для получения (от 1 до 100). По умолчанию 100.     |
| `timeout`         | `Integer`    | Нет          | Время в секундах, в течение которого сервер будет ждать обновлений (long polling). По умолчанию 0. |
| `allowed_updates` | `List<String>` | Нет       | Список типов обновлений, которые нужно получать (например, `["message", "callback_query"]`). |

## Возвращаемое значение

Метод возвращает объект `GetUpdates`, который может быть использован для формирования HTTP-запроса к Telegram API. Ответ от API приходит в формате JSON и содержит массив объектов `Update`.

## Исключения

- Если `limit` задан и находится вне диапазона от 1 до 100, выбрасывается `IllegalArgumentException` с сообщением: *"Limit must be between 1 and 100"*.
- Если `timeout` задан и отрицательный, выбрасывается `IllegalArgumentException` с сообщением: *"Timeout must be non-negative"*.

## Пример использования

```java
package io.github.werckut;

import io.github.werckut.bot.method.GetUpdates;
import java.net.URI;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;
import java.util.Arrays;

public class UpdateFetcher {
    private static final String BOT_TOKEN = "YOUR_BOT_TOKEN"; // Замените на ваш токен
    private static final String API_URL = "https://api.telegram.org/bot" + BOT_TOKEN + "/";

    public static void main(String[] args) {
        // Создание объекта GetUpdates с помощью Builder
        GetUpdates getUpdates = GetUpdates.builder()
                .offset(0)          // Начать с первого обновления
                .limit(10)          // Получить до 10 обновлений
                .timeout(30)        // Ждать до 30 секунд (long polling)
                .allowedUpdates(Arrays.asList("message", "callback_query")) // Только сообщения и callback
                .build();

        try {
            String jsonResponse = sendGetUpdatesRequest(getUpdates);
            System.out.println("Ответ от Telegram: " + jsonResponse);
        } catch (Exception e) {
            System.err.println("Ошибка при получении обновлений: " + e.getMessage());
        }
    }

    private static String sendGetUpdatesRequest(GetUpdates getUpdates) throws Exception {
        HttpClient client = HttpClient.newHttpClient();
        StringBuilder url = new StringBuilder(API_URL + "getUpdates?");

        // Формирование URL с параметрами
        if (getUpdates.getOffset() != null) {
            url.append("offset=").append(getUpdates.getOffset()).append("&");
        }
        if (getUpdates.getLimit() != null) {
            url.append("limit=").append(getUpdates.getLimit()).append("&");
        }
        if (getUpdates.getTimeout() != null) {
            url.append("timeout=").append(getUpdates.getTimeout()).append("&");
        }
        if (getUpdates.getAllowedUpdates() != null) {
            String allowedUpdates = String.join(",", getUpdates.getAllowedUpdates());
            url.append("allowed_updates=[").append(allowedUpdates).append("]&");
        }
        // Удаляем лишний символ '&' в конце
        url.setLength(url.length() - 1);

        // Создание и отправка HTTP-запроса
        HttpRequest request = HttpRequest.newBuilder()
                .uri(URI.create(url.toString()))
                .GET()
                .build();

        HttpResponse<String> response = client.send(request, HttpResponse.BodyHandlers.ofString());
        return response.body();
    }
}
```