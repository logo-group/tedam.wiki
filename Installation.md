Clone all repository from git 

Edit database data in "config.sample" file and then change file name to "config"

#### sample MySQL config

hibernate.tedamdb.connection.url = jdbc:mysql://databaseHost:3306/databaseName?characterEncoding=UTF-8

hibernate.tedamdb.connection.username = username

hibernate.tedamdb.connection.password = password

hibernate.tedamdb.connection.ddlMode = update

hibernate.tedamdb.connection.showSql = true

hibernate.tedamdb.connection.driverClassName = com.mysql.jdbc.Driver

hibernate.tedamdb.connection.dialect = org.hibernate.dialect.MySQL5InnoDBDialect

hibernate.tedamdb.connection.dataSourceClassName = com.mysql.jdbc.jdbc2.optional.MysqlDataSource


You can edit to according mail information. The following conf file contains information according to gmail

#### sample mail.properties config

mail.smtp.auth =true

mail.smtp.starttls.enable =true

mail.smtp.host =smtp.gmail.com

mail.smtp.port =587

username =youremailaddress

password =yourpassword

First, you should run “mvn clean install” command for Tedam-rest project. Then you should run "mvn clean install" command for Tedam-core project.


Start to TedamFace 