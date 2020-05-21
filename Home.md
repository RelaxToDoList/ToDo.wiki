##  Функции, которые выполняет приложение .
***

* Пользователь вводит название задачи и она отображается в приложении.
* Пользователь может посмотреть время до конца выполнения заданной им задачи. Отображается справа от самой задачи.
* Пользователю предлагается подключение уведомлений. Если пользователь соглашается установить уведомления, то ему 
  предоставляется возможность задать время напоминания, иначе уведомления не устанавливаются.
* Пользователь имеет возможность настроить цвет интерфейса приложения.
* Пользователь может посмотреть статистику выполненных задач за всё время или за текущий день.
* При входе в приложение пользователю предлагается выполнить задачу дня, которая меняется каждый день. Пользователь может отказаться от выполнения задачи разработчиков.

## Формат входных данных

На вход приложение принимает: текст, введенный пользователем с клавиатуры пользователем

***
## OC, интерфейс и режим работы
***
Приложение будет написано для ОС Windows и Linux и будет выполняться в отдельном окне в интерактивном режиме. Интерфейс: Меню приветствия  - https://media.githubusercontent.com/media/RelaxToDoList/ToDo/master/doc/images/2%20Welcome.jpg. Главное меню - https://media.githubusercontent.com/media/RelaxToDoList/ToDo/master/doc/images/b3_Home_page.jpg. Включение уведомлений - https://media.githubusercontent.com/media/RelaxToDoList/ToDo/master/doc/images/a3_home_page_notifications.jpg. Меню Настройки – в них пользователь может менять цвет приложения, изменение имени пользователя, возможность менять аватарку https://media.githubusercontent.com/media/RelaxToDoList/ToDo/master/doc/images/3.1%20Setting's%20page.jpg. Создание/удаление/редактирование задач – пользователь может создавать/удалять/редактировать задачи. Статистика – здесь пользователь может посмотреть статистику выполненных и проваленных задач https://media.githubusercontent.com/media/RelaxToDoList/ToDo/master/doc/images/3.2%20statistic.jpg. 
## База данных
***
База данных SQLite будет хранить данные в UTF-8. Набор вызовов API состоит из вызовов, которые получают UTF-8(sqlite3_XXX).

UML - https://media.githubusercontent.com/media/RelaxToDoList/ToDo/master/doc/images/UML.jpg.
DataBase table - https://github.com/RelaxToDoList/ToDo/blob/master/doc/docum/DB%20.accdb (Открывать с помощью Microsoft Access)

DataBase скриншоты с файла: Схема - 
https://media.githubusercontent.com/media/RelaxToDoList/ToDo/master/doc/docum/scheme.jpg
***
Приложение будет написано на языке Python и будет использован фреймворк PyQt

Иконки для приложения будут нарисованы в Adobe Illustrator(2019)






