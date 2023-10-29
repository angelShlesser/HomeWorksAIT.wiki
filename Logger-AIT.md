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
![](https://i.ibb.co/47M3GDX/2023-10-29-172330.png)
ну а дальше, добавить в файлы классов при создании переменных
``` java
private static final Logger LOGGER = LoggerFactory.getLogger(User.class);
```
`User.class` меняем в каком файле используем LOGGER
![](https://i.ibb.co/mcgybcb/2023-10-29-171326.png)