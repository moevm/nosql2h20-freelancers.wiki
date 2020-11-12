# Модель данных

## Графическое представление 
<img src="https://i.ibb.co/sCgk1rJ/Untitled-Diagram-7.png" alt="Untitled-Diagram-7" border="0">

## Описание назначений коллекций, типов данных и сущностей

### 1. User
Предназначена для хранения информации о пользователях
* **_id** - уникальный идентификатор пользователя. Type: int. Size: 4B
* **login** - логин пользователя. Type: string. Size: 25B
* **password** - пароль пользователя. Type: string. Size: 25B
* **fio** - ФИО зарегистрированного  пользователя. Type: string. Size: 25B
* **balance** - текущий баланс пользователя: Type: int. Size: 4B

Total size: 4+25+25+25+4=**83B**

### 2. Task
Предназначена для хранения информации о задании
* **employer_id** - идентификатор создателя задания. Type: int. Size: 4B
* **worker_id** - идентификатор исполнителя задания. Type: int. Size: 4B
* **curr_status** - текущий статус задания. Type: string. Size: 25B
* **task_info** - текст задания. Type: string. Size: 25B
* **solution_link** - ссылка на решение задания. Type: string. Size: 25B

Total size: 4+4+25+25+25=**83B**

### 3. Comment
Предназначена для хранения комментария по завершению выполнения задания
* **owner_id** - идентификатор создателя задания. Type: int. Size: 4B
* **author_id** - идентификатор исполнителя задания. Type: int. Size: 4B
* **text** - текст задания. Type: string. Size: 25B

Total size: 4+4+25=**33B**

### 4. Transaction
Предназначена для хранения информации о денежных переводах
* **from_id** - идентификатор отправителя. Type: int. Size: 4B
* **to_id** - идентификатор получателя. Type: int. Size: 4B
* **value** - сумма оплаты. Type: int. Size: 4B

Total size: 4+4+4=**12B**

### Существует 6 связей между сущностями:
* **:ADD_COMMENT** - данный пользователь добавил комментарий
* **:HAS_COMMENT** - у данного пользователя есть комментарий
* **:ADD_TASK** - данный пользователь добавил задание
   *  **cr_date** - дата создания задания Type: date. Size: 8B
* **:HAS_TASK** - у данного пользователя есть задание
   *  **fin_date** - дата выполнения задания Type: date. Size: 8B
* **:MAKE_TRANSACTION** - пользователь создал запрос на оплату
* **:RECEIVE_TRANSACTION** - пользователь оплатил заказ

Total size: 8+8=**16B**

## Оценка удельного объема информации, хранимой в модели
* N - количество пользователей
* Среднее количество комментарий каждого пользователя - 5
* Среднее количество заданий каждого пользователя - 3
* Среднее количество денежных переводов каждого пользователя - 2
1. Чистый объем:
   * User - N * 83B
   * Task - N * 3 * 83B
   * Comment - N * 5 * 33B
   * Transaction - N * 2 * 12B
   * :ADD_TASK - N * 3 * 8B
   * :HAS_TASK - N * 3 * 8B

Занимаемый чистый объем - **N * 545B**
2. Фактический объем:
   * User - N * 83B
   * Task - N * 3 * 83B
   * Comment - N * 5 * 33B
   * Transaction - N * 2 * 12B
   * :ADD_COMMENT - N * 5 * 33B
   * :HAS_COMMENT - N * 5 * 33B
   * :MAKE_TRANSACTION - N * 2 * 12B
   * :RECEIVE_TRANSACTION - N * 2 * 12B
   * :ADD_TASK - N * 3 * 8B
   * :HAS_TASK - N * 3 * 8B

Занимаемый фактический объем - **N * 947B**

## Запросы к модели, с помощью которых реализуются сценарии использования
1. Добавления нового пользователя

  `CREATE (user1:User {...})`

2. Найти комментарии, написанные пользователем с id 115

  `MATCH (k {_id: 115}-[:HAS_COMMENT]-(e) RETURN e.text, ...)`

3. Подсчёт общего числа пользователей

  `MATCH (n:USER) RETURN count(n) as count`

## Графическое представление модели данных (SQL)
<img src="https://i.ibb.co/SRCSsWy/Screenshot-5.png" alt="Screenshot-5" border="0">

## Примеры запросов к модели (SQL)
1. Добавление пользователя:<br>
  INSERT INTO User (_id, Login, Password, FIO, Balance)<br>
  VALUES ("123", "policy", "qwerty123", "Policy Tribunal", 0);<br><br>
2. Добавление комментария:<br>
  INSERT INTO Comment (_id, OwnerId, AuthorId, Text)<br>
  VALUES ("123", "af1224df32dfd", "fgfytr454kk47", "Хороший пользователь. 10/10");<br><br>
3. Пополнить баланс:<br>
  UPDATE Users SET balance = 500 WHERE _id= af1224df32dfd;<br><br>
4. Отображение всех активных тасок:<br>
  SELECT * FROM Task<br>
  WHERE CurrStatus = 'Active';<br>
<br>

По сравнению с NoSQL бд, для SQL требуется больше памяти на хранение, которое используется для связи таблиц. Соответственно, темп рост затрат по памяти для SQL модели будет больше, чем для NoSQL.
Написание SQL-запросов занимает больше времени, чем написание аналогичных NoSQL-запросов
Выполнение SQL-запроса занимает дольше времени, чем выполнение NoSQL-запроса