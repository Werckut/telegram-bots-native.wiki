```java
import com.google.gson.FieldNamingPolicy;
import com.google.gson.Gson;
import io.github.werckut.bot.ManualPolicy;
import io.github.werckut.bot.TelegramBot;
import io.github.werckut.bot.method.GetUpdates;
import io.github.werckut.bot.type.Update;

import java.util.Arrays;
import java.util.List;

public final class UpdateFetcher extends TelegramBot<ManualPolicy> {
    private static final String BOT_TOKEN = "BOT_TOKEN"; // Замените на ваш токен
    private static final Gson gson = new Gson().newBuilder()
            .setFieldNamingPolicy(FieldNamingPolicy.LOWER_CASE_WITH_UNDERSCORES)
            .create();

    public UpdateFetcher(String token) {
        super(token, new ManualPolicy());
    }

    public static void main(String[] args) {
        UpdateFetcher updateFetcher = new UpdateFetcher(BOT_TOKEN);
        updateFetcher.start();
    }

    @Override
    public void start() {
        GetUpdates getUpdates = GetUpdates.builder()
                .offset(0)                                                   // Начать с первого обновления
                .limit(10)                                                   // Получить до 10 обновлений
                .timeout(30)                                                 // Ждать до 30 секунд (long polling)
                .allowedUpdates(Arrays.asList("message", "callback_query"))  // Только сообщения и callback
                .build();

        try {
            List<Update> updates = getUpdates(getUpdates);
            updates.forEach(this::onUpdateReceived);
        } catch (Exception e) {
            System.err.println("Ошибка при получении обновлений: " + e.getMessage());
        }
    }

    @Override
    protected void onUpdateReceived(Update update) {
        System.out.println("Ответ от Telegram: " + gson.toJson(update));
    }
}
```