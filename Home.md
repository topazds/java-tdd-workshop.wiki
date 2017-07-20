## set java home
1. เปิด cmd แล้วพิมพ์ตามนี้
`set JAVA_HOME=C:\Program Files\Java\jdk1.8.0_131 //คำสั่ง set environment`
`set PATH=.;%JAVA_HOME%\bin;%PATH%`
2. จากนั้นลองตรวจสอบว่าสามารถเรียกใช้ java compiler ได้้ด้วยคำสั่ง
`javac -version`

## วิธีการทำตัวรัน java compiler

// Java class day 4 (19/7/2017)
		// javahome >> C:\Program Files\Java\jdk1.8.0_131
		//
		// set JAVA_HOME=C:\Program Files\Java\jdk1.8.0_131 //คำสั่ง set environment
		// variable
		// set PATH=.;%JAVA_HOME%\bin;%PATH% //
		//
		// javac -version
		// //สร้าง แฟ้ม classes ก่อน
		// javac -d classes Hello.java
		// set CLASSPATH=.;C:\Users\Padungsak.k\Desktop\classes;%CLASSPATH%
		// java demo.Hello