Задание 1 

Добавить Spring DI в Service слой
Добавить Spring DI в Service слой, сделав inject DAO имплементаций
Для конфигурирования бинов использовать аннотацию @Service.

Задание 2

Создать DAO для отображения информации для Dashboard и используя Spring JdbcTemplate
* Часть запросов сделать через NamedParameterJdbcTemplate и ParametrizedRowMapper (Параметризированные SQL- запросы )
Это должен быть в отдельном maven модуле jdbc-template

Задание 3 
Создать DAO для отображения информации для Dashboard и используя Spring JdbcTemplate
* Часть запросов сделать через NamedParameterJdbcTemplate и ParametrizedRowMapper (Параметризированные SQL- запросы )
Это должен быть в отдельном maven модуле jdbc-template

Написать DAO для управления правами пользователей на JdbcTemplate
* Создать отдельные RowMapper - ы
* Часть маппинга сделать через PreparedStatementSetter 
* Часть работы с БД сделать через JdbcDaoSupport (упрощает работу с DataSource и «прячет» создание JdbcTemplate)
Это должно быть в отдельном maven модуле jdbc-template


Задание 4 
Кофигурация Spring JdbcTemplate

Подключить  datasource из jndi:

{code:xml}
<jee:jndi-lookup id="dataSource" 
		jndi-name="java:comp/env/jdbc/datasource"/>

{code}

Сконфигурировать встроеную БД HSQL:

{code:xml}
<jdbc:embedded-database id="dataSource">
		<jdbc:script location="schema.sql"/>
		<jdbc:script location="test-data.sql"/>
	</jdbc:embedded-database>
{code}

Убедить что база данных успешно создаться и наполняется тестовыми данными
