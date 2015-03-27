### 2. Configuration the Daram

### 2.1 daram-core-spring

This part of Daram cover Daram's support for collection of JVM Resource.
The configuration of daram-core is expressed to xml for ddirori-context such as "daram-context-spring.xml" 
                                             and to web.xml.

### 2.1.1 ddirori-context
ddirori-context is consisted of connection and design.

### 2.1.1.1 Connection
connection tag defines server for collection of JVM resource infomation.
one daram-context has multiple connection tags.

* mbean : one connection has multiple mbean tags.
* id : server name for memory analysis
* basePackage : base package for conversion definition type or attribute type of daram expression
                / optional / default "org.beatific.daram"
* url : server url for JMX rmi connection
* username : user name for JMX connection authentication / optional
* password : password for JMX connection authentication / optional
* ssl : whether use https protocol / optional / default "false" 

### 2.1.1.1.1 Mbean
mbean tag defines MBean Object for JVM resource.

* attribute : one mbean tag has multiple attribute tags.
* objectName : object name for collection JMAX resource

### 2.1.1.1.1.1 Attribute
attribute tag defines value of MBean Object for collecting.

* var : name using Daram Expression
* name : attribute name of Mbean

### 2.1.1.2 Design
design tag defines design box including multiple graphs.
one daram-context has multiple design tags.

* graph : one design has multiple graph tags.
* caption : deprecated
* id : ddirori bean name of each design
* name : design name that is showed by daram-web
* x-tag : name of x axis
* y-tag : name of y axis

### 2.1.1.2.1 Graph
graph tag defines graph showed by screen.
x axis is time collected mbean value.

* y-value : value of y axis using ddirori expression
* name : name of graph

### 2.1.2 web.xml
web.xml must be added listener for ddirori bean container 
and initial parameters such as basePackage, configFileLocation

Actually, this configuration is to set ddirori.

### 2.1.2.1 initail Parameter
* basePackage : this must set "org.beatific.daram"
* configFileLocation : the location of ddirori-context file

### 2.1.2.2 Listener
daram is based by ddirori.
So DDiroriListener must be set.

ex)  DDiroriListener

    <listener>
        <listener-class>org.beatific.ddirori.context.DDiroriListener</listener-class>
    </listener>
