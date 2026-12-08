# Сериализация (часть 2). Сериализация массивов.

## Условие и формат

Прочитай три целых числа. Сериализуй int[] в память, восстанови его и выведи последний элемент.

## Как подойти к задаче

Массив примитивов поддерживает Serializable. Массив ссылок также потребует сериализуемых объектов внутри.

Байтовый формат ObjectOutputStream предназначен для машинного чтения, Arrays.toString — для человека.

## Примеры

Кавычки обозначают пробелы у краёв строки. При вводе кавычки не нужны.

### Пример 1

Ввод

    7 3 4

Вывод

    4

### Пример 2

Ввод

    0 1 -1

Вывод

    -1

## Тренировочный пример

Сохрани массив одним объектом. int[] поддерживает сериализацию. Передай весь массив в writeObject. Результат readObject имеет тип Object, поэтому его приводим обратно к int[].

Попробуй пример отдельно. Если копируешь его в учебный Main.java, оставь существующую строку package.

    import java.io.ByteArrayInputStream;
    import java.io.ByteArrayOutputStream;
    import java.io.ObjectInputStream;
    import java.io.ObjectOutputStream;
    import java.util.Arrays;

    public class Main {
        public static void main(String[] args) throws Exception {
            int[] values = {4, 0, -1};
            var bytes = new ByteArrayOutputStream();
            try (var out = new ObjectOutputStream(bytes)) {
                out.writeObject(values);
            }
            try (var in = new ObjectInputStream(new ByteArrayInputStream(bytes.toByteArray()))) {
                int[] restored = (int[]) in.readObject();
                System.out.println(Arrays.toString(restored));
            }
        }
    }

Вывод

    [4, 0, -1]

## Самопроверка

Открой src/main/java/kublab/lesson41/Main.java, сохрани решение и запусти TaskTests рядом с ним. Сохрани первую строку package, чтобы IntelliJ различала уроки. Дополнительные классы можно объявить в том же файле без public. Печатай только оговорённый результат. После открытых примеров TaskTests отправит Main.java на проверку KubLab. Если все проверки пройдут, скопируй код зачёта из консоли и вставь его в этот урок KubLab.
