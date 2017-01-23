1. เข้าไปที่ https://maven.apache.org/download.cgi แล้วโหลด [apache-maven-3.3.9-bin.zip](http://www-us.apache.org/dist/maven/maven-3/3.3.9/binaries/apache-maven-3.3.9-bin.zip)
2. ทำการแตกไฟล์

![](https://lh3.google.com/u/0/d/0B5MWg1OZoXJtZExzYzNEVndKY3M=w200-h150-p-k-nu-iv1)

   folder ที่แตกไฟล์นี้เรียกว่า maven home
3. เปิด cmd
4. พิมพ์ `set MAVEN_HOME=(pathของโฟลเดอร์maven ที่แตกไฟล์ไว้)` แล้วกด Enter
5. พิมพ์ `set PATH=.;%MAVEN_HOME%\bin;%PATH%` แล้วกด Enter

![](https://lh3.google.com/u/0/d/0B5MWg1OZoXJtWm9RaUZjQ2xDemM=w200-h150-p-k-nu-iv1)

6. พิมพ์ `mvn -version` แล้วกด Enter

[back to home](https://github.com/up1/soa_group1/wiki)