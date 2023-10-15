# Задание на отработку code review в Java
### Цель: Отработать навыки проведения code review, научиться выявлять и корректировать ошибки, улучшать структуру и читаемость кода, давать обратную связь коллегам.
### Задача: Провести code review для предоставленного кода на Java.
### Пример кода для ревью:
```package de.cohort33.review;
import java.util.ArrayList;
public class User {
private String user_name;
private int age;
ArrayList<String> friendsList = new ArrayList<>();
public User(String name, int age) {
this.user_name = name;
this.age = name;
}
public String GetName() {
return user_name;
}
public void SetName(String newName) {
this.user_name = newName;
}
public int getAge() {
return age;
}
public void setAge(int newAge) {
age = newAge;
}
public void addFriend(String friendName) {
friendsList.add(friendName);
}
public void removeFriend(String friendName) {
friendsList.remove(friendName);
}
public ArrayList<String> GetFriends() {
return friendsList;
}
}
```
### Инструкции:
1. Ознакомьтесь с кодом.
2. Обратите внимание на стиль кодирования, именование переменных и методов, структуру
кода, принципы ООП.
3. Выпишите все замечания, которые у вас возникли по коду, и предложите свои
корректировки.
4. Объясните причины ваших предложений.
