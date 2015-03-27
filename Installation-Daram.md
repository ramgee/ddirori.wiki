### 1. Installation Daram

### 1.1 Database
daram sample ddl/dml exists in the daram-core-spring project.
this sample supports only oracle database 11.
The place of query file is below package "src/main/resources/META-INF/SQL"

### 1.2 Source download
The url of github is https://github.com/beatific/daram.git

### 1.3 Composition of Daram
Daram Project composite of core, core-spring, web.
* core : project for collection data. this project does not specialize by database, application framework, db model etc.
* core-spring : sample project implemented daram-core based spring, oracle.
* web : sample project for showing data collected by daram-core as graph.

### 1.4 Constraints of Daram
* daram-core must be same machine with was for monitoring.
* daram-core must use same database with daram-web.
* daram-web must use port that is permitted by firewall administrator.
  Must-permitted port is two(1. web or was port 2. port for websocket communication)
* daram-web must work at the environment to process websocket
  * browser : Chrome, IE 10+, FF 4.0+, Safari 5.0+, Opera 11.0+, IOS Safari 4.2+, Opera Mobile 11.0+
  * WAS : tomcat 7.0.47+, Jetty 9.0.4+, Glassfish 4+
  * Servlet 3.0+
