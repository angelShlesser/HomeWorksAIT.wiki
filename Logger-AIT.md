LOGGER:
в pom.xml добавить после <dependencies>
``` java
<dependency>
    <groupId>org.slf4j</groupId>
    <artifactId>slf4j-api</artifactId>
   <version>2.0.9</version>
</dependency>
<dependency>
   <groupId>ch.qos.logback</groupId>
   <artifactId>logback-classic</artifactId>
   <version>1.4.11</version>
</dependency>
```
![](https://photos.app.goo.gl/wMBwcRKpMTnwz9d89)
ну а дальше, добавить в файлы классов при создании переменных
``` java
private static final Logger LOGGER = LoggerFactory.getLogger(User.class);
```
`User.class` меняем в каком файле используем LOGGER
![Фото для class](https://photos.app.goo.gl/6GduBaqGBPQmLc7F6)