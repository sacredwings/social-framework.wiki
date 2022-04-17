# СUser - класс для управления пользователем

## Import
import { СUser } from "social-framework"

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
```javascript

let arFields = {
  email: value.email,
  login: value.login,
  password: value.password,
  first_name: value.login
}
let arUser = await CUser.Add ( arFields )

```
| Параметр | Тип | Описание |
| - | - | - |
| email | `string` | Емайл |
| `login` | `string` | Емайл |
| `password` | `string` | Емайл |
| `first_name` | `string` | Емайл |

## GetById
