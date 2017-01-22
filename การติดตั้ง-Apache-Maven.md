1. เข้าไปที่ https://maven.apache.org/download.cgi แล้วโหลด [apache-maven-3.3.9-bin.zip](http://www-us.apache.org/dist/maven/maven-3/3.3.9/binaries/apache-maven-3.3.9-bin.zip)
2. ทำการแตกไฟล์



   folder ที่แตกไฟล์นี้เรียกว่า maven home
3. เปิด cmd
4. พิมพ์ `set MAVEN_HOME=(pathของโฟลเดอร์maven ที่แตกไฟล์ไว้)` แล้วกด Enter
5. พิมพ์ `set PATH=.;%MAVEN_HOME%\bin;%PATH%` แล้วกด Enter



6. พิมพ์ `mvn -version` แล้วกด Enter