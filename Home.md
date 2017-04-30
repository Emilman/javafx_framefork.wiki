# Welcome to the javafx marinare wiki!
Моя цель - фреймворк для создания насыщенных ria-приложений, используя javaFX и html5/css3/js.

## План
* Кастомный браузер для отображения html5/css3/js.
* Работа с базами данных SQLite/MYSQL.
* Работа с файловой системой.
* Воспроизведение аудио/видео всех форматов.
* Подключение платежных систем.



## **Browser**
Создать экземпляр браузера:
`CustomBrowser browser = new CustomBrowser();`

Загрузить html из файла:
`browser.loadFromPath("/html/main.html");`

Загрузить html из строки:
`browser.loadFromString("<html><body><p>Write program with html5 and css3</p></body></html>");`

Загрузка html файла из пакета:
     `browser.loadFromPath("/html/main.html");`

Можно подключить css из html файла или использовать функции:
     `browser.plugCSS("/style/main.css")`

