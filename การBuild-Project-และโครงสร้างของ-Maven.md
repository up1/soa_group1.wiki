## การBuild Project
1. ดาวน์โหลด หรือ clone demo service จาก [`https://github.com/up1/demo-service.git`](https://github.com/up1/demo-service.git)

1. change drive ใน command line ไปที่โฟลเดอร์ demo service และเข้าไปที่ user-service
    ```winbatch
    cd demo-service-master
    cd user-service
    ```
    
   ![pic1](https://s30.postimg.org/9azochakx/image.jpg)

1. พิมพ์ 
    ```
    mvn clean package
    ``` 
    เพื่อทำการ Build (folder ที่จะรัน maven ได้ต้องมีไฟล์ pom.xml ซึ่งเป็นตัวconfiguration ของ maven)  
    เมื่อทำการ Build เรียบร้อยแล้ว จะมีโฟลเดอร์ target อยู่ภายใน โฟลเดอร์ user-service
    ![pic1](https://s28.postimg.org/gpn5zqy8d/image.jpg)

    ซึ่งเป็นสิ่งที่ maven ทำการ compile และสร้างให้อัตโนมัติ   
    ถ้าใช้คำสั่ง `mvn clean` โฟลเดอร์ target จะหายไป เป็นการเคลียร์สิ่งที่ maven ทำอยู่ก่อนหน้าทั้งหมด  
    พอใช้คำสั่ง `mvn clean package` แล้ว folder target จะกลับมา และในนั้นจะมี ไฟล์ user-service.jar อยู่


1. เมื่อได้ user-service.jar จะสามารถ run และ start service ที่เราทำไว้ได้ โดยเราสั่ง run ด้วยคำสั่งนี้

    ```
    java -jar target/user-service.jar
    ```

    เมื่อใช้คำสั่งนี้ spring boot จะถูก start ขึ้นมา
 
    ![Imgur](http://i.imgur.com/u46M23g.png)

1. เมื่อ spring boot start ขึ้นมาแล้ว ก็จะสามารถต่อเข้า service ตาม port และ url ที่เราเขียนไว้ใน code ได้  
    เช่น ใน user service ใช้ port 9001 และ /user เพื่อเรียก service ของ user  
    พิมพ์ url นี้ใน web browser
    [`http://localhost:9001/user`](http://localhost:9001/user) 
 
    โดยจะแสดงข้อมูล user ขึ้นมาดังภาพ แสดงว่าเราเรียกใช้ service นั้นสำเร็จและมีการส่งข้อมูลของ user คนนั้นกลับมา  
    ![Imgur](http://i.imgur.com/u8ZCskr.png)

    ถ้าต้องการเปลี่ยน port ให้ เข้าไปแก้ไขportได้ในไฟล์ application.properties ในโฟลเดอร์ resource

    ![Imgur](http://i.imgur.com/xfsRYjF.png)
___
## โครงสร้างของ Maven

    ![Imgur](http://i.imgur.com/sFgEFOM.png)
    จะสังเกตได้ว่า ใน folder user-service จะมีไฟล์ `pom.xml` อยู่ ไฟล์ pom.xml เป็นทุกสิ่งทุกอย่างของ  
    maven project ไม่ว่าจะเป็น configuration ,ชื่อไฟล์, version 

    ![pic](https://s24.postimg.org/hdqqbi2l1/image.jpg)  
    `โฟลเดอร์ src` เป็นที่เก็บsource codeที่จะถูก compile และ deploy ขึ้น production  
    `src/main/java` จะเก็บ java file  
    `src/main/java/demo` เป็น package ที่ชื่อว่า demo  
    `src/main/java/demo/UserServiceApplication.java` ไฟล์หลักของSpring Boot ถ้าไม่มีไฟล์นี้จะรันไม่ขึ้น  
    `src/main/java/resource` เก็บทรัพยากร    
    `src/main/java/resource/application.properties` เป็นไฟล์สำหรับเปลี่ยน port
    
    

    




