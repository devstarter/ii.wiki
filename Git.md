[О системах контроля версий](https://github.com/devstarter/ii/wiki/%D0%A1%D0%B8%D1%81%D1%82%D0%B5%D0%BC%D0%B0-%D0%BA%D0%BE%D0%BD%D1%82%D1%80%D0%BE%D0%BB%D1%8F-%D0%B2%D0%B5%D1%80%D1%81%D0%B8%D0%B9)

[![Git](http://img.youtube.com/vi/HRQ1r-nKG-w/0.jpg)](http://www.youtube.com/watch?v=HRQ1r-nKG-w)

Кратко процедура такова: вы делаете копию проекта (в терминах гитхаба это называется "fork") в свой акаунт. Делаете в нем изменения и предлагаете мне принять их в основной проект (это называется "pull request"). Я делаю ревью вашего кода, возможно оставляю комментарии и прошу что-то изменить. В результате я принимаю ваше предложение в основную ветку разработки и ваши изменения становятся достоянием проекта.

Пошагово:

1. Установка Git http://msysgit.github.io, GUI https://code.google.com/p/tortoisegit/wiki/Download
2. Нужно указать Ваше имя и адрес электронной почты
    * `git config --global user.name "John Doe"`
    * `git config --global user.email johndoe@example.com`
3. [Добавить в Path](https://cloud.githubusercontent.com/assets/1183619/4590175/6d9aaa38-505c-11e4-9cf5-1367f90c15d5.png)
4. Fork проекта
5. Загрузка проекта `git clone https://github.com/<ваш аккаунт>/ii.git`
6. Обновление проекта
   * Добавление upstream `git remote add upstream https://github.com/devstarter/ii.git`
   * Или задать ему адрес `git remote set-url upstream https://github.com/devstarter/ii.git`
   * Загрузка всех веток `git fetch upstream`
   * Переключаемся на нужную ветку `git checkout <нужная ветка>` или `git checkout -b <нужная ветка>` для создания новой ветки
   * Обновление `git pull upstream <нужная ветка>`
7. Работа с веткой и периодические коммиты `git commit -am "описание изменений"`
8. Отправка изменений на сервер `git push`
9. Отправить pull request

В случае если `git push` выполнен, но обновления не появились на сервере, попробуйте `git push --all`

Комманды GIT:

![Комманды GIT](http://1.bp.blogspot.com/-h3R8XCg_d-c/UvXlfM5WzwI/AAAAAAAAAeI/bfFb1Fyu6WE/s1600/XwVzT.png)

Инструкция по работе с задачами:
--------------------------------

1. Форкаем с upstream.master в свой origin.master (в IDEA -> Rebase my GitHub Fork)
2. С upstream.master делаем новую ветку для работы (New Branch)
3. После изменений в коде делаем коммит.
4. Делаем Rebase с upstream.master(Onto)... (если много коммитов в списке и нужно слить в один, выбираем Squash All)
5. Делаем Push в origin.master.("название новой ветки").