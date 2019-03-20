# Абстрактный супер-класс Queue
**Применение:** Класс-обертка для всех типов очередей
<br>
**Определение:** _public abstract class_ Queue implements Serializable
<br><br>
**Методы:**<br><br>

|Методы|
| ---- |
| _Сохранение очереди в файл (сериализация)_ <br>**_public abstract void_ `saveQueue()` throws IOException;**|
| _Возвращает имя очереди_ <br>**_public abstract String_ `getQueueName()`;**|
| _Возвращает описание очереди_ <br>**_public abstract String_ `getDescription()`;**|
| _Проверка на содержимое очереди_ <br>**_public abstract boolean_ `isEmpty()`;**|
| _Добавляет персонажей в очередь_ <br>**_public abstract void_ `addPerson(Person... persons)`;** |
| _Удаляет персонажей по id_ <br>**_public abstract void_ `deletePerson(int ... ids)`;**|
| _Возвращает id текущего в очереди персонажа_ <br>**_public abstract int_ `getCurrentPersonID()`;** <br>**_public abstract int_ `getNextPersonID(int step)`;** |
| _Возвращает объект текущего в очереди персонажа_ <br>**_public abstract Person_ `getCurrentPerson()`;**|
| _Получение персонажа по идентификатору_ <br>**_public abstract Person_ `getPerson(int id)`;**|
| _Прохождение кем-то очереди_ <br>**_public abstract void_ `personPassed(int id)`;**|
| _Проверка на существование указанного id в очереди_<br>**_public abstract boolean_ `checkExist(int id)`;**<br>**_public abstract boolean_ `checkExist(int ... ids)`;**|

