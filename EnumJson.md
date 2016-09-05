[<< Назад](http://github.lan/cpp/wjson/wikis/home)

Описание для перечислений (enum) в общем похоже на описание объектов:

```cpp
template< typename T, typename L>
struct enumerator;
```

* **T** - сериализуемый тип (```enum```, ```enum class``` или интегральный тип)
* **L** - JSON-описание полей (список) сериализуемого типа ```wjson::member_list```

JSON-описание для элемента перечисления:
```cpp
template<typename N, typename T, T v>
struct enum_value;
```
* **N** - текст связанный с эти значением
* **T** - тип значения
* **M** - значение связанное с указанным текстом

Пример:

```cpp
#include <wjson/json.hpp>
#include <wjson/strerror.hpp>
#include <iostream>

struct counter
{
  typedef enum
  {
    one = 1,
    two = 2,
    three = 4,
    four = 8,
    five = 16,
    six  = 32
  } type;
};

struct counter_json
{
  JSON_NAME(one)
  JSON_NAME(two)
  JSON_NAME(three)
  JSON_NAME(four)
  JSON_NAME(five)
  JSON_NAME2(n_six, "Привет мир!")

  typedef ::wjson::enumerator<
    counter::type,
    ::wjson::member_list<
      ::wjson::enum_value< n_one,  counter::type, counter::one>,
      ::wjson::enum_value< n_two,  counter::type, counter::two>,
      ::wjson::enum_value< n_three,counter::type, counter::three>,
      ::wjson::enum_value< n_four, counter::type, counter::four>,
      ::wjson::enum_value< n_five, counter::type, counter::five>,
      ::wjson::enum_value< n_six,  counter::type, counter::six>
    > 
  > type;

  typedef type::serializer serializer;
  typedef type::target target;
  typedef type::member_list member_list; 
};

int main()
{
  typedef ::wjson::array< std::vector< counter_json > > array_counter_json;

  std::vector< counter::type > cl;
  std::string json = "[\"one\",\"two\",\"three\"]";
  std::cout << json << std::endl;
  
  array_counter_json::serializer()( cl, json.begin(), json.end(), nullptr );
  cl.push_back(counter::four);
  cl.push_back(counter::five);
  cl.push_back(counter::six);

  array_counter_json::serializer()(cl, std::ostream_iterator<char>(std::cout) );
  std::cout << std::endl;
}
```
Вывод:
```cpp
["one","two","three"]
["one","two","three","four","five","Привет мир!"]
```

Обратите внимание, что со значением можно связывать любой текст. Это очень удобно для передачи кодов ошибок:

```cpp
#include <wjson/json.hpp>
#include <wjson/strerror.hpp>
#include <iostream>

enum class error_code
{
  ValidJSON = 0,
  InvalidJSON = 1,
  ParseError = 2
};

struct error
{
  int code;
};

struct code_json
{
  JSON_NAME2(ValidJSON, "Valid JSON.")
  JSON_NAME2(InvalidJSON, "Invalid JSON.")
  JSON_NAME2(ParseError, "Parse Error.")
 
  typedef ::wjson::enumerator<
    int,
    ::wjson::member_list<
      ::wjson::enum_value< ValidJSON,   int, static_cast<int>(error_code::ValidJSON)>,
      ::wjson::enum_value< InvalidJSON, int, static_cast<int>(error_code::InvalidJSON)>,
      ::wjson::enum_value< ParseError,  int, static_cast<int>(error_code::ParseError)>
    > 
  > type;

  typedef type::serializer serializer;
  typedef type::target target;
  typedef type::member_list member_list; 
};

struct error_json
{
  JSON_NAME(code)
  JSON_NAME(message)
 
  typedef ::wjson::object<
    error,
    ::wjson::member_list<
      ::wjson::member< n_code,    error, int, &error::code>,
      ::wjson::member< n_message, error, int, &error::code, code_json>
    > 
  > type;

  typedef type::serializer serializer;
  typedef type::target target;
  typedef type::member_list member_list; 
};

int main()
{
  error e;
  e.code = static_cast<int>(error_code::InvalidJSON);
  error_json::serializer()(e, std::ostream_iterator<char>(std::cout) );
  std::cout << std::endl;
}
```
Вывод:
```sh
{"code":1,"message":"Invalid JSON."}
```


Для сериализации числа в виде набора флагов:
```cpp
template< typename T, typename L, char Sep = ','>
struct flags;
```
* **T** - сериализуемый тип (```enum```, ```enum class``` или интегральный тип)
* **L** - JSON-описание полей (список) сериализуемого типа ```wjson::member_list``` с перечислением элементов ```wjson::enum_value```
* **Sep** - если в качество разделителя указана запятая, то сериализуеться в JSON-массив, в остальных случаях в JSON-строку, в которой элементы разделены указанным символом.

Пример:

```cpp
#include <wjson/json.hpp>
#include <wjson/strerror.hpp>
#include <iostream>

template<char S>
struct flags_json
{
  JSON_NAME2(w1, "жил")
  JSON_NAME2(w2, "был")
  JSON_NAME2(w4, "у")
  JSON_NAME2(w8, "бабушки")
  JSON_NAME2(w16, "серенький")
  JSON_NAME2(w32, "козлик")
 
  typedef ::wjson::flags<
    int,
    ::wjson::member_list<
      ::wjson::enum_value< w1, int, 1>,
      ::wjson::enum_value< w2, int, 2>,
      ::wjson::enum_value< w4, int, 4>,
      ::wjson::enum_value< w8, int, 8>,
      ::wjson::enum_value< w16, int, 16>,
      ::wjson::enum_value< w32, int, 32>
    >,
    S
  > type;

  typedef typename type::serializer serializer;
  typedef typename type::target target;
  typedef typename type::member_list member_list; 
};

int main()
{
  std::string json = "\"жил был серенький козлик\"";
  int val = 0;
  flags_json<' '>::serializer()(val, json.begin(), json.end(), 0 );
  std::cout << val << std::endl;

  flags_json<' '>::serializer()(63, std::ostream_iterator<char>(std::cout) );
  std::cout << std::endl;

  flags_json<','>::serializer()(48, std::ostream_iterator<char>(std::cout) );
  std::cout << std::endl;

  flags_json<'|'>::serializer()(51, std::ostream_iterator<char>(std::cout) );
  std::cout << std::endl;
}
```
Вывод:
```sh
51
"жил был у бабушки серенький козлик"
["серенький","козлик"]
"жил|был|серенький|козлик"
```
[<< Назад](http://github.lan/cpp/wjson/wikis/home)