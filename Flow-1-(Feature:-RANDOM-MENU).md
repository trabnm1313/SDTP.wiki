## User Flow
* ผู้ใช้งานหลัก : Customer

## UI Flow
### Main Page
> เป็นหน้าแรกที่ผู้ใช้งานที่เข้ามาในเว็บไซต์จะได้เจอ ทำหน้าที่เป็นหน้าหลักในการเชื่อมไปยังหน้าอื่นๆต่อไป

ประกอบไปด้วยปุ่ม 3 ปุ่มที่สำคัญ คือ
* ปุ่มสุ่ม โดยเมื่อกดจะแสดงผลไปที่หน้า Filter เพื่อที่ใช้งาน Feature Random Menu
* ปุ่มสั่งซื้อ โดยเมื่อกดจะแสดงผลไปที่หน้า Food inStore Search เพื่อให้ผู้ใช้งานค้นหาร้านอาหารตามเมนูที่ผู้ใช้งานต้องการเลือกซื้อ  
* ปุ่มทำเอง โดยเมื่อกดจะแสดงผลไปที่หน้า Search for Recipe เพื่อให้ผู้ใช้งานค้นหาสูตร/วิธีทำเมนูอาหารที่มีอยู่ในระบบ

ข้อมูลที่ต้องใช้สำหรับหน้านี้ 
* ไม่มี 

### Menu Filtering
> เป็นหน้าที่เข้ามาหลังจากการกดปุ่มสุ่มที่อยู่หน้า Main Menu โดยหน้านี้เป็นหน้าที่จะให้ ผู้ใช้งานป้อนเลือกตัวเลือกต่าง ๆ เกี่ยวกับเมนูที่ผู้ใช้งานต้องการอยากจะให้ระบบสุ่มขึ้นมาให้

องค์ประกอบที่สำคัญ คือ
* Form ของเหล่าตัวกรองต่าง โดยจะมาในรูปแบบของ Radio Button เช่น เมนูเส้น เมนูข้าว
* ปุ่มย้อนกลับ ทำหน้าที่เป็นปุ่มสำหรับย้อนกลับไปที่หน้า Main Page

ข้อมูลที่ต้องใช้สำหรับหน้านี้ 
* ข้อมูลตัวกรองทั้งหมดที่มีอยู่ในระบบ
* ความสัมพันธ์กันของแต่ละตัวกรอง หมวดหมู่ ประเภทของตัวกรอก

### Random Menu Display Page
> เป็นหน้าที่จะแสดงผลการสุ่ม โดยจะนำเสนอให้ผู้ใช้งานเลือก 3 เมนู (หากมีเมนูที่เข้าข่ายกับตัวกรอกมากกว่า 2 เมนูขึ้นไป)

องค์ประกอบที่สำคัญ คือ 
* Card เมนูอาหาร ที่จะมีรูปภาพของอาหารนั้น ๆ อยู่ 
* ปุ่มสุ่มใหม่ เพื่อให้ผู้ใช้งานได้ทำการสุ่มเมนูขึ้นมาใหม่ หากเมนูที่ปรากฏนั้นยังไม่ถูกใจผู้ใช้งาน 
* Logo เป็นรูปภาพขนาดเล็กที่มีไว้เพื่อให้ผู้ใช้งานสามารถกดเพื่อกลับไปที่หน้า Main Page ได้
* Pop-up Card ที่จะปรากฏขึ้นมาเมื่อผู้ใช้งานกดไปที่เมนูอาหารที่ปรากฏอยู่บนหน้าจอ
  * รูปภาพอาหาร 
  * ชื่อเมนูอาหาร  
  * รายละเอียดสั้น ๆ ของอาหาร  
  * ปุ่มวิธีทำ ที่จะทำหน้าที่แสดงผลไปที่หน้า Search for Recipe  
  * ปุ่มซื้อ ที่จะทำหน้าที่แสดงผลไปที่หน้า Food inStore Search

ข้อมูลที่ต้องใช้สำหรับหน้านี้ 
* ข้อมูลของอาหารที่ผ่านการคัดกรองมาเเล้ว ทั้งหมด 3 เมนู
## Acceptance Test
ตาราง excel มาแปะ

## Technical
> ### Frontend
 ### Stack
  * HTML
  * CSS
  * Bootstrap 
  * Vue.js
  * Axios

<img src="https://github.com/trabnm1313/SDTP/blob/main/conception%20image/Assets/logo/html(1).png?raw=true" width="120">
<img src="https://github.com/trabnm1313/SDTP/blob/main/conception%20image/Assets/logo/CSS3_logo_and_wordmark.svg(1).png?raw=true" width="120">
<img src="https://github.com/trabnm1313/SDTP/blob/main/conception%20image/Assets/logo/bootstrap-stack.png?raw=true" width="120">
<img src="https://github.com/trabnm1313/SDTP/blob/main/conception%20image/Assets/logo/vue-logo.png?raw=true" width="120">

 ### Deploy: Firebase 
<img src="https://github.com/trabnm1313/SDTP/blob/main/conception%20image/Assets/logo/1335026.png?raw=true" width="120">

> ### Backend
นำรูปมาแปะพร้อมเขียนอธิบาย
> ### Database: Firebase Cloud-FireStore
นำรูปมาแปะพร้อมเขียนอธิบาย (ถ้ามี)  
* Collection: Menu   
* Attributes: 
  * Id: number (auto generate)
  * Name: String
  * Description: String
  * Recipe: {  
      "Steps": Array [String]  
      "Ingredient": Array [{
      "item": String, 
      "value": number
      }]    
    }
* Tags: Array [String]



