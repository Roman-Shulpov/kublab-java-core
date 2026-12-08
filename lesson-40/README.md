# Сериализация (часть 1)

## Условие и формат

Прочитай имя и балл. Создай Serializable record Score, сохрани и прочитай его в памяти через объектные потоки, затем выведи балл.

## Как подойти к задаче

ObjectOutputStream записывает сериализуемый объект, ObjectInputStream восстанавливает его. Для учебного примера можно использовать ByteArrayOutputStream как хранилище.

Закрой поток записи перед чтением, чтобы данные и заголовок были полностью готовы.

## Примеры

Кавычки обозначают пробелы у краёв строки. При вводе кавычки не нужны.

### Пример 1

Ввод

    Луна 7

Вывод

    7

### Пример 2

Ввод

    Юг 0

Вывод

    0

## Тренировочный пример

Запиши объект и прочитай его обратно. ObjectOutputStream пишет объект в массив байтов через ByteArrayOutputStream. ObjectInputStream читает те же байты. Здесь десериализуются только данные, созданные этим же примером.

Попробуй пример отдельно. Если копируешь его в учебный Main.java, оставь существующую строку package.

    import java.io.ByteArrayInputStream;
    import java.io.ByteArrayOutputStream;
    import java.io.ObjectInputStream;
    import java.io.ObjectOutputStream;

    public class Main {
        public static void main(String[] args) throws Exception {
            var bytes = new ByteArrayOutputStream();
            try (var out = new ObjectOutputStream(bytes)) {
                out.writeObject("Луна");
            }
            try (var in = new ObjectInputStream(new ByteArrayInputStream(bytes.toByteArray()))) {
                String name = (String) in.readObject();
                System.out.println(name);
            }
        }
    }

Вывод

    Луна

## Самопроверка

Открой src/main/java/kublab/lesson40/Main.java, сохрани решение и запусти TaskTests рядом с ним. Сохрани первую строку package, чтобы IntelliJ различала уроки. Дополнительные классы можно объявить в том же файле без public. Печатай только оговорённый результат. После открытых примеров TaskTests отправит Main.java на проверку KubLab. Если все проверки пройдут, скопируй код зачёта из консоли и вставь его в этот урок KubLab.
