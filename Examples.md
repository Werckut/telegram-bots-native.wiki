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