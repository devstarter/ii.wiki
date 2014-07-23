[![Система контроля версий](http://img.youtube.com/vi/HRQ1r-nKG-w/0.jpg)](http://www.youtube.com/watch?v=HRQ1r-nKG-w)
1. Установка Git http://msysgit.github.io, GUI https://code.google.com/p/tortoisegit/wiki/Download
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