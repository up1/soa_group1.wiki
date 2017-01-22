1.ดาวน์โหลด หรือ clone demo service จาก https://github.com/up1/demo-service.git

2.change drive ใน command line ไปที่โฟลเดอร์ demo service และเข้าไปที่ user-service

``````````cd demo-service-master``````````

``````````cd user-service``````````

3.พิมพ์ mvn clean package (folder ที่จะรัน maven ได้ต้องมีไฟล์ pom.xml ซึ่งเป็นตัวconfiguration ของ maven)
เมื่อทำการ build เรียบร้อยแล้ว จะมีโฟลเดอร์ target อยู่ภายใน โฟลเดอร์ user-service ซึ่งเป็นสิ่งที่maven ทำการ compile และสร้างให้อัตโนมัติ 
ถ้าใช้คำสั่ง mvn clean โฟลเดอร์ target จะหายไป เป็นการเคลียร์สิ่งที่ maven ทำอยู่ก่อนหน้าทั้งหมด พอใช้คำสั่ง mvn clean package แล้ว folder target จะกลับมา และในนั้นจะมี ไฟล์ user-service.jar อยู่