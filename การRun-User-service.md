#### เตรียม Database
1. เปิด cmd พิมพ์ mysql แล้วกด enter หรือถ้าไม่ได้ ให้ change directory ไปที่ folder bin ของ mysql server โดยใช้คำสั่ง  
 `cd C:\Program Files\MySQL\MySQL Server 5.6\bin`  
![img1](https://s23.postimg.org/ksauenux7/pasted_image_0.png)

1. พิมพ์ `mysql -uroot -proot --port 3306`  
(-u คือ username, -p คือ password ในที่นี้มี username และ password เป็น root จึงใส่เป็น -uroot -proot ส่วน --port จะเป็น port ของMySQL)  
![img2](https://s29.postimg.org/m6z1ntmt3/pasted_image_0_1.png)

1. สร้าง Database ที่ชื่อ demo โดยพิมพ์คำสั่ง `create database demo;`  
![img3](https://s29.postimg.org/je5u3smgn/pasted_image_0_2.png)

1. พิมพ์คำสั่ง `show databases;` เพื่อดูว่ามี Database demo ที่สร้างไปหรือไม่  
![img4](https://s29.postimg.org/v4jrl6f93/pasted_image_0_3.png)


#### ขั้นตอนการ Run User service
1. Clone user-service ที่นี่
![img5](https://s27.postimg.org/44cwmjfqb/image.png)

1. แตกไฟล์

   ![img6](https://s27.postimg.org/xxjwv54df/image.png)

1. เปิดไฟล์ application.properties ด้วย IDE หรือ text editor
![img7](https://s27.postimg.org/fj9dr5s2r/image.jpg)

   เพื่อทำการแก้ไข ในส่วนของ datasource.url เลข 3306 คือเลข port ของ MySQL ถ้าเครื่องนั้นไม่ได้ใช้port3306 ให้เปลี่ยนเลข port ตามที่ใช้   
ส่วนด้านหลัง / คือชื่อ database ที่ทำการสร้างไว้ datasource.username ให้ใส่ username datasource.password ให้ใส่ password ของเครื่องนั้นๆ เหมือนกันกับที่ใส่ตอนเข้า mysql

1. เปิด cmd

1. เปลี่ยน directory ไปที่ folder user-service

   ![img8](https://s27.postimg.org/xncebspr7/image.png)

1. พิมพ์ mvn clean package เพื่อทำการ build (build ครั้งแรกใช้เวลาสักครู่)
![img9](https://s27.postimg.org/p6hhemag3/image.png)

1. พิมพ์ `java -jar ./target/user-service.jar`

1. เปิด web browser พิมพ์ `localhost:9001/users?page=1&item_per_page=5`   
page=<หน้าที่จะให้แสดง> และ item_per_page=<จำนวนรายชื่อที่จะให้แสดงในหน้านั้นๆ>

   ![img10](https://s27.postimg.org/7uh4t6gyr/image.png)

   โดยข้อมูลทีเรียกขึ้นมาแสดง จะอยู่ในไฟล์ schema.sql
![img11](https://s27.postimg.org/v9z1yj0pv/image.png)