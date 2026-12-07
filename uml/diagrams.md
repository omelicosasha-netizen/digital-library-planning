# UML-диаграммы системы (PlantUML)

В данном разделе представлены актуальные диаграммы **Use Case** и **Activity** в нотации **PlantUML**, а также их исходный код.

---

## 1. Диаграмма Use Case (Читатель и Библиотекарь)

![UML Use Case Diagram](../assets/use-case-diagram.png)

### Исходный код PlantUML

```plantuml
@startuml
left to right direction
actor "Читатель (Reader)" as Reader
actor "Библиотекарь (Librarian)" as Librarian

rectangle "Цифровая библиотека" {
  usecase "Поиск книг" as UC1
  usecase "Онлайн-бронирование" as UC2
  usecase "Отмена брони" as UC3
  usecase "Просмотр выдач и продление" as UC4
  usecase "Проверка читателя и брони" as UC5
  usecase "Выдача книги" as UC6
  usecase "Возврат книги" as UC7
  usecase "Управление каталогом" as UC8
  usecase "Авторизация в системе" as UC9
}

Reader --> UC1
Reader --> UC2
Reader --> UC3
Reader --> UC4

Librarian --> UC5
Librarian --> UC6
Librarian --> UC7
Librarian --> UC8

UC2 ..> UC5 : <<include>>
UC6 ..> UC5 : <<include>>
UC4 ..> UC9 : <<include>>
@enduml
```

---

## 2. Диаграмма Activity (Процесс выдачи книги читателю)

![UML Activity Diagram](../assets/activity-diagram.png)

### Исходный код PlantUML

```plantuml
@startuml
start
:Библиотекарь находит читателя;
if (Аккаунт активен, нет просрочек и лимит < 3?) then (Да)
  if (Есть бронь или свободный экземпляр?) then (Да)
    :Подтвердить инвентарный номер;
    :Создать выдачу на 14 дней;
    :Статус экземпляра -> Loaned;
    :Уведомить читателя;
  else (Нет)
    :Сообщить об отсутствии экземпляра;
  endif
else (Нет)
  :Отказать в выдаче;
endif
stop
@enduml
```
