Команда для задания пользовательской клавиатуры

Синтаксис:
```
keyboard клавиатура_1 клавиатура_2 клавиатура_3 клавиатура_4
```

Пример:
```
keyboard hello world // две кнопки hello и world
```

Также можно задать цвет:
```
keyboard hello.positive world.negative // зеленая кнопка hello и красная world
```

Соответствия цветов:

|имя|цвет|
|---|----|
|negative|красный|
|primary|синий|
|positive|зеленый|
|default|серый|

Максимальное количество клавиш: 12

Чтобы очистить клавиатуру, введите:
```
keyboard reset
```

Его полезно использовать вместе с [командой Alias](https://github.com/AppLoidx/JavaBot/wiki/команда-Alias)
