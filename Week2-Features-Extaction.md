![](https://github.com/trabnm1313/SDTP/blob/main/Features%20extraction%20-%20Get%20food%20%26amp%3B%20store%20description.jpg)
![](https://github.com/trabnm1313/SDTP/blob/main/Features%20extraction%20-%20Feature_%20Random%20Menu.jpg)

Feature: Random Menu
    - Front end: ใช้ Vue.js ในการพัฒนา โดยมีการเขียนในรูปแบบ MVC(Model View Controller)
    - Back end: ใช้ Node.js และ Express.js ในการทำงาน โดยมีการรับ Request / Response แบบ JSON โดยจะมี Work Flow ดังนี้
        - เมื่อหน้าบ้านทำการยิง GET Request มาพร้อมกับ Filter / Tags
        - ระบบนำ Filter / Tag ที่ได้รับมาไป Query หาข้อมูลของอาหารประกอบไปด้วย Filter / Tag นั้นๆ
        - ระบบทำการสุ่มอาหารที่พบ 3 ตัวและส่งกลับไปให้กับหน้าบ้าน หรือ แสดงผลลัพธ์อีกแบบในกรณีที่หาไม่เจอ

![](https://github.com/trabnm1313/SDTP/blob/main/Features%20extraction%20-%20Order%20food.jpg)![]
Feature: Random Menu 
* Front end: ใช้ Vue.js ในการพัฒนา โดยมีการเขียนในรูปแบบ MVC (Model View Controller)
* Back end: ใช้ Node.js และ Express.js ในการทำงาน โดยมีการรับ Request / Response แบบ JSON โดยจะมี Work Flow ดังนี้ 
  * เมื่อหน้าบ้านทำการยิง POST Request โดยจะมีรายละเอียดการสั่งอาหารส่งมาแบบ JSON
  * ทำการเช็ครายละเอียดการสั่งอาหารต่างๆ เช่น ที่อยู่ วิธีการชำระเงิน
  * ถ้ายืนยันว่าถูกต้องจะทำการสั่งอาหารและแสดงสรุปรายละเอียดของการสั่งอาหาร
![](https://github.com/trabnm1313/SDTP/blob/main/Features%20extraction%20-%20Feature_%20Recipe.jpg)