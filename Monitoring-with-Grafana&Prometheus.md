1. โหลด Prometheus จาก [`https://prometheus.io/download/`](https://prometheus.io/download/) แล้วทำการแตกไฟล์
1. ใส่ dependency ในไฟล์ pom.xml  
   ```
   <dependency>
   <groupId>com.moelholm</groupId>
   <artifactId>prometheus-spring-boot-starter</artifactId>
   <version>1.0.1</version>
   </dependency>
   ```  
1. เปิดไฟล์ prometheus.yml ในโฟลเดอร์ที่แตกไว้ ขึ้นมา เพื่อทำการแก้ไข
   ``` 
   scrape_configs:  
      - job_name: 'product-service'  
       scrape_interval: 5s  
       metrics_path: '/prometheus'  
       static_configs:  
        - targets: ['localhost:9004']   
   ``` 
   โดยดูการเว้น space ดังรูปข้างล่างนี้  
    ![img](http://i.imgur.com/BVb1ZaU.png)  
1. โหลด Grafana จาก [`http://docs.grafana.org/installation/windows/`](http://docs.grafana.org/installation/windows/) แล้วทำการแตกไฟล์
1. เปิดโฟลเดอร์ bin ของ grafana แล้วรัน `grafana-server.exe` ขึ้นมา
1. เข้าไปที่ [`http://localhost:3000/`](http://localhost:3000/)  
    ![1](http://i.imgur.com/19SrGUJ.png)
1. login ด้วย username: admin , password: admin
1. กด add data source  
    ![2](http://i.imgur.com/nZ7mwfg.png)
1. name : ใส่ data source name  
   type : เลือก Prometheus  
    ![3](http://i.imgur.com/In1sYwD.png)  
   กด save&test

   