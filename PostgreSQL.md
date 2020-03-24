Docker-compose for postgreSQL : `docker-compose.yml`

PosgreSQL configuration file in application : `src/main/resources/application.properties`

To use PosgreSQL, `postgresql` dependency is necessary in `pom.xml`
```xml
<dependency>
	<groupId>org.postgresql</groupId>
	<artifactId>postgresql</artifactId>
	<scope>runtime</scope>
</dependency>
```