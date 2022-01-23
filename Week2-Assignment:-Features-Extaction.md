![](https://github.com/trabnm1313/SDTP/blob/main/Features%20extraction%20-%20Get%20food%20%26amp%3B%20store%20description.jpg)

# Feature: Get food & store description
* Front end: ใช้ Vue.js ในการพัฒนา โดยมีการเขียนในรูปแบบ MVC(Model View Controller)
* Back end: ใช้ Node.js และ Express.js ในการทำงาน โดยมีการรับ Request / Response แบบ JSON โดยจะมี Work Flow ดังนี้
  * เมื่อหน้าบ้านทำการ GET Request
  * ระบบนำ Store name ไป Query หาข้อมูลของ Store ที่มีชื่อตรงกันกับที่รับเข้ามา
  * ระบบส่งคืนข้อมูลร้านค้าพร้อมกับรายการอาหารที่ร้านค้านั้นๆมี หรือ แสดงผลลัพธ์อื่่นๆในกรณีที่ไม่มีร้านค้าตรงกัน

***

![](https://github.com/trabnm1313/SDTP/blob/main/Features%20extraction%20-%20Feature_%20Random%20Menu.jpg)

# Feature: Random Menu
* Front end: ใช้ Vue.js ในการพัฒนา โดยมีการเขียนในรูปแบบ MVC(Model View Controller)
* Back end: ใช้ Node.js และ Express.js ในการทำงาน โดยมีการรับ Request / Response แบบ JSON โดยจะมี Work Flow ดังนี้
  * เมื่อหน้าบ้านทำการยิง GET Request มาพร้อมกับ Filter / Tags
  * ระบบนำ Filter / Tag ที่ได้รับมาไป Query หาข้อมูลของอาหารประกอบไปด้วย Filter / Tag นั้นๆ
  * ระบบทำการสุ่มอาหารที่พบ 3 ตัวและส่งกลับไปให้กับหน้าบ้าน หรือ แสดงผลลัพธ์อีกแบบในกรณีที่หาไม่เจอ

***

![](https://github.com/trabnm1313/SDTP/blob/main/Features%20extraction%20-%20Order%20food.jpg)
# Feature: Order food
* Front end: ใช้ Vue.js ในการพัฒนา โดยมีการเขียนในรูปแบบ MVC (Model View Controller)
* Back end: ใช้ Node.js และ Express.js ในการทำงาน โดยมีการรับ Request / Response แบบ JSON โดยจะมี Work Flow ดังนี้ 
  * เมื่อหน้าบ้านทำการยิง POST Request โดยจะมีรายละเอียดการสั่งอาหารส่งมาแบบ JSON
  * ทำการเช็ครายละเอียดการสั่งอาหารต่างๆ เช่น ที่อยู่ วิธีการชำระเงิน
  * ถ้ายืนยันว่าถูกต้องจะทำการสั่งอาหารและแสดงสรุปรายละเอียดของการสั่งอาหาร

***

![](https://github.com/trabnm1313/SDTP/blob/main/Features%20extraction%20-%20Feature_%20Recipe.jpg)
# Feature: Search Recipe
* Front end: ใช้ Vue.js ในการพัฒนา โดยมีการเขียนในรูปแบบ MVC (Model View Controller)
* Back end: ใช้ Node.js และ Express.js ในการทำงาน โดยมีการรับ Request / Response แบบ JSON โดยจะมี Work Flow ดังนี้ 
  * เมื่อหน้าบ้านทำการยิง GET Request มาพร้อมกับ Recipe Name
  * ระบบนำ Recipe Name ที่ได้รับมาไป Query หาข้อมูลในเมนูทั้งหมด
  * ระบบทำการค้นหาสูตรอาหาร ถ้าเจอสูตรอาหารจะส่งกลับไปให้กับหน้าบ้าน หรือ แสดงผลลัพธ์อีกแบบในกรณีที่หาไม่เจอ

***

# [Prototype](https://www.figma.com/proto/NccS8JgRZyRiY0834PUYQv/Design-SDTP?node-id=81%3A1827&scaling=min-zoom&page-id=1%3A2&starting-point-node-id=81%3A1827)

# Feature: Random Menu
* Test Case : Random Menu
![Feature : Random Menu](https://github.com/trabnm1313/SDTP/blob/main/Random%20Menu.png?raw=true)
***
# Feature: Order food
* Test Case : Order food
![Feature : OrderFood](https://github.com/trabnm1313/SDTP/blob/main/Order%20Food.png?raw=true)
***
# Feature: Get food & store description
* Test Case : Get food & store description
![Feature : GetFood](https://github.com/trabnm1313/SDTP/blob/main/GetFood.png?raw=true)
***
# Feature: Search Recipe
* Test Case : Search Recipe
![Feature : ShowRecipe](https://github.com/trabnm1313/SDTP/blob/main/ShowRecipe.png?raw=true)
***