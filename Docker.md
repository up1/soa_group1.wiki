# Install Docker
1. Load and Install [Docker for window 10](https://docs.docker.com/docker-for-windows/install/#download-docker-for-windows)
2. เข้า Control Panel > Programs and Features > Turn Windows features on or off
3. ติ๊กถูกที่ Hyper-V 
![](https://scontent.fbkk2-3.fna.fbcdn.net/v/t34.0-12/17618990_10207411883089464_785079431_n.png?oh=c0949921c8853b3fc2e40c1e368aff31&oe=58E08FB1)
4. คอมพิวเตอร์จะบังคับให้ Restart ก็ตามนั้นจ้าา
5. หลังจาก Restart แล้ว ดูที่มุมล่างขวาของ Window จะมีรูปปลาวาฬอยู่ รอสถานะจาก Starting เป็น Running 
6. ตอนนี้ Docker พร้อมใช้งานแล้วจ้า ลองเปิด cmd แล้วพิมพ์ docker -v เพื่อเช็คดู ถ้าขึ้น version ก็เป็นเสร็จ

# ทดลอง Push-Pull Image ขึ้น Dockerhub
ทำตาม [Doc](https://docs.docker.com/engine/getstarted/) ของ Docker โลด

