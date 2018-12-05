**Prerequisites**<br>
* You need Java Runtime JRE7 or higher
 
**Alternative 1:**<br>
Download .jar files from [https://github.com/logobs/tedam-manager/releases](https://github.com/logobs/tedam-manager/releases) <br>
Copy [Selenium jar](https://github.com/logobs/tedam-selenium/releases)file to the corresponding location:<br>
Edit config file of TedamManager.jar at ... <br>
**-Running Tedam Manager**<br>
Go to the folder containing Tedam-Manager.jar file and run the command below.<br>
```
java -jar Tedam-Manager.jar
```

**-Running Tedam Agent**<br>
Go to the folder containing Tedam-Agent jar file and run the command below.<br>
```
java -jar TEDAM-Agent.jar
```
**Alternative2:**<br>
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

First, you should run the command below in Tedam Rest project folder to install dependency to local repository.<br>
```
mvn clean install
```

Secondly, you should run the command below in Tedam Core project folder to install dependency to local repository.<br> 
```
mvn clean install
```
Then, you should run the command below in Tedam Manager, Tedam Face and Tedam Agent project folder to release JAR or WAR files.<br>
```
mvn clean install
```

After that, you need to deploy released Tedam Face WAR file with Tomcat(or any application server)<br>
[How To Deploy War File in Tomcat](https://tomcat.apache.org/tomcat-8.0-doc/deployer-howto.html) <br>

**Running Tedam Agent**<br>
Go to released Tedam-Agent jar file path and run the command below.<br>
```
java -jar TEDAM-Agent.jar
```
**Running Tedam Manager**<br>
Go to released Tedam-Manager.jar file path and run the command below.<br>
```
java -jar Tedam-Manager.jar
```
**Snapshot-generator**

Snapshot-Generator is a Chrome plug-in that allows you to [take snapshots](https://github.com/logobs/tedam-snapshot-generator) for automation with Tedam Face in web products. It can be installed as an add-on via the Chrome browser. 