* [Простые типы](SimpleJson) 
* [Массивы](ArrayJson) 
* [Объекты](ObjectJson) 
* [Словари](DictJson)
* [Перечисления](EnumJson)
* [Парсер](ParserJson) 

Для компилирования примеров и тестов:
```bash
git clone https://github.com/migashko/faslib.git
git clone https://github.com/mambaru/wjson.git

# нужно только для компиляции тестов wjson
cd faslib
mkdir build
cd build
cmake ..

# собираем примеры и тесты 
cd ../../wjson
mkdir build
cd build
cmake -DWJSON_BUILD_ALL=ON ..
make
cd ./tests
ctest
```
