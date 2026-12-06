# Запись в файл

## Условие и формат

Считай два слова. Запиши их в report.txt по одному на строку, затем прочитай и выведи вторую строку.

## Как подойти к задаче

Files.writeString по умолчанию заменяет содержимое. Для добавления к существующему файлу можно выбрать APPEND.

Два вызова writeString без APPEND оставят только результат последней записи.

## Примеры

Кавычки обозначают пробелы у краёв строки. При вводе кавычки не нужны.

### Пример 1

Ввод

    Луна Мир

Вывод

    Мир

### Пример 2

Ввод

    Юг Юг

Вывод

    Юг

## Тренировочный пример

Запиши текст, затем допиши строку. Первый writeString записывает текст, заменяя содержимое. Опция APPEND у второго вызова добавляет текст в конец. readString показывает, что получилось.

Попробуй пример отдельно. Если копируешь его в учебный Main.java, оставь существующую строку package.

    public class Main {
        public static void main(String[] args) throws Exception {
            var path = java.nio.file.Files.createTempFile("kublab-", ".txt");
            try {
                java.nio.file.Files.writeString(path, "Луна\n");
                java.nio.file.Files.writeString(path, "Мир", java.nio.file.StandardOpenOption.APPEND);
                System.out.println(java.nio.file.Files.readString(path));
            } finally {
                java.nio.file.Files.deleteIfExists(path);
            }
        }
    }

Вывод

    Луна
    Мир

## Самопроверка

Открой src/main/java/kublab/lesson48/Main.java, сохрани решение и запусти TaskTests рядом с ним. Сохрани первую строку package, чтобы IntelliJ различала уроки. Дополнительные классы можно объявить в том же файле без public. Печатай только оговорённый результат. После открытых примеров TaskTests отправит Main.java на проверку KubLab. Если все проверки пройдут, скопируй код зачёта из консоли и вставь его в этот урок KubLab.
