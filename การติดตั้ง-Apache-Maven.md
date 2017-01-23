1. เข้าไปที่ https://maven.apache.org/download.cgi แล้วโหลด [apache-maven-3.3.9-bin.zip](http://www-us.apache.org/dist/maven/maven-3/3.3.9/binaries/apache-maven-3.3.9-bin.zip)
1. ทำการแตกไฟล์

   ![img](https://s30.postimg.org/wsei7tpbl/image.jpg)

   folder ที่แตกไฟล์นี้เรียกว่า maven home
1. เปิด cmd
1. พิมพ์ `set MAVEN_HOME=(pathของโฟลเดอร์maven ที่แตกไฟล์ไว้)` แล้วกด Enter
1. พิมพ์ `set PATH=.;%MAVEN_HOME%\bin;%PATH%` แล้วกด Enter
![](https://s30.postimg.org/bws7wkt4h/image.jpg)
1. พิมพ์ `mvn -version` แล้วกด Enter

[back to home](https://github.com/up1/soa_group1/wiki)