# ScheduleBot
> `ReplyKeyboardMarkup`, `InlineKeyboardMarkup`, `CallbackQuery`, `AnswerCallbackQuery`
```java
public final class ScheduleBot extends TelegramBot<LongPollingPolicy> {
    private final Map<String, String> schedules = new HashMap<>() {{
        put("Группа A", "Понедельник: Математика\nВторник: Физика");
        put("Группа B", "Понедельник: Химия\nВторник: Биология");
    }};
    private final List<String> events = Arrays.asList("Семинар по Java", "Воркшоп по Python", "Лекция по AI");
    private final List<Map.Entry<String, String>> scheduleList = schedules.entrySet().stream().collect(Collectors.toList());

    public ScheduleBot(String token) {
        super(token, new LongPollingPolicy(token));
    }

    @Override
    protected void onUpdateReceived(Update update) {
        if (update.hasMessage() && update.getMessage().hasText()) {
            Message message = update.getMessage();
            String chatId = message.getChat().getId().toString();
            String text = message.getText();

            if (text.equals("/start")) {
                ReplyKeyboardMarkup replyKeyboard = ReplyKeyboardMarkup.builder()
                        .keyboard(List.of(
                                List.of(
                                        KeyboardButton.builder().text("Посмотреть расписание").build(),
                                        KeyboardButton.builder().text("Записаться на мероприятие").build()
                                ),
                                List.of(
                                        KeyboardButton.builder().text("Посмотреть занятость аудитории").build()
                                )
                        ))
                        .resizeKeyboard(true)
                        .build();

                SendMessage sendMessage = SendMessage.builder()
                        .chatId(chatId)
                        .text("Привет! Выбери действие:")
                        .replyMarkup(replyKeyboard)
                        .build();
                sendMessage(sendMessage);
            } else if (text.equals("Посмотреть расписание")) {
                showSchedulePage(chatId, 0); // Показываем первую страницу
            } else if (text.equals("Записаться на мероприятие")) {
                InlineKeyboardMarkup inlineKeyboard = InlineKeyboardMarkup.builder()
                        .inlineKeyboard(List.of(
                                List.of(
                                        InlineKeyboardButton.builder()
                                                .text(events.get(0))
                                                .callbackData("event_0")
                                                .build(),
                                        InlineKeyboardButton.builder()
                                                .text(events.get(1))
                                                .callbackData("event_1")
                                                .build()
                                ),
                                List.of(
                                        InlineKeyboardButton.builder()
                                                .text(events.get(2))
                                                .callbackData("event_2")
                                                .build()
                                )
                        ))
                        .build();

                SendMessage sendMessage = SendMessage.builder()
                        .chatId(chatId)
                        .text("Выбери мероприятие для записи:")
                        .replyMarkup(inlineKeyboard)
                        .build();
                sendMessage(sendMessage);
            } else if (text.equals("Посмотреть занятость аудитории")) {
                SendMessage sendMessage = SendMessage.builder()
                        .chatId(chatId)
                        .text("Введи номер аудитории (например, 101):")
                        .build();
                sendMessage(sendMessage);
            } else if (text.matches("\\d+")) {
                String room = text;
                String status = isRoomOccupied(room) ? "занята" : "свободна";
                SendMessage sendMessage = SendMessage.builder()
                        .chatId(chatId)
                        .text("Аудитория " + room + " сейчас " + status + ".")
                        .build();
                sendMessage(sendMessage);
            }
        } else if (update.hasCallbackQuery()) {
            CallbackQuery callbackQuery = update.getCallbackQuery();
            String chatId = callbackQuery.getMessage().getChat().getId().toString();
            String data = callbackQuery.getData();
            int messageId = callbackQuery.getMessage().getMessageId();

            if (data.startsWith("schedule_")) {
                int page = Integer.parseInt(data.split("_")[1]);
                showSchedulePage(chatId, page, messageId);

                AnswerCallbackQuery answer = AnswerCallbackQuery.builder()
                        .callbackQueryId(callbackQuery.getId())
                        .text("Расписание обновлено!")
                        .showAlert(false)
                        .build();
                answerCallbackQuery(answer);
            } else if (data.startsWith("event_")) {
                int eventIndex = Integer.parseInt(data.split("_")[1]);
                String event = events.get(eventIndex);

                SendMessage sendMessage = SendMessage.builder()
                        .chatId(chatId)
                        .text("Ты успешно записался на \"" + event + "\"!")
                        .build();
                sendMessage(sendMessage);

                AnswerCallbackQuery answer = AnswerCallbackQuery.builder()
                        .callbackQueryId(callbackQuery.getId())
                        .text("Запись подтверждена!")
                        .showAlert(true)
                        .build();
                answerCallbackQuery(answer);
            } else if (data.equals("noop")) {
                AnswerCallbackQuery answer = AnswerCallbackQuery.builder()
                        .callbackQueryId(callbackQuery.getId())
                        .build();
                answerCallbackQuery(answer);
            }
        }
    }

    private void showSchedulePage(String chatId, int page) {
        showSchedulePage(chatId, page, null);
    }

    private void showSchedulePage(String chatId, int page, Integer messageId) {
        if (page < 0 || page >= scheduleList.size()) {
            return; // Некорректная страница
        }

        Map.Entry<String, String> schedule = scheduleList.get(page);
        String group = schedule.getKey();
        String scheduleText = schedule.getValue();

        InlineKeyboardMarkup inlineKeyboard = InlineKeyboardMarkup.builder()
                .inlineKeyboard(List.of(
                        List.of(
                                page > 0 ? InlineKeyboardButton.builder()
                                        .text("⬅ Назад")
                                        .callbackData("schedule_" + (page - 1))
                                        .build() : InlineKeyboardButton.builder()
                                        .text(" ")
                                        .callbackData("noop")
                                        .build(),
                                page < scheduleList.size() - 1 ? InlineKeyboardButton.builder()
                                        .text("Вперёд ➡")
                                        .callbackData("schedule_" + (page + 1))
                                        .build() : InlineKeyboardButton.builder()
                                        .text(" ")
                                        .callbackData("noop")
                                        .build()
                        )
                ))
                .build();

        String messageText = "Расписание для " + group + ":\n" + scheduleText + "\nСтраница " + (page + 1) + " из " + scheduleList.size();

        if (messageId == null) {
            SendMessage sendMessage = SendMessage.builder()
                    .chatId(chatId)
                    .text(messageText)
                    .replyMarkup(inlineKeyboard)
                    .build();
            sendMessage(sendMessage);
        } else {
            EditMessageText editMessage = EditMessageText.builder()
                    .chatId(chatId)
                    .messageId(messageId)
                    .text(messageText)
                    .replyMarkup(inlineKeyboard)
                    .build();
            editMessageText(editMessage);
        }
    }

    private boolean isRoomOccupied(String room) {
        return Integer.parseInt(room) % 2 == 0;
    }

    public static void main(String[] args) {
        ScheduleBot bot = new ScheduleBot("BOT_TOKEN");
        bot.start();
    }
}
```

```
package io.github.werckut;

import io.github.werckut.bot.LongPollingPolicy;
import io.github.werckut.bot.TelegramBot;
import io.github.werckut.bot.method.AnswerCallbackQuery;
import io.github.werckut.bot.method.EditMessageText;
import io.github.werckut.bot.method.SendMessage;
import io.github.werckut.bot.type.*;

import java.util.List;

/**
 * SimpleEditBot - пример бота, который демонстрирует работу с inline-кнопками и редактированием сообщений.
 * Бот отправляет сообщение с двумя кнопками "Да" и "Нет", а при нажатии редактирует сообщение и отвечает через callback.
 */
public final class SimpleEditBot extends TelegramBot<LongPollingPolicy> {

    public SimpleEditBot(String token) {
        // Передаём токен и политику long polling в конструктор базового класса
        super(token, new LongPollingPolicy(token));
    }

    @Override
    protected void onUpdateReceived(Update update) {
        // Проверяем, есть ли в обновлении текстовое сообщение от пользователя
        if (update.hasMessage() && update.getMessage().hasText()) {
            Message message = update.getMessage();
            String chatId = message.getChat().getId().toString(); // Извлекаем ID чата
            String text = message.getText(); // Получаем текст сообщения

            // Реагируем на команду /start
            if (text.equals("/start")) {
                // Создаём inline-клавиатуру с двумя кнопками: "Да" и "Нет"
                InlineKeyboardMarkup inlineKeyboard = InlineKeyboardMarkup.builder()
                        .inlineKeyboard(List.of(
                                List.of(
                                        // Кнопка "Да" с callbackData "yes"
                                        InlineKeyboardButton.builder()
                                                .text("Да")
                                                .callbackData("yes")
                                                .build(),
                                        // Кнопка "Нет" с callbackData "no"
                                        InlineKeyboardButton.builder()
                                                .text("Нет")
                                                .callbackData("no")
                                                .build()
                                )
                        ))
                        .build();

                // Создаём сообщение с текстом и inline-клавиатурой
                SendMessage sendMessage = SendMessage.builder()
                        .chatId(chatId)
                        .text("Хочешь изменить это сообщение?")
                        .replyMarkup(inlineKeyboard)
                        .build();

                try {
                    // Отправляем сообщение в чат
                    sendMessage(sendMessage);
                } catch (Exception e) {
                    System.err.println("Ошибка отправки сообщения: " + e.getMessage());
                }
            }
        } 
        // Проверяем, есть ли callback-запрос от inline-кнопки
        else if (update.hasCallbackQuery()) {
            CallbackQuery callbackQuery = update.getCallbackQuery();
            String chatId = callbackQuery.getMessage().getChat().getId().toString(); // ID чата
            int messageId = callbackQuery.getMessage().getMessageId(); // ID сообщения для редактирования
            String data = callbackQuery.getData(); // Данные с кнопки ("yes" или "no")

            // Обрабатываем нажатие кнопки "Да"
            if (data.equals("yes")) {
                // Создаём запрос для редактирования текста сообщения
                EditMessageText editMessage = EditMessageText.builder()
                        .chatId(chatId)
                        .messageId(messageId)
                        .text("Ты выбрал 'Да'! Сообщение изменено.")
                        .build();

                try {
                    // Редактируем исходное сообщение
                    editMessageText(editMessage);
                } catch (Exception e) {
                    System.err.println("Ошибка редактирования сообщения: " + e.getMessage());
                }

                // Отправляем подтверждение через callback (всплывающее уведомление)
                AnswerCallbackQuery answer = AnswerCallbackQuery.builder()
                        .callbackQueryId(callbackQuery.getId())
                        .text("Выбор 'Да' принят!")
                        .showAlert(true) // Показать всплывающее окно
                        .build();

                try {
                    // Отправляем ответ на callback-запрос
                    answerCallbackQuery(answer);
                } catch (Exception e) {
                    System.err.println("Ошибка ответа на callback: " + e.getMessage());
                }
            } 
            // Обрабатываем нажатие кнопки "Нет"
            else if (data.equals("no")) {
                // Редактируем сообщение с другим текстом
                EditMessageText editMessage = EditMessageText.builder()
                        .chatId(chatId)
                        .messageId(messageId)
                        .text("Ты выбрал 'Нет'. Ничего страшного!")
                        .build();

                try {
                    editMessageText(editMessage);
                } catch (Exception e) {
                    System.err.println("Ошибка редактирования сообщения: " + e.getMessage());
                }

                // Отправляем подтверждение без всплывающего окна
                AnswerCallbackQuery answer = AnswerCallbackQuery.builder()
                        .callbackQueryId(callbackQuery.getId())
                        .text("Выбор 'Нет' принят")
                        .showAlert(false) // Без всплывающего окна
                        .build();

                try {
                    answerCallbackQuery(answer);
                } catch (Exception e) {
                    System.err.println("Ошибка ответа на callback: " + e.getMessage());
                }
            }
        }
    }

    // Точка входа для запуска бота
    public static void main(String[] args) {
        // Замените "YOUR_BOT_TOKEN" на токен вашего бота от BotFather
        SimpleEditBot bot = new SimpleEditBot("YOUR_BOT_TOKEN");
        bot.start(); // Запускаем long polling
    }
}
```