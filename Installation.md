Clone all repository from git.

Edit database data in "config-sample" file and then change file name to "config".

#### sample MySQL config

hibernate.tedamdb.connection.url = jdbc:mysql://databaseHost:3306/databaseName?characterEncoding=UTF-8
hibernate.tedamdb.connection.username = username
hibernate.tedamdb.connection.password = password
hibernate.tedamdb.connection.ddlMode = update
hibernate.tedamdb.connection.showSql = true
hibernate.tedamdb.connection.driverClassName = com.mysql.jdbc.Driver
hibernate.tedamdb.connection.dialect = org.hibernate.dialect.MySQL5InnoDBDialect
hibernate.tedamdb.connection.dataSourceClassName = com.mysql.jdbc.jdbc2.optional.MysqlDataSource

You can edit to according mail information. The following conf file contains information according to gmail.

#### sample mail.properties config
...
mail.smtp.auth =true<br/>
mail.smtp.starttls.enable =true<br/>
mail.smtp.host =smtp.gmail.com<br/>
mail.smtp.port =587<br/>
username =youremailaddress<br/>
password =yourpassword<br/>
...
First, you should run below command in Tedam-rest project folder to install dependency to local repository.<br>
`mvn clean install`<br>
Secondly, you should run below command in Tedam-core project folder to install dependency to local repository.<br> 
`mvn clean install`<br>
Then, you should run below command in Tedam-manager, Tedam-face and Tedam-agent project folder to release JAR or WAR files.<br>
`mvn clean install`<br>

After that, you need to deploy released Tedam-Face WAR file with Tomcat(or any application server)<br>
[How To Deploy War File in Tomcat](https://tomcat.apache.org/tomcat-8.0-doc/deployer-howto.html) <br>

To run agent:<br>
Go to released Tedam-Agent jar file path and run below command.<br>
`java -jar TEDAM-Agent.jar`<br>

To run manager:<br>
Go to released Tedam-Manager.jar file path and run below command.<br>
`java -jar Tedam-Manager.jar`

For Snapshot-generator installation:

Click the Customize and control Google chrome icon in the upper right area of our browser screen. More tools ---> Extensions selected. Click the Load unpacked button in the upper left area of our browser screen. Select snapshot file from pop-up window 