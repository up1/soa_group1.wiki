1. สร้างfolder public ในโฟลเดอร์ user-service อีกทีนึง
2. เอาไฟล์ hello.js และ index.html จาก [github.com/up1/demo-service](https://github.com/up1/demo-service) มาใส่ในfolder service  
![img1](http://i.imgur.com/qg9jMnL.png)

1. ทำการ Start service
1. เปิด cmd แล้ว cd ไปที่ folder user-service จากนั้นพิมพ์ 
`mvn spring-boot:run -Dserver.port=9000`   
เพื่อทำการ Start web application ที่ port 9000
1. ลองเข้าไปที่ `localhost:9000` จะเห็นว่ายังใช้ไม่ได้
![img2](http://i.imgur.com/EalEzlo.png)

1. ให้ทำการเพิ่มโค้ด ดังบรรทัดที่ 13 `@CrossOrigin(origins = "*")`
![img3](http://i.imgur.com/DGCnjhZ.png)

1. ไป restart Port 9000 ใหม่  
![img4](http://i.imgur.com/X39uOl0.png)

1. เข้าไปที่ `localhost:9000`
![img5](http://i.imgur.com/ioRe5Tp.png)

1. ลองเปลี่ยนเป็น `@CrossOrigin(origins = "http://localhost:9000/")` แล้ว restart service



