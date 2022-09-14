_Класс Noun позволяет управлять словом как существительным, то есть изменять его по числам и падежам_
## Создание
Чтобы создать объект класса Noun, воспользуйтесь конструктором:

> [C++] `Noun <имя объекта>(<слово русскими буквами>, Cases::<Падеж>, Number::<число>, Gender::<род>, Animacy::<одушевлённость>)`  
> [C#] `Noun <имя объекта> = new Noun(<слово русскими буквами>, Cases.<Падеж>, Number.<число>, Gender.<род>, Animacy.<одушевлённость>)`  

## Методы
Вызывайте методы у объектов класса Noun, чтобы управлять словом

### 1. change_case(Case)
Меняет падеж имени существительного. Требуется, чтобы у слова был указан его падеж

> `<имя объекта>.change_case(Cases::<падеж>)`

> Например:
>
> `Noun table("Стол", Cases::Nominative, Number::Singular);`   
> `table.change_case(Cases::Genetive);` // Стола  
> `table.change_case(Cases::Dative);` // Столу

Функция возвращает строку с изменённым словом, а также изменяет слово внутри своего объекта


### 2. change_number(Number)
Меняет число имени существительного. Требуется, чтобы у слова было указано его число

> `<имя объекта>.change_number(Number::<число>)`

> Например:
>
> `Noun table("Стол", Cases::Nominative, Number::Singular);`   
> `table.change_number(Number::Plural);` // Столы  

Функция возвращает строку с изменённым словом, а также изменяет слово внутри своего объекта


### 3. change_word(Case, Number)
Меняет падеж и число имени существительного. Требуется, чтобы у слова были указаны его падеж и число

> `<имя объекта>.change_word(Case::<падеж>, Number::<число>)`

> Например:
>
> `Noun table("Стол", Cases::Nominative, Number::Singular);`   
> `table.change_word(Cases::Dative, Number::Plural);` // Столам  

Функция возвращает строку с изменённым словом, а также изменяет слово внутри своего объекта  
По сути, данный метод является комбинацией методов change_case и change_number, вызванных подряд


### 4. conjugate(Case, Number)
Возвращает существительное в нужном падеже и числе. В отличие от change_word, эта функция не меняет слово внутри объекта

> `<имя объекта>.conjugate(Case::<падеж>, Number::<число>)`

> Например:
>
> `Noun table("Стол", Cases::Nominative, Number::Singular);`   
> `string str = table.conjugate(Cases::Dative, Number::Plural);` // Столам  

Функция возвращает строку с изменённым словом


### 5. build_adjective(Gender)
Превращает существительное в прилагательное

> `<переменная типа Adjective> = <имя объекта>.build_adjective(Gender::<род>)`

Функция возвращает объект класса Adjective, содержащий прилагательное, образованное от существительного


### 6. detect_gender(void)
Определяет род существительного и возвращает его

> `<имя объекта>.detect_gender()`

Если род существительного был указан в конструкторе, то функция просто возвращает его. В ином случае Errusiera определяет род существительного самостоятельно 


### 7. serialize(void)
Сериализует объект, то есть конвертирует его в строку (std::string) в формате JSON

> `<имя объекта>.serialize()`

> Например:
>
> `using namespace std;`  
> `Noun computer("Компьютера", Cases::Genetive, Number::Singular);`   
> `string serialized_object = computer.serialize();`  

Функция возвращает строку в формате JSON


### 8. deserialize(string)
Десериализует строку формата JSON, то есть конвертирует её в объект типа Noun

> `<переменная типа Noun> = Noun::deserialize(<переменная типа std::string>)`

> Например:
>
> `using namespace std;`  
> `string cow_string = "{\"word\":\"Корова\",\"word_case\":\"Nominative\",\"word_number\":\"Singular\",\"word_nominative\":\"Корова\"}";`  
> `Noun cow = Noun::deserialize(cow_string);`   

Функция возвращает объект класса Noun с параметрами сериализованного объекта