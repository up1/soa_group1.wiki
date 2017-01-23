
### Temporary setting Up Java compiler path

ตรวจสอบเวอร์ชันของ java ด้วย cmd

`java -version`

ตรวจสอบ javac (Java compiler) ด้วยคำสั่ง

`javac -version`

ถ้าระบบไม่สามารถเรียกใช้ javac ได้, 

คุณจำเป็นต้องระบุที่อยู่ sdk ด้วยคำสั่งด้านล่าง

1.Set java home path (without space)

`set JAVA_HOME=*your jdk path* `

2.Put this path into system

`set PATH=.;%JAVA_HOME%\bin'%PATH%`


[back to home](https://github.com/up1/soa_group1/wiki)