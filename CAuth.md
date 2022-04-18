# СAuth - класс управления авторизацией

## Import
```javascript
import { СAuth } from "social-framework"
```

## Методы
| Метод | Описание|
| - | - |
| [Login](СAuth#Login) | Авторизация пользователя по логину и паролю |
| [GetById](СAuth#GetById) | Возвращает ключ по Id |
| [AddToken](СAuth#AddToken) | Создает ключ |

## Login
Авторизация пользователя по логину и паролю
```javascript
await CUser.Login ( arFields )
```
arFields - `object` - массив параметров
| Параметр | Тип | Описание |
| - | - | - |
| login | `string` | Логин |
| password | `string` | Пароль |
| ip | `string` | IP адрес пользователя |
| browser | `string` | Браузер пользователя |

<details> 
 <summary>Пример</summary>
 >> A1: JavaScript 
</details>

## GetById
Возвращает ключ по Id
```javascript
await CUser.GetById ( ids )
```
ids - `array` - массив параметров
| Параметр | Тип | Описание |
| - | - | - |
| [ id ] | `string` | Идентификатор в базе |

## AddToken
Создает ключ
```javascript
await CUser.AddToken ( userId, ip, browser )
```
userId - `string` - идентификатор пользователя

ip - `string` - IP адрес пользователя

browser - `string` - браузер пользователя
