## Install Docker
1. Load and Install [Docker for window 10](https://docs.docker.com/docker-for-windows/install/#download-docker-for-windows)
2. เข้า Control Panel > Programs and Features > Turn Windows features on or off
3. ติ๊กถูกที่ Hyper-V 

![](https://scontent.fbkk2-3.fna.fbcdn.net/v/t34.0-12/17618990_10207411883089464_785079431_n.png?oh=c0949921c8853b3fc2e40c1e368aff31&oe=58E08FB1)

4. คอมพิวเตอร์จะบังคับให้ Restart ก็ตามนั้นจ้าา
5. หลังจาก Restart แล้ว ดูที่มุมล่างขวาของ Window จะมีรูปปลาวาฬอยู่ รอสถานะจาก Starting เป็น Running 
6. ตอนนี้ Docker พร้อมใช้งานแล้วจ้า ลองเปิด cmd แล้วพิมพ์ docker -v เพื่อเช็คดู ถ้าขึ้น version ก็เป็นเสร็จ

## ทดลอง Push-Pull Image ขึ้น Dockerhub
ทำตาม [Doc](https://docs.docker.com/engine/getstarted/) ของ Docker โลด
**สิ่งที่ต้องทำได้จากขั้นตอนนี้คือ**
1. มี account Docker hub
2. Create Repo 
3. Push-Pull images

## Spring Boot with Docker - Containerize
1. เปิด cmd แล้ว cd เข้าไปที่โปรเจค สั่ง `mvn package`
2. หาไฟล์ .jar ในโฟลเดอร์ target 
3. พิมพ์ใน cmd `java -jar target/ชื่อไฟล์.jar` 
4. ลองเข้า  localhost:8080 เพื่อเปิดเซอร์วิสของเรา![](https://scontent.fbkk2-3.fna.fbcdn.net/v/t35.0-12/17693102_10207412241698429_1510820183_o.png?oh=1f2242d01acf61a09cf6d157462675fb&oe=58E067A4)
5. เปิดโฟลเดอร์ `src/main` แล้วสร้างโฟลเดอร์ชื่อ docker
6. ในโฟลเดอร์ `src/main/docker` สร้างไฟล์ชื่อ `Dockerfile` เป็นไฟล์ไม่มีนามสกุล
7. พิมพ์ตามนี้ลงใน Dockerfile _//อย่าลืมแก้ชื่อไฟล์.jar ด้วยนะ_

``` FROM frolvlad/alpine-oraclejdk8:slim
VOLUME /tmp
ADD ชื่อไฟล์.jar app.jar
RUN sh -c 'touch /app.jar'
ENV JAVA_OPTS=""
ENTRYPOINT [ "sh", "-c", "java $JAVA_OPTS -Djava.security.egd=file:/dev/./urandom -jar /app.jar" ] ```

8. ไปที่ไฟล์ `pom.xml` แล้วนำเหล่านี้ไปแปะ

``` <properties>
   <docker.image.prefix>**mimiiiz**</docker.image.prefix>
</properties>
<build>
    <plugins>
        <plugin>
            <groupId>com.spotify</groupId>
            <artifactId>docker-maven-plugin</artifactId>
            <version>0.4.11</version>
            <configuration>
                <imageName>${docker.image.prefix}/${project.artifactId}</imageName>
                <dockerDirectory>src/main/docker</dockerDirectory>
                <resources>
                    <resource>
                        <targetPath>/</targetPath>
                        <directory>${project.build.directory}</directory>
                        <include>${project.build.finalName}.jar</include>
                    </resource>
                </resources>
            </configuration>
        </plugin>
    </plugins>
</build>
```

แก้ ` <docker.image.prefix>springio</docker.image.prefix>` จาก `mimiiiz` เป็นชื่อ account เราใน docker hub _// ต้องสร้าง repo ชื่อเดียวกับเซอร์วิสเราใน docker hub ก่อนนะ_

![](https://scontent.fbkk2-3.fna.fbcdn.net/v/t35.0-12/17692570_10207412039933385_465477278_o.png?oh=a0e00d087b66738756a4750b42d55d51&oe=58E05173)

9. กด `alt + Enter` ตรง docker-maven-plugin เพื่อ import แล้ว sync 
10. ปิดที่รันเซิร์ฟทิ้งไว้ทิ้งไปก่อน
11. ทำการ build โปรเจคผ่าน docker 

``` 
docker login
mvn package docker:build
```

12. Push โปรเจคขึ้น Docker Hub ทำตามใน  [Doc](https://docs.docker.com/engine/getstarted/step_six/#step-1-tag-and-push-the-image) ของ Docker ที่เคยให้อ่าน

13. ลองเช็คในเว็บ Docker Hub ดู มันจะเห็นสิ่งที่เราอัพขึ้นมา
![](https://scontent.fbkk2-3.fna.fbcdn.net/v/t35.0-12/17693102_10207412241698429_1510820183_o.png?oh=1f2242d01acf61a09cf6d157462675fb&oe=58E067A4)

14. สุดท้ายก็ลองรันผ่าน Docker จย้าาาาาา
``` docker run -p 8080:9002 -t mimiiiz/authentication-service ```
- 8080 คือ port ที่จะให้ข้างนอกเรียก
- 9002 คือ port ภายในของเซอร์วิสเรา