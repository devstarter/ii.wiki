[О системах контроля версий](https://github.com/devstarter/ii/wiki/%D0%A1%D0%B8%D1%81%D1%82%D0%B5%D0%BC%D0%B0-%D0%BA%D0%BE%D0%BD%D1%82%D1%80%D0%BE%D0%BB%D1%8F-%D0%B2%D0%B5%D1%80%D1%81%D0%B8%D0%B9)

[![Git](http://img.youtube.com/vi/HRQ1r-nKG-w/0.jpg)](http://www.youtube.com/watch?v=HRQ1r-nKG-w)

1. Установка Git http://msysgit.github.io, GUI https://code.google.com/p/tortoisegit/wiki/Download
1а. Нужно указать Ваше имя и адрес электронной почты
    * `git config --global user.name "John Doe"`
    * `git config --global user.email johndoe@example.com`
2. [Добавить в Path](http://clip2net.com/s/iuLWXk)
3. Fork проекта
4. Загрузка проекта `git clone https://github.com/<ваш аккаунт>/ii.git`
5. Обновление проекта
   * Добавление upstream `git remote add upstream https://github.com/devstarter/ii.git`
   * Или задать ему адрес `git remote set-url upstream https://github.com/devstarter/ii.git`
   * Загрузка всех веток `git fetch upstream`
   * Переключаемся на нужную ветку `git checkout <нужная ветка>` или `git checkout -b <нужная ветка>` для создания новой ветки
   * Обновление `git pull upstream <нужная ветка>`
6. Работа с веткой и периодические коммиты `git commit -am "описание изменений"`
7. Отправка изменений на сервер `git push`
8. Отправить pull request