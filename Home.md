Welcome to the easy-tests wiki!
### Scrum
* [Информация по нашему Скраму](https://github.com/malinink/easy-tests/wiki/Scrum)

### Github workflow

* В общем и целом мы придерживаемся стандартного способа разработки по "Гитхабу".
* Решение любой задачи должно начинаться из текущей версии ветки "dev".
* Должно проводится в локальной ветке с именем (feature|bugfix|...)-ID  где постфикс, английское слово характеризующее тип вносимых изменений в рамках данной задачи, а ID - номер задачи, созданной на гитхабе. Например ```feature-25```.

### Database

* используем [mybatis](http://www.mybatis.org/)
* и его [миграции](http://www.mybatis.org/migrations-maven-plugin/examples.html)

### Templates
* Используем [groovy](http://docs.groovy-lang.org/latest/html/documentation/#_the_markuptemplateengine)