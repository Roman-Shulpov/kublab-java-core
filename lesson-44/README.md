# Чтение из файла

## Условие и формат

Считай слово, запиши его в note.txt учебной папки, затем прочитай файл и выведи длину текста.

## Как подойти к задаче

Path.of создаёт путь, а не сам файл. Files.readString читает текст целиком и подходит для небольших файлов.

Если перепутать порядок операций, чтение завершится IOException ещё до записи.

## Примеры

Кавычки обозначают пробелы у краёв строки. При вводе кавычки не нужны.

### Пример 1

Ввод

    Луна

Вывод

    4

### Пример 2

Ввод

    Юг

Вывод

    2

## Тренировочный пример

Прочитай UTF-8 построчно. Files.newBufferedReader открывает файл. readLine() возвращает строку без символа переноса и null в конце. Файл создаётся в примере, чтобы его можно было запустить сразу.

Попробуй пример отдельно. Если копируешь его в учебный Main.java, оставь существующую строку package.

    public class Main {
        public static void main(String[] args) throws Exception {
            var path = java.nio.file.Files.createTempFile("kublab-", ".txt");
            try {
                java.nio.file.Files.writeString(path, "Луна\nМир");
                try (var reader = java.nio.file.Files.newBufferedReader(path)) {
                    String line;
                    while ((line = reader.readLine()) != null) System.out.println(line);
                }
            } finally {
                java.nio.file.Files.deleteIfExists(path);
            }
        }
    }

Вывод

    Луна
    Мир

## Самопроверка

Открой src/main/java/kublab/lesson44/Main.java, сохрани решение и запусти TaskTests рядом с ним. Сохрани первую строку package, чтобы IntelliJ различала уроки. Дополнительные классы можно объявить в том же файле без public. Печатай только оговорённый результат. После открытых примеров TaskTests отправит Main.java на проверку KubLab. Если все проверки пройдут, скопируй код зачёта из консоли и вставь его в этот урок KubLab.
