
### Temporary setting Up Java compiler path

Check java version in cmd

`java -version`

Check javac (Java compiler) by this command

`javac -version`

If the system not recognize javac, 

you have to set jdk path by using these command below

1. Set java home path (without space)

`set JAVA_HOME=*your jdk path* `

2. Put this path into system

`set PATH=.;%JAVA_HOME%\bin'%PATH%`


[back to home](https://github.com/up1/soa_group1/wiki)