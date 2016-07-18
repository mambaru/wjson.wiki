Для описания сериализации простых типов используется конструкция ```value```:

```cpp
template<typename T, int R = -1>
struct value
{
  typedef T target;
  typedef serializerT< value<char, R> > serializer;
};
```

* **T**, **target** - bool, интегральный тип, тип с плавающей точкой, ```std::string```, ```std::vector<char>``` или ```char[N]```
* **R** - в зависимости от контекста размер резерва для контейнера строк или формат сериализации для чисел с плавающей точкой
* **serializer** - сериализатор/десериализатор

| Тип            | Допустимые значения R | Примечание |
| ------------------- | ------------ | ------- |
| bool                | R=-1     | R не используется, прочие значения не допустимы |
| char                | R=-1     | -"- |
| unsigned char       | R=-1     | -"- |
| short               | R=-1     | -"- |
| unsigned short      | R=-1     | -"- |
| int                 | R=-1     | -"- |
| unsigned int        | R=-1     | -"- |
| long int            | R=-1     | -"- |
| unsigned long       | R=-1     | -"- |
| long long           | R=-1     | -"- |
| unsigned long long  | R=-1     | -"- |
| float               | R>=0     | При ```R==0``` - сериализация в формате с плавающей точкой. При ```R>0``` - сериализация в формате с фиксированной точкой, где ```R``` - число знаков после запятой  |
| double              | R>=0     | -"- |
| long double         | R>=0     | -"- |
| std::string         | R>=0     | R - резервирование при десериализации (```std::string::reserve(R)```). По умолчанию, при R=-1, ```64``` байта |
| std::vector<char>   | R>=0     | -"-|
| char[N]             | R=-1     | R не используется, прочие значения не допустимы |

### bool 

Сериализация в ```true``` и ```false```. Десериализация возможна также только строго из этих значений.

```cpp
  /* Правильный формат. Вывод: true */
  bool flag = false;
  std::string json="true";
  ::wjson::value<bool>::serializer()(flag, json.begin(), json.end(), 0);
  std::cout << std::boolalpha;
  std::cout << flag << std::endl;

  /* Неправильный формат. Вывод: false */
  flag = false;
  json="1";
  ::wjson::value<bool>::serializer()(flag, json.begin(), json.end(), 0);
  std::cout << flag << std::endl;

  /* Неправильный формат с обработкой ошибки. Вывод: false: Invalid Bool*/
  flag = false;
  json="1";
  ::wjson::json_error e;
  ::wjson::value<bool>::serializer()(flag, json.begin(), json.end(), &e);
  std::cout << flag << ": ";
  std::cout << ::wjson::strerror::message(e) << std::endl;
```

Вывод:
```
true
false
false: Invalid Bool
```

### Интегральные типы 

### Числа с плавающей точкой 

### Строки

### Специализации для пользовательских типов
