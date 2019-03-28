## Финальный отчет по спецзаданию за февраль - март
<hr>

- [Финальный отчет по спецзаданию за февраль - март](#%D1%84%D0%B8%D0%BD%D0%B0%D0%BB%D1%8C%D0%BD%D1%8B%D0%B9-%D0%BE%D1%82%D1%87%D0%B5%D1%82-%D0%BF%D0%BE-%D1%81%D0%BF%D0%B5%D1%86%D0%B7%D0%B0%D0%B4%D0%B0%D0%BD%D0%B8%D1%8E-%D0%B7%D0%B0-%D1%84%D0%B5%D0%B2%D1%80%D0%B0%D0%BB%D1%8C---%D0%BC%D0%B0%D1%80%D1%82)
- [Примеры использования](#%D0%BF%D1%80%D0%B8%D0%BC%D0%B5%D1%80%D1%8B-%D0%B8%D1%81%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D1%8F)
  - [Коллекции](#%D0%BA%D0%BE%D0%BB%D0%BB%D0%B5%D0%BA%D1%86%D0%B8%D0%B8)
    - [Контейнеры команд](#%D0%BA%D0%BE%D0%BD%D1%82%D0%B5%D0%B9%D0%BD%D0%B5%D1%80%D1%8B-%D0%BA%D0%BE%D0%BC%D0%B0%D0%BD%D0%B4)
    - [Поля в сериализуемых классах](#%D0%BF%D0%BE%D0%BB%D1%8F-%D0%B2-%D1%81%D0%B5%D1%80%D0%B8%D0%B0%D0%BB%D0%B8%D0%B7%D1%83%D0%B5%D0%BC%D1%8B%D1%85-%D0%BA%D0%BB%D0%B0%D1%81%D1%81%D0%B0%D1%85)
    - [Для модуля очереди](#%D0%B4%D0%BB%D1%8F-%D0%BC%D0%BE%D0%B4%D1%83%D0%BB%D1%8F-%D0%BE%D1%87%D0%B5%D1%80%D0%B5%D0%B4%D0%B8)
  - [Параметризованные типы.](#%D0%BF%D0%B0%D1%80%D0%B0%D0%BC%D0%B5%D1%82%D1%80%D0%B8%D0%B7%D0%BE%D0%B2%D0%B0%D0%BD%D0%BD%D1%8B%D0%B5-%D1%82%D0%B8%D0%BF%D1%8B)
  - [Потоки ввода-вывода](#%D0%BF%D0%BE%D1%82%D0%BE%D0%BA%D0%B8-%D0%B2%D0%B2%D0%BE%D0%B4%D0%B0-%D0%B2%D1%8B%D0%B2%D0%BE%D0%B4%D0%B0)


![sparkles](code-statistic.png)


В работе были использованы технологии для развертывания приложения в облаке и основные элементы Java (Java Core). Список терминов (за исключением тем представленных в первом семестре):

* Коллекции
* Параметризованные типы. Создание параметризуемых классов.
* Потоки ввода-вывода в Java. Создание своего модифицированного (легковесного) потока, для реализации обращения пользователя с отдельными программами.
* Работа с файлами в Java.
* Утилита javadoc. Особенности автоматического документирования кода в Java.
* Сетевое взаимодействие - клиент-серверная архитектура, основные протоколы, их сходства и отличия.
* Классы Socket и ServerSocket.
* Сериализация объектов.
* Интерфейс Serializable. Cериализация и десериализация полей и методов.
* Многопоточные программы. Концепции.
* Класс Thread и интерфейс Runnable.
* Java Stream APi.
* Технология JavaFX.
* Использование шаблонов проектирования
* Взаимодействие с базами данных. Протокол JDBC.
* Работа с датой и временем

Все перечисленные выше темы были использованы практически в той или иной мере.

## Примеры использования

### Коллекции
Collections Framework были использованы во многих местах, благодаря их функциональности. Но рассмотрим основные типы использования коллекций:

* Контейнеры команд и прочих служебных объектов
* Поля в сериализуемых классах
* Для модуля очереди

#### Контейнеры команд
Здесь можно привести статическое поле класса CommandManager:
```java
private static ArrayList<Command> commands = new ArrayList<>();
```
В нем хранились все вызываемые команды. У него был `getter`, с помощью которого другие классы могли получать список команд и манипулировать ими. Например, команда `help`:
```java
for (Command command : CommandManager.getCommands()){
    if (command.getName().equals(args[i])){
        if (garbage.contains(command.getName())){
            found = true;
            repeated = true;
            continue;
        } else garbage.add(command.getName());
        if (command instanceof Helpable){
            sb.append(args[i])
                    .append(":\n")
                    .append(((Helpable) command).getManual());
        } else {
            sb.append("Команда ")
                    .append(args[i])
                    .append(" не поддерживает расширенной документации");
        }
        found = true;
    }
}
```
Эта команда получив весь список, проверяла поддерживает ли команда документацию (интерфейс Helpable). Таким образом, она распределяла команды по блокам, те которые содержали описание и нет.

С помощью этой же команда, как приведено выше, можно было получить расширенную документацию( для этого вызывался метод `getManual()` у команды).

#### Поля в сериализуемых классах
О них будет рассказано в пункте с сериализацией объектов.

#### Для модуля очереди
Активно коллекции использовались в модуле для создания и редактирования очереди.

Благадоря их гибкости, можно было создавать очереди различных размеров. В осонове всех очередей лежал класс SimpleQueue, который содержал поле `queue`:
```java
/**seat on queue, person class*/
@Expose
protected TreeMap<Integer, Person> queue = new TreeMap<>();
```
Это был TreeMap, содержащий в качестве ключа место в очереди и значение в виде класс Person, представляющего студента.

Основными операциями были добавление и удаление с коллекции с проверкой существования:
```java
@Override
public void addPerson(Person... persons) {
    for (Person person: persons
         ) {
        if (!users.contains(person.getVKID())) {
            if (person.getId() < freeId) {
                person.setId(freeId);
            }
            if (queue.isEmpty()) {
                queue.put(freeId, person);
            } else {
                queue.put(queue.lastKey() + 1, person);
            }
            this.freeId++;
            this.stat.peopleCount++;
            addUserID(person.getVKID());
        }
    }
}
```
Также были реализации обмена местами:
```java
public void swap(int firstId, int secondId) throws PersonNotFoundException {
    Person firstPerson = null;
    Integer firstPersonKey = null;

    Person secondPerson = null;
    Integer secondPersonKey = null;

    for (Integer key: queue.keySet()
         ) {
        Person person = queue.get(key);
        int personId = person.getId();
        if (personId == firstId){
            firstPerson = person;
            firstPersonKey = key;
        }
        if (personId == secondId) {
            secondPerson = person;
            secondPersonKey = key;
        }
    }

    if (firstPerson != null && secondPerson != null) {
        queue.replace(firstPersonKey, secondPerson);
        queue.replace(secondPersonKey, firstPerson);
    } else{
        throw new PersonNotFoundException("Искомый персонаж не найден по ID");
    }
}
```
К сожалению, в такой архитектуре не было использования `Compareable` или `Comparator`. Но были использованы алгоритмы тасовки. Например, Фишера-Йетса:
```java
/**
 * Тасовка персонажей внутри очереди
 * Используется алгоритм тасовки Фишера-Йетса
 */
public void shuffle(){

    Collection<Person> personsList = queue.values();
    Person[] persons = personsList.toArray(new Person[personsList.size()]);

    for(int i=1;i<persons.length;i++){
        int r = LocaleMath.randInt(0, i);
        Person tmp = persons[r];
        persons[r] = persons[i];
        persons[i] = tmp;
    }

    TreeMap<Integer, Person> newQueue = new TreeMap<>();
    Integer key = 0;
    for (Person person: persons
         ) {
        newQueue.put(key, person);
        key++;
    }

    this.queue = newQueue;
}
```

### Параметризованные типы.
Они используются везде, где есть использование коллекций. Поэтому посмотрим создание параметризованных типов.

Я его использовал для форматированного вывода очереди:
```java
public class QueueFormatter<T> {
    public String format(T queue){
        if (queue instanceof TreeMap) {
            TreeMap treeQueue = (TreeMap) queue;
            if (!treeQueue.isEmpty()) {
                if (treeQueue.lastKey() instanceof Integer && treeQueue.get(treeQueue.lastKey()) instanceof Person) {
                    TreeMap<Integer, Person> checkedQueue = (TreeMap<Integer, Person>) treeQueue;
                    StringBuilder response = new StringBuilder();

                    for (Person person : checkedQueue.values()
                    ) {
                        response.append(person.getName()).append(" id: ").append(person.getId()).append("\n");
                    }

                    return response.toString();
                }
            }
        }

        return "";
    }
}
```
Вот его фактическое применение:
```java
String firstQueue =  new QueueFormatter<TreeMap<Integer, Person>>().format(queue);
String secondQueue =  
            new QueueFormatter<TreeMap<Integer, Person>>().format(this.secondQueue.getQueue());
```
В листингах приведены ранние версии программы, поэтому они могут отличаться от нынешней реализации.

### Потоки ввода-вывода
Они использовались при сериализации объектов, но самое интересное применение было в необходимости создания своего аналога. Я не назову его потоком вводом-вывода, но исполнял он похожую роль.

> Хоть это и велосипед, но мне было интересно самому сделать нечто подобное

Проблема возникла, когда я хотел импортировать в свой проект сторонний jar-файл, а именно `bcomp.jar` - эмулятор БЭВМ.

Мне нужно было организовать общение с пользователем со сторонним модулем (то есть это была не просто команда, а целая система) и при этом сохранять текущую сессию (все команды не сохраняли сессию).

Так как изначально сессия нигде не сохранялась, мне пришлось создать команду `session`, которая позволяла запускать отдельные потоки, которые не умирали, пока пользователь сам его не закночит.

Теперь когда дело оставалось за реализацией, я посмотрел исходный код `bcomp.jar`. Тут же появилась первая проблема, все выводы делались в стандартный поток вывода и реализованы были в нескольких местах (не систематизированно).

Времени много не оставалось и я сделал класс UserIOStream, который позволял общаться между двумя отдельными модулями:
```java
public class UserIOStream {
    private boolean available = false;
    private String userInput;

    public boolean available(){
        return available;
    }

    public String readString(){
        if (available){
            available = false;
            String response = userInput;
            userInput = null;
            return response;
        }

        return null;
    }

    public void writeln(String str){
        if (userInput!=null) userInput += str + "\n";
        else userInput = str;
        available = true;
    }
}
```

И когда я создавал потоки и модуль, который будет находится внутри, то передавал им два объекта `UserIOStream`, которые собственно отвечали за ввод и вывод.

Принцип работы внутри модуля был прост: читать входной поток (выходной для другого) и, если есть ответ, выполнить действия в соответствии со вводом и записать в поток вывода полученный результат.

За его пределами другой его поток после создания сохранялся в SessionManager - который занимался созданием потоков и распределением ввода.

В его основе лежало поле `TreeMap`:
```java
public class SessionManager {
    private static Map<Integer, Session> sessionMap = new HashMap<>();
    // ...
}
```
где Integer - это ID-пользователя, и Session - его сессия.

Класс Session:
```java
public class Session {
    private final int vkid;
    private final Mode mode;
    private final Thread sessionThread;
    //...
}
```
Класс Mode:
```java
public interface Mode extends Runnable {

    String getName();
    String getResponse(String input);
    String getResponse(Message message);

    void setOutput(UserIOStream output);
    void setInput(UserIOStream input);

    UserIOStream getInputStream();
    UserIOStream getOutputStream();
}
```

### Сетевое взаимодействие
К этом разделу я отнёс два типа: обращение к API VK посредством Java SDK и также
свой сервер, который обрабатывал входящие запросы, реализованной через SpringBoot.

#### Работа с VK APi
Она сводилась к обращению методам рассписанных [здесь](https://vk.com/dev/methods).

Благодаря уже готовому Java SDK, предоставленному самим VK, все операции сводились к
использованию специальных объектов.

Ядром для работы был класс `VKCore` ([листинг](https://github.com/AppLoidx/JavaBot/blob/master/src/main/java/vk/VKCore.java)).

В процессе инициализации к нему передавались все нужные токены (шифрованные ключи) и
конфигурации.

Пример:
```java
Properties prop = new Properties();
int groupId;
String access_token;
try {
   prop.load(new FileInputStream("src/main/resources/vkconfig.properties"));
   groupId = Integer.valueOf(prop.getProperty("groupId"));
   access_token = prop.getProperty("accessToken");
} catch (IOException e) {
   groupId = Integer.parseInt(System.getenv().get("GROUP_ID"));
   access_token = System.getenv().get("ACCESS_TOKEN");
}

actor = new GroupActor(groupId, access_token);
```
Использовались два вида, а если бы точнее источника информации. Это конфигурационный
файл `.properties` и системное окружение.

Локальный конфигурационный файл использовался для быстрого изменения конфигураций (очень
полезно в тестировании функционала), а системное окружение было использовано в
облачной среде heroku.com, следуя одному из 12 факторов приложений в облаке. [Ссылка на официальный сайт](https://12factor.net).

### Сериализация объектов
Всего я попробовал три типа сериализации (двое из них похожие).

#### Сериализация объектов в байт-код
Этот метод реализовать было легче всего и легко десериализовать. Необходимо было использовать лишь
`ObjectOutputStream`:
```java
@Override
public void saveQueue() throws IOException {
    final String FOLDER_NAME = "queue";
    Path pathToCatalog = Paths.get(FOLDER_NAME);
    if (Files.notExists(pathToCatalog)){
        new File("queue").mkdir();
    }
    String path = FOLDER_NAME + "/";
    ObjectOutputStream oos = new ObjectOutputStream(new FileOutputStream(path + this.name));
    oos.writeObject(this);
    oos.close();
}
```
Но в таком случае возникало множество проблем с десериализацией. Например, когда я вносил некоторые
изменения в класс реадиктрующий очередь. Это было не совсем критично, но самым
большим минусом было, то что сложно было реализовать какую-то иерархию классов, то есть
сохранялась лишь очередь определенного класса.

Просматривая исходный код Java VK SDK, я наткнулся на библиотеку `gson`, которую
VK использовать для десериализации полученных JSON data в POJO.

С этих пор я везде, где необходимо было испольовать сериализацию - использовал gson.

#### Сериализация в JSON
В основе `gson` лежала сериализация полей объекта. В принципе, было очень удобно,
используя классы как структуры данных, хранить их в БД. Но, кажется, это чем-то обижает
саму идею ООП и пользоваться классами как структурами данных неправильно. Но видя исходные коды
многих известных фреймворков, можно увидеть использование классов и как структуры данных.

Например, для классов очереди я сериализовывал лишь нужные поля:
```java
/**seat on queue, person class*/
@Expose
protected TreeMap<Integer, Person> queue = new TreeMap<>();

/** For statistic */
@Expose
protected Stat stat = new Stat();

/** Current place in queue*/
@Expose
private int currentPlace = 0;

/** Field for saving free ID*/
@Expose
private int freeId = 0;

/** Queue name */
@Expose
private String name;

/** Queue description*/
@Expose
private String description;
```
Для этого я использовал специальную аннотацию `@Expose`.

Также в проекте были лишь однозначно структурные объекты:
```java
public class Message {
    @SerializedName("message")
    private String message;
    @SerializedName("chat_id")
    private int chatId;
    @SerializedName("user_id")
    private int userId;
    @SerializedName("id")
    private int id;

    // getters, setters and toString() ...
}
```
### Многопоточность
Многопоточность требовалась в операциях, которые следовало делать в фоне. К ним
могут относиться рассылка утренних рассылок с расписанием, обработка одного сообщения
пользователя и режимы.

Обращение к VK API было ограничено, поэтому сервер производил одно обращение за 300мс, то есть `3.3 rps`
или же `200 rpm`. Но на самом деле, таких именно длинных команд почти не было, за исключением tesseract-ocr (конвертация
изображения в строковое представление).

### Технология JavaFX
Графический интерфейс был чем-то вроде макета и проверки работоспособности системы.
Для этого использовался SceneBuilder для создания fxml-структуры приложения.

Интерфейс включал в себя авторизацию и интерфейс для взаимодействия с очередью.

Использовались разные контейнеры (преимущественно AnchorLayout для адаптивности окна) и контроллеры
(преимущественно кнопки и поля ввода). Также для стилизации использовался `css`.

В общем и целом, мне понравилась работа с JavaFX, но недостатки, конечно, были. Например, меня
разочаровало, что я не могу даже использовать `transition` для плавной анимации через `css` и получались весьма
резкие переходы. А программная его реализация выглядела довольно громоздкой:
```java
final Timeline timeline = new Timeline();
timeline.setCycleCount(2);
timeline.setAutoReverse(true);
timeline.getKeyFrames().add(new KeyFrame(Duration.millis(4000),
        new KeyValue(menheraSprite.fitHeightProperty(), 190)));
timeline.getKeyFrames().add(new KeyFrame(Duration.millis(4000),
        new KeyValue(menheraSprite.fitWidthProperty(), 174)));
timeline.getKeyFrames().add(new KeyFrame(Duration.millis(4000),
        new KeyValue(menheraSprite.xProperty(), -20)));

timeline.play();
```
Хотя было несколько полезных репозиториев на GitHub с анимацией.
Например, [этот](https://github.com/Typhon0/AnimateFX)

### Паттерны проектирования
Некоторые из них были использованы умышленно, а некоторые случайно.

В самой архитектуре используется паттерн `Facade`, для предоставления интерфейса
и взаимодействия с командами.

Для самих команд я бы не сказал, что пользовался паттерном `Command`, так как
интерфейс Command, который использовался в проекте не поддерживал ту функциональность, представленную
в паттерне (потому что это было не нужно). Он использовался как контракт для все команд.

Паттерн "Chain of Responsibility" использовался в командах. Это было необходимо так
как команда должна была иметь определенное имя, а конфигурация задаваться ключами.

Паттерн "Interpetator" был использован для интерпретации специальных ключей в код
эмулятора БЭВМ [GitHub Wiki](https://github.com/AppLoidx/JavaBot/wiki/Сокращения-для-tracer)

### Взаимодействие с базами данных
При работе с базами данных использовался JDBC, без Hibernate и JPA.
```java
public void updateGroup(String group, int vkid) throws SQLException {
    PreparedStatement statement = connection.prepareStatement("UPDATE users SET group_name = ? WHERE vkid = ?");
    statement.setString(1,group);
    statement.setInt(2,vkid);
    statement.execute();
}
```
```java
public SavedQuestions getSavedQuestions(int vkid) throws SQLException {
  if (!checkUserExist(vkid)) return null;

  String sql = "SELECT saved_questions FROM users_questions_data WHERE vkid="+vkid;
  ResultSet rs = this.connection.createStatement().executeQuery(sql);

  if (rs.next()){
      return SavedQuestions.getInstanceFromJSON(rs.getString("saved_questions"));
  }
  return null;
}
```
Были использованы как `PreparedStatement`, так и `Statement` в зависимости от
ситуации и удобства использования. Но так как я преимущественно пользовался запросами
содержащие переменные, то чаще пользовался PreparedStatement.

### Работа с датой и временем
Такие работы проводились в операциях, которые нужно было делать в определенное время.
К ним относятся утренние рассылки и команды по расписанию.[Event](https://github.com/AppLoidx/JavaBot/wiki/Event)
```java
private int dayOfWeek = Calendar.getInstance().get(Calendar.DAY_OF_WEEK);
```
Также был реализован собственный класс [Date](https://github.com/AppLoidx/JavaBot/blob/master/src/main/java/core/modules/Date.java)

### Заключение
