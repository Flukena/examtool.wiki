# Flow of ค้นหาหลักสูตร ปริญญาโท

โดยจะเป็นเว็ปที่ผู้ใช้ใช่ในการลงทะเบียนเพื่อทำการลงทะเบียนในการจองคิวฉีดยา Covid-19
มี features หลัก ๆ ดังนี้

* Features: กรอกข้อมูลลงฟอร์มเพื่อ Filter ข้อมูล
* Features: Login/ Register
* Features: สมัครหลักสูตร

# Features ที่สนใจจะทำ Login/ Register

## User Flow

<img src="https://sv1.picz.in.th/images/2022/05/10/HtZeFP.jpg" alt="Htzilb.png" border="0">
## โดยจะให้ใส่ Email และ Password ใส่เข้าใช้งาน ในการสมัครหลักสูตรต่าง

## UI Flow
<img src="https://sv1.picz.in.th/images/2022/05/10/Ht1iol.jpg" alt="Htzilb.png" border="0">
### ล็อคอินเข้าสู่ระบบ
<img src="https://sv1.picz.in.th/images/2022/05/10/HtcbuZ.jpg" alt="Htzilb.png" border="0">
### สมัครสมาชิก


# Technical
## frontend
### จะใช้ในส่วนของ VueJs เพื่อเป็น Framework สำหรับแสดงผล HTML และส่งคำสั่งด้วย axios
## backend
### จะใช้ในส่วนของ Express ทำเป็น RestApi
## Database
### ใช้เป็น Mongodb บน Clound 



#Acceptance test
## Login
Case No.|Case name|Input|Test Result
:---: | :---:| :---:| :---:|
1|ไม่ใส่ข้อมูล|email "",password ""|กรุณาพิมพ์ข้อความ
2|ใส่ข้อมูลผิด|email"xxx@kmtila.ac.th",password"123456"| ไม่มีข้อมูลผู้ใช้
3| ใส่ข้อมูลถูกต้อง|email"62070195@kmtil.ac.th", password"123456"| เข้าสู่ระบบสำเร็จ

## Register
Case No.|Case name|Input|Test Result
:---: | :---:| :---:| :---:|
1|ไม่ใส่ข้อมูล|email "",password ""|กรุณาพิมพ์ข้อความ
2|ใส่ข้อมูลผิด|email"xxx@kmtila.ac.th",password"123456"| ไม่มีข้อมูลผู้ใช้
3| ใส่ข้อมูลถูกต้อง|email"62070195@kmtil.ac.th", password"123456"| สมัครสมาชิกสำเร็จ





