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
