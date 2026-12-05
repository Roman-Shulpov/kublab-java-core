# KubLab · Исключения, файлы и продвинутые темы

1. Установи [IntelliJ IDEA](https://www.jetbrains.com/idea/download/) и [Git](https://git-scm.com/downloads). В IntelliJ IDEA открой Project Structure → Project SDK и установи JDK 21 через Download JDK.
2. В уроке нажми «Скопировать ссылку для клонирования». В IntelliJ IDEA открой Git → Clone или Clone Repository и вставь адрес. Если хочешь отправлять изменения на GitHub, сначала сделай Fork и скопируй HTTPS-адрес своей копии. Уже клонировал? Используй Git → Pull.
3. Открой корневой pom.xml как проект и импортируй Maven. Каждая папка урока — отдельный модуль, поэтому Main и TaskTests не конфликтуют.
4. Открой описание в README.md урока. Напиши решение в Main.java. Запусти его зелёной стрелкой у main. Для открытых проверок запусти TaskTests из той же папки. В терминале: javac -encoding UTF-8 Main.java TaskTests.java, затем java TaskTests.
5. Получишь ключ подключения в модуле 0 (https://kubteam.ru/KubLab/course/java-basics/setup). Вставь его, когда TaskTests спросит. Скопируй «Код зачёта» из консоли и вставь его в уроке. Форма сама поставит тире и переведёт буквы в верхний регистр. Код действует 30 минут.

Локальные тесты показывают открытые примеры. Код выдаёт KubLab после серверной проверки. Ветки для отдельных уроков не нужны.

## Уроки

- [36. Исключения (часть 1). Обработка исключений.](lesson-36/README.md)
- [37. Исключения (часть 2). Выбрасывание исключений.](lesson-37/README.md)
- [38. Исключения (часть 3). Checked и Unchecked исключения.](lesson-38/README.md)
- [39. Исключения (часть 4)](lesson-39/README.md)
- [40. Сериализация (часть 1)](lesson-40/README.md)
- [41. Сериализация (часть 2). Сериализация массивов.](lesson-41/README.md)
- [42. Сериализация (часть 3). Transient, serialVersionUID.](lesson-42/README.md)
- [43. Анонимные классы](lesson-43/README.md)
- [44. Чтение из файла](lesson-44/README.md)
- [45. Абстрактные классы](lesson-45/README.md)
- [46. Метод equals() и String Pool](lesson-46/README.md)
- [47. Вложенные классы](lesson-47/README.md)
- [48. Запись в файл](lesson-48/README.md)
- [49. Enum (Перечисления)](lesson-49/README.md)
- [50. Рекурсия](lesson-50/README.md)
- [Проект: Импорт показаний](project-105/README.md)
- [Проект: Архив показаний](project-106/README.md)
- [Проект: Сумма цифр](project-107/README.md)
