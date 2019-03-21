## Event
Класс Event представляет собой статический глобальный класс, доступ к которому имеют все классы. Он нужен для выполнения команд в определенный момент времени.

Примером использования команды в классе `Event` может стать утренняя и вечерняя рассылка сообщений. Подробнее смотрите команды `MorningSpam` и `EveningSpam`.

Для реализовано:
```java
new Event().addCommand("07:00", new MorningSpam());
new Event().addCommand("20:05", new EveningSpam());
```

Первый аргумент требует время действия команды, а второй объект `ServiceCommand`, иначе говоря, служебная команда.

Рассмотрим его исходный код:
```java
public void addCommand(String time, ServiceCommand cmd){
        ArrayList<ServiceCommand> serviceCommands;
        if (timedCommands.containsKey(time)){
            serviceCommands = timedCommands.get(time);
        } else{
            serviceCommands = new ArrayList<>();
        }
        serviceCommands.add(cmd);
        timedCommands.put(time, serviceCommands);
    }
```

Также,
```java
static HashMap<String, ArrayList<ServiceCommand>> timedCommands = new HashMap<>();
```

|timedCommand||
|------------|-|
|ключ|Время срабатывания команды в формате hh:mm (24-часовой формат)|
|значение|Список команд, которые выполняться в указанное ключом время|

Фактическое исполнение программы происходит здесь:
```java
public void handlePerDay(){

        for(String time : timedCommands.keySet()) {
            if (!isTimeLocked(time)) {
                if (Date.getTimeNow().equals(time)) {
                    for (ServiceCommand cmd : timedCommands.get(time)) {
                        cmd.service();
                    }
                    lockTime(time);
                }
            }
        }
    }
```

|метод|назначение|
|-|-|
|lockTime(String time)| Блокирует time до наступления следующего дня. То есть на следующий день он снова будет автоматически разблокирован|
|isTimeLocked(String time)| Проверяет заблокировано ли время. Здесь же и происходит разблокировка времени. Например, если блокировка команды произошло вчера - он его разблокирует и вернет true. Поэтому не рекомендуется использовать другие методы проверки блокированного времени без реализации авто разблокировки|

#### Применение Event в кастомных командах
Добавить свою команду в расписание выполняемых команд - очень легко. Есть несколько способов это сделать. Рассмотрим основные две:
* **Добавление в блок инициализации**

```java
    {
        new Event().addCommand("20:00", new mySercieCommand());
    }
```
* **Реализация в методе**

```java
    void addToSchedule(){
        new Event().addCommand("13:00", this);
    }
```

В первом случае, стоит учесть, что команда не будет добавлена в расписание, если её не инициализируют.

Во втором случае, вам придется самим добавить свою команду в расписание. Это полезно, когда команда не обязательно должна выполняться каждый раз, а, например, по желанию.