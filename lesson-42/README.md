# Сериализация (часть 3). Transient, serialVersionUID.

## Условие и формат

Прочитай имя и одноразовый номер. Создай Serializable класс с полем имени и transient int для номера. Сохрани и восстанови объект, выведи имя и восстановленный номер через пробел.

## Как подойти к задаче

transient отключает сохранение поля. При стандартном восстановлении int получает 0, а поле имени читается из потока.

Проверь, что печатаешь поле восстановленного объекта, а не прежний одноразовый номер.

## Примеры

Кавычки обозначают пробелы у краёв строки. При вводе кавычки не нужны.

### Пример 1

Ввод

    Луна 7

Вывод

    Луна 0

### Пример 2

Ввод

    Юг 0

Вывод

    Юг 0

## Тренировочный пример

Исключи временное поле. Класс с Serializable может быть записан в поток. transient оставляет cache за пределами потока, при чтении int получает 0. serialVersionUID участвует в проверке совместимости версии класса.

Попробуй пример отдельно. Если копируешь его в учебный Main.java, оставь существующую строку package.

    import java.io.ByteArrayInputStream;
    import java.io.ByteArrayOutputStream;
    import java.io.ObjectInputStream;
    import java.io.ObjectOutputStream;
    import java.io.Serializable;

    public class Main {
        static class Reading implements Serializable {
            private static final long serialVersionUID = 1L;
            int value = 17;
            transient int cache = 70;
        }

        public static void main(String[] args) throws Exception {
            var bytes = new ByteArrayOutputStream();
            try (var out = new ObjectOutputStream(bytes)) {
                out.writeObject(new Reading());
            }
            try (var in = new ObjectInputStream(new ByteArrayInputStream(bytes.toByteArray()))) {
                Reading restored = (Reading) in.readObject();
                System.out.println(restored.value + " " + restored.cache);
            }
        }
    }

Вывод

    17 0

## Самопроверка

Открой src/main/java/kublab/lesson42/Main.java, сохрани решение и запусти TaskTests рядом с ним. Сохрани первую строку package, чтобы IntelliJ различала уроки. Дополнительные классы можно объявить в том же файле без public. Печатай только оговорённый результат. После открытых примеров TaskTests отправит Main.java на проверку KubLab. Если все проверки пройдут, скопируй код зачёта из консоли и вставь его в этот урок KubLab.
