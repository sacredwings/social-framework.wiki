# СUser - класс управления пользователем

## Import
```javascript
import { СUser } from "social-framework"
```

## Методы
| Метод | Описание|
| - | - |
| [Add](СUser#Add) | Добавляет нового пользователя |
| [GetById](СUser#GetById) | Возвращает пользователя по Id |
| [GetByEmail](СUser#GetByEmail) | Возвращает пользователя по Email |
| [GetByLogin](СUser#GetByLogin) | Возвращает пользователя по Login |
| [Edit](СUser#Edit)| Редактирует поля пользователя |
| [Get](СUser#Get) | Возвращает список пользователей |
| [GetCount](СUser#GetCount) | Возвращает количество пользователей из параметров запроса Get |
| [Count](СUser#Count) | Возвращает общее количество пользователей в базе |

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
Возвращает пользователя по Id
```javascript
await CUser.GetById ( ids )
```
ids - `array` - массив параметров
| Параметр | Тип | Описание |
| - | - | - |
| [ id ] | `string` | Идентификатор в базе |

## GetByEmail
Возвращает пользователя по Email
```javascript
await CUser.GetByEmail( email )
```
email - `string` - электронная почта

## GetByLogin
Возвращает пользователя по Login
```javascript
await CUser.GetByLogin( login )
```
login - `string` - логин

## Edit
Редактирует поля пользователя
```javascript
await CUser.Edit( id, arFields )
```
id - `string` - Идентификатор в базе

arFields - `object` - массив параметров
| Параметр | Тип | Описание |
| - | - | - |
| email | `string` | Электронная почта |
| login | `string` | Логин |
| password | `string` | Пароль |
| first_name | `string` | Имя |

## Get
Возвращает список пользователей
```javascript
await CUser.Get( arFields )
```
arFields - `object` - массив параметров
| Параметр | Тип | Описание |
| - | - | - |
| q | `string` | Поисковая фраза |
| count | `int` | Количество |
| offset | `int` | Сдвиг  |

## GetCount
Возвращает количество пользователей
```javascript
await CUser.GetCount( arFields )
```
arFields - `object` - массив параметров
| Параметр | Тип | Описание |
| - | - | - |
| q | `string` | Поисковая фраза |

## Count
Возвращает общее количество пользователей в базе
```javascript
await CUser.Count( )
```