Для описания сериализации простых типов используется конструкция ```value```:

```cpp
template<typename T, int R = -1>
struct value
{
  typedef T target;
  typedef serializerT< value<char, R> > serializer;
};
```

* target - bool, интегральный тип, тип с плавающей точкой, ```std::string```, ```std::vector<char>``` или ```char[N]```
* serializer - сериализатор/десериализатор


сериализация в ```"true"``` и ```"false"```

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
