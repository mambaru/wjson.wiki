[<< Назад](http://github.lan/cpp/wjson/wikis/home)

Поддерживаются ассоциативные контейнеры:

* map
* multimap
* unordered_map
* unordered_multimap

А также контейнеры пар (ключ+значение)

* vector
* deque
* list
* set

```cpp
template<typename C, int R=-1>
struct dict;
```
* **C** - описание типа контейнера 
* **R** - размер резерва для вектора или деки

JSON-описание:

```cpp
typedef ::wjson::dict< 
                   std::map< 
                         ::wjson::value<std::string>, 
                         ::wjson::value<int> 
                   >
        > dict_json;
```

Для словаря типа ```std::map< std::string, ... >``` есть упрощенный вариант:
```cpp
typedef ::wjson::dict_map< ::wjson::value<int> > dict_json;
```

Пример:
```cpp
#include <wjson/json.hpp>
#include <wjson/strerror.hpp>
#include <iostream>

int main()
{
  typedef std::map<std::string, int> dict;
  typedef ::wjson::dict_map< ::wjson::value<int> > dict_json;
  // typedef ::wjson::dict< std::map< ::wjson::value<std::string>, ::wjson::value<int> > > dict_json;
  dict d;
  std::string json = "{\"один\":1,\"два\":2,\"три\":3}";
  std::cout << json << std::endl;
  dict_json::serializer()( d, json.begin(), json.end(), 0 );
  d["четыре"]=4;
  json.clear();
  dict_json::serializer()( d, std::back_inserter(json) );
  std::cout << json << std::endl;
}
```
Вывод:
```bash
{"один":1,"два":2,"три":3}
{"два":2,"один":1,"три":3,"четыре":4}
```

Ассоциативные контейнеры не очень эффективны для десериализации. Если не нужен поиск по ключу, то гораздо эффективнее использовать вектор пар ключ значение:

```cpp
#include <wjson/json.hpp>
#include <wjson/strerror.hpp>
#include <iostream>

int main()
{
  typedef std::vector< std::pair<std::string, int> > dict;
  typedef ::wjson::dict< 
    std::vector< 
      ::wjson::field< 
        ::wjson::value<std::string>, 
        ::wjson::value<int> 
  > > > dict_json;
  
  dict d;
  std::string json = "{\"один\":1,\"два\":2,\"три\":3}";
  std::cout << json << std::endl;
  dict_json::serializer()( d, json.begin(), json.end(), 0 );
  d.push_back( std::make_pair("четыре",4));
  json.clear();
  dict_json::serializer()( d, std::back_inserter(json) );
  std::cout << json << std::endl;
}
``` 
Вывод:
```cpp
{"один":1,"два":2,"три":3}
{"один":1,"два":2,"три":3,"четыре":4}
```
Для вектора или деки пар ключ-значение, где ключ ```std::string``` есть сокращенные конструкции:

```cpp
template<typename VJ, int R>
struct dict_vector: dict< std::vector< field< value<std::string>, VJ > >, R > {};

template<typename VJ, int R>
struct dict_deque: dict< std::deque< field< value<std::string>,VJ > >, R > {};
```
[<< Назад](http://github.lan/cpp/wjson/wikis/home)