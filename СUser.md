# СUser - класс управления пользователем

## Import
```javascript
import { СUser } from "social-framework"
```

## Методы
| Метод | Описание|
| - | - |
| [Add](СUser#Add) | Добавляет нового пользователя |
| [GetById](СUser#GetById)| Возвращает пользователя по Id |
| GetByEmail | Возвращает пользователя по Email |
| GetByLogin | Возвращает пользователя по Login |
| Edit | Изменяет поля пользователя |
| Get | Возвращает список пользователей |
| GetCount | Возвращает количество пользователей из параметров запроса Get |
| Count | Возвращает общее количество пользователей в базе |

## Add
Добавляет нового пользователя
```javascript
await CUser.Add ( arFields )
```

arFields - `object` - массив параметров
| Параметр | Тип | Описание |
| - | - | - |
| email | `string` | Электронная почта |
| login | `string` | Логин |
| password | `string` | Пароль |
| first_name | `string` | Имя |

## GetById
Добавляет нового пользователя
```javascript
await CUser.GetById ( ids )
```

ids - `array` - массив параметров
| Параметр | Тип | Описание |
| - | - | - |
| [ id ] | `string` | Идентификатор в базе |

## GetByEmail
Добавляет нового пользователя
```javascript
await CUser.GetByEmail( email )
```
| Параметр | Тип | Описание |
| - | - | - |
| email  | `string` | Идентификатор в базе |