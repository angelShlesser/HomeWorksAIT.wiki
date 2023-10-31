LOGGER:
в `pom.xml` добавить после <dependencies>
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

ну а дальше, добавить в файлы классов при создании переменных. Обратить внимание!!! Что бы код был перед `Main` и не в нутри его!
``` java
private static final Logger LOGGER = LoggerFactory.getLogger(User.class);
```
`User.class` меняем в каком файле используем LOGGER

![](https://i.ibb.co/mcgybcb/2023-10-29-171326.png)

Настройки для LOGGERS (в папке resources имя файла logback.xml)

``` java
<configuration>
    <!-- Консольный аппендер -->
    <appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">
        <encoder>
            <pattern>%d{HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n</pattern>
        </encoder>
    </appender>

    <!-- Аппендер для записи в файл -->
    <appender name="FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <!-- Путь к файлу лога -->
        <file>./logs/app.log</file>
        <encoder>
            <pattern>%d{yyyy-MM-dd HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n</pattern>
        </encoder>

        <!-- Политика ротации файлов: ежедневно -->
        <rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">
            <!-- Добавлена дата к имени архивного файла -->
            <fileNamePattern>./logs/archived/app-%d{yyyy-MM-dd}.log.zip</fileNamePattern>
            <maxHistory>30</maxHistory>
        </rollingPolicy>
    </appender>

    <!-- Уровни логирования и ассоциированные аппендеры -->
    <root level="INFO">
        <appender-ref ref="STDOUT"/>
        <appender-ref ref="FILE"/>
    </root>
</configuration>
```
![](https://i.ibb.co/gWPwRwy/2023-10-31-204554.png)

Пример `pom.xml` c перемеными:
``` java
<properties>
    <maven.compiler.source>19</maven.compiler.source>
    <maven.compiler.target>19</maven.compiler.target>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    <logback.version>1.2.3</logback.version>
    <slf4j.version>1.7.30</slf4j.version>
</properties>

<dependencies>

    <!-- Logback -->
    <dependency>
        <groupId>ch.qos.logback</groupId>
        <artifactId>logback-classic</artifactId>
        <version>${logback.version}</version>
    </dependency>

    <!-- SLF4J API -->
    <dependency>
        <groupId>org.slf4j</groupId>
        <artifactId>slf4j-api</artifactId>
        <version>${slf4j.version}</version>
    </dependency>
```