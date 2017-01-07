## Code Style Check for Java
В настоящий момент в проекте планируется использовать плагин [CheckStyle](http://maven.apache.org/plugins/maven-checkstyle-plugin/index.html) версии 7.1.1. 
Набор правил хранится в соответствующем файле конфигурации (checkstyle.xml).

### Подключение через pom.xml
После добавления инструкции в pom.xml (см файл проекта), запуск проверки осуществляется командой ./mvnw checkstyle:check. Информация об ошибках выводится в консоль, а также в файл checkstyle-result.xml папки target. 

### Подключение в IDE
Для IntelliJ IDEA существует плагин [CheckStyle-IDEA](https://github.com/jshiell/checkstyle-idea). Подключить его можно в меню (File -> Settings -> Plugins). Далее, во вкладке Other Settings необходимо указать путь к файлу конфигурации проекта (File -> Settings -> Other Settings -> Checkstyle -> Add -> Use a local Checkstyle file). Плагин обеспечивает подсветку ошибок в IDE и навигацию по ним.

## Code Style For CSS, JS
Реализовано через библиотеку phpcs, для проверки необходимо установить два пакета: php7.0-cli php7.0-xml
Выполнить команду ./phpcs.phar 