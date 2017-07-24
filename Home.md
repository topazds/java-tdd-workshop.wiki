### **set java home**
1. เปิด cmd แล้วพิมพ์ตามนี้

`set JAVA_HOME=C:\Program Files\Java\jdk1.8.0_131 //คำสั่ง set environment`

***

### **set java compiler**

`set PATH=.;%JAVA_HOME%\bin;%PATH%`

2. จากนั้นลองตรวจสอบว่าสามารถเรียกใช้ java compiler ได้้ด้วยคำสั่ง
`javac -version`

***

### วิธีการทำตัวรัน java compiler
สร้าง folder ที่ชื่อว่า classes เพื่อใช้เก็บคราสที่เป็นต้องการ compile และทำการ compile java ด้วยคำสั่ง

```javac -d classes Hello.java```

เราจะได้ไฟล์ที่เป็น .class ซึ่งเป็นไฟล์ที่ใช้รัน java บน windows
จากนั้นเราต้องทำการ set class path ด้วยคำสั่ง

```set CLASSPATH=.;C:\Users\Padungsak.k\Desktop\classes;%CLASSPATH%```

แค่นี้เราก็สามารถรัน java ผ่าน cmd ได้แล้วด้วยคำสั่ง

```java demo.Hello```

***

**ในการใช้คำสั่งในแต่ล่ะครั้งจะต้องอยู่ใน path ที่ถูกต้องด้วย
### คำสั่งที่ใช้ในการ เปลี่ยน path

```dir```    เรียกดูไฟล์ใน path นั้นๆ

```cd ชื่อfolder```   เข้าสู่ path ที่ต้องการ 

```cd ..```    ออกจาก path ที่อยู่ปัจจุบันไป 1 step

***

### คำสั่ง GIT

ดู List ของไฟล์ที่เราแก้ไขไป

`git status`

เพิ่มไฟล์ทั้งหมดที่มีการเปลี่ยนแปลงเข้า git staging เพื่อรอ commit ไฟล์เป็นรอบๆ

`git add .`

แพคงานที่มีการแก้ไขแล้ว comment ผ่านคำสั่ง -m

`git commit -m "your comment"`

ส่งงานที่แพคแล้วขึ้น server git

`git push origin master`
