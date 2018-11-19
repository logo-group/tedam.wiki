**Note:** Before installation check for the prerequisites.
* [Tomcat](http://tomcat.apache.org/)

* [MySQL](https://dev.mysql.com/downloads/mysql/5.6.html#downloads)

* [Maven](https://maven.apache.org/download.cgi)

* [Java](https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)

Clone all repositories from git.

Edit "config.properties" with database access information and rename the file with "config.properties".

#### sample MySQL config

>hibernate.tedamdb.connection.url = jdbc:mysql://databaseHost:3306/databaseName?characterEncoding=UTF-8<br>
>hibernate.tedamdb.connection.username = username<br>
>hibernate.tedamdb.connection.password = password<br>
>hibernate.tedamdb.connection.ddlMode = update<br>
>hibernate.tedamdb.connection.showSql = true<br>
>hibernate.tedamdb.connection.driverClassName = com.mysql.jdbc.Driver<br>
>hibernate.tedamdb.connection.dialect = org.hibernate.dialect.MySQL5InnoDBDialect<br>
>hibernate.tedamdb.connection.dataSourceClassName = com.mysql.jdbc.jdbc2.optional.MysqlDataSource<br>

TEDAM has mail sending feature. "mail.properties" is used for mail settings. Mail sending configuration is optional.
sample mail.properties config

>mail.smtp.auth =true<br/>
>mail.smtp.starttls.enable =true<br/>
>mail.smtp.host =smtp.gmail.com<br/>
>mail.smtp.port =587<br/>
>username =youremailaddress<br/>
>password =yourpassword<br/>

First, you should run the command below in Tedam-rest project folder to install dependency to local repository.<br>
```
mvn clean install
```

Secondly, you should run the command below in Tedam-core project folder to install dependency to local repository.<br> 
```
mvn clean install
```
Then, you should run the command below in Tedam-manager, Tedam-face and Tedam-agent project folder to release JAR or WAR files.<br>
```
mvn clean install
```

After that, you need to deploy released Tedam-Face WAR file with Tomcat(or any application server)<br>
[How To Deploy War File in Tomcat](https://tomcat.apache.org/tomcat-8.0-doc/deployer-howto.html) <br>

**Tedam-agent running**<br>
Go to released Tedam-Agent jar file path and run the command below.<br>
```
java -jar TEDAM-Agent.jar
```
**Tedam-manager running**<br>
Go to released Tedam-Manager.jar file path and run the command below.<br>
```
java -jar Tedam-Manager.jar
```
**Snapshot-generator**

Snapshot-Generator is a Chrome plug-in that allows you to take screenshots for automation with Tedamface in web products. It can be installed as an add-on via the Chrome browser. [Click](https://github.com/logobs/tedam-snapshot-generator) here to learn about taking snapshot.