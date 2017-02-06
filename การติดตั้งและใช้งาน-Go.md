1. ดาวน์โหลด Go และติดตั้งได้ที่ [`https://golang.org/dl/`](https://golang.org/dl/)
1. เปิด Command line
1. ทำการ set path ของ git โดยใช้คำสั่ง `set path=.;C:\Program Files (x86)\Git\bin;%path%`

    ![Imgur](http://i.imgur.com/YLttynl.png)
  
1. change drive ไปที่ path ที่จะทำงานนั้น
1. ใช้คำสั่ง set gopath เพื่อ set path ที่เราต้องการจะทำงาน `set gopath=C:\soa\user-service\src\test`
  
    ![Imgur](http://i.imgur.com/z5EVfmq.png)
  
1. `go get github.com/matryer/silk` หลังจากใช้คำสั่งนี้จะได้ folder bin มา

    ![Imgur](http://i.imgur.com/E5s6zfU.png)
  
1. เอาไฟล์ .md ที่ต้องการจะทดสอบไปใส่ ใน folder bin

    ![Imgur](http://i.imgur.com/voDKgat.png)
  
1. cd ไปที่ bin `cd bin`
1. ใช้คำสั่ง `silk -silk.url=”http://localhost:9001/” get_user_by_id.md` ถ้าหากผ่าน จะขึ้น PASS

    ![Imgur](http://i.imgur.com/KDXpRNJ.png)  
