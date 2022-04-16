## User Flow
* ผู้ใช้งานหลัก : Customer

![New Feature User Flow]()

## UI Flow

![New Feature UI Flow]()

### Main Page
> เป็นหน้าแรกที่ User จะได้เจอเมื่อเข้ามาในเว็บไซต์ ทำหน้าที่เป็นหน้าหลักในการเชื่อมไปยังหน้าอื่นๆต่อไป

ประกอบไปด้วยปุ่ม 3 ปุ่มที่สำคัญ คือ
* ปุ่มสุ่ม โดยเมื่อกดจะแสดงผลไปที่หน้า Filter เพื่อที่ใช้งาน Feature Random Menu
* ปุ่มสั่งซื้อ โดยเมื่อกดจะแสดงผลไปที่หน้า Food inStore Search เพื่อให้ User ค้นหาร้านอาหารตามเมนูที่ User ต้องการเลือกซื้อ  
* ปุ่มทำเอง โดยเมื่อกดจะแสดงผลไปที่หน้า Search for Recipe เพื่อให้ User ค้นหาสูตร/วิธีทำเมนูอาหารที่มีอยู่ในระบบ

ข้อมูลที่ต้องใช้สำหรับหน้านี้ 
* ไม่มี 

***

### Search for Recipe
> เป็นหน้าที่เข้ามาหลังจากการกดปุ่มลองทำเองจากหน้าหลัก โดยในหน้านี้ User จะสามารถค้นหาสูตรของเมนูอาหารที่มีอยู่ในระบบจากชื่อเมนูนั้นๆ เพื่อนำไปใช้ประกอบการทำอาหารได้

องค์ประกอบที่สำคัญ คือ
* Search bar ที่มีไว้สำหรับใส่ชื่อเมนูที่ต้องการค้นหา
* Filter ที่เป็นตัวกรอกสำหรับจำกัดการแสดงผลเมนูที่ค้นหามาได้

ข้อมูลที่ต้องใช้สำหรับหน้านี้ 
* ข้อมูลเมนูอาหารที่มีชื่อตรงกันกับที่ค้นหา

***

### Recipe
> เป็นหน้าที่จะแสดงผลสูตรอาหารนั้นๆ รายละเอียดทั้งหมดของสูตรจะถูกแสดงอยู่ในหน้านี้

องค์ประกอบที่สำคัญ คือ 
* รูปอาหาร
* ข้อมูลอาหาร ซึ่งประกอบไปด้วย
  * ชื่อเมนูอาหาร
  * ส่วนผสม
  * วิธีการทำ
* ปุ่มหัวใจ (สำหรับ feature favorite ที่จะมีเพิ่มเติมในอนาคต)
* ปุ่มย้อนกลับ

ข้อมูลที่ต้องใช้สำหรับหน้านี้ 
* ข้อมูลของอาหารที่ถูกเลือก

***

## Acceptance Test
| Case No | Case Name | Case Decription | Input | Expected Result | Test Result |
| :-----------: | :-----------: | :-----------: | :-----------: | :-----------: | :-----------: |
| 1 | - | - | - | - | - |

**Data Sample for Acceptance Test**
| id | name | tag 1 | tag 2 | tag 3 |
| :-----------: | :-----------: | :-----------: | :-----------: | :-----------: |
| 1 | - | - | - | - |

***

## Technical
> ### Frontend
<img src="https://github.com/trabnm1313/SDTP/blob/main/conception%20image/Assets/Miro/Flow1-Tech-Frontend.png?raw=true" height="350">

* HTML
* CSS
* Bootstrap 
* Vue.js
* Axios
<img src="https://github.com/trabnm1313/SDTP/blob/main/conception%20image/Assets/logo/html.png?raw=true" height="150">
<img src="https://github.com/trabnm1313/SDTP/blob/main/conception%20image/Assets/logo/CSS3_logo_and_wordmark.svg(1).png?raw=true" width="100">
<img src="https://github.com/trabnm1313/SDTP/blob/main/conception%20image/Assets/logo/bootstrap-stack.png?raw=true" width="120">
<img src="https://github.com/trabnm1313/SDTP/blob/main/conception%20image/Assets/logo/vue-logo.png?raw=true" width="120">

***

> ### Backend

<img src="https://github.com/trabnm1313/SDTP/blob/main/conception%20image/Assets/Miro/Flow1-RandomAPI.png?raw=true" height="350">

* Node.js
* Express.js
  
![BackendLogo](https://github.com/trabnm1313/SDTP/blob/main/conception%20image/Assets/logo/backend-logo.png)
  
 ### Random Menu API  
> ใข้สำหรับสุ่มเมนูอาหารมากสุด 3 เมนูโดยใช้ Filters/Tags ที่ User ใส่เข้ามา
  
<table>
<tbody>
<tr>
    <td>End Point</td>
    <td>"/searchMenu"</td>
  </tr>
  <tr>
    <td>Port</td>
    <td></td>
  </tr>
  <tr>
    <td>Request</td>
    <td>GET</td>
  </tr>
  <tr>
    <td>Parameters</td>
    <td></td>
  </tr>
  <tr>
    <td>Response</td>
    <td>JSON Array[Object]</td>
  </tr>
  <tr>
    <td rowspan="4">Status Message<br></td>
    <td> - </td>
  </tr>
  <tr>
    <td> - </td>
  </tr>
  <tr>
    <td> - </td>
  </tr>
  <tr>
    <td> - </td>
  </tr>
</tbody>
</table>  
  
 ### Flow
<img src="" alt="flow backend">

***

> ### Database: Firebase Cloud-FireStore
  
### Menu Data Structure  
| Attributes | Datatype |
| ------------- | ------------- |
| ID | String (Auto generate) |
| name | String |
| description| String |
| recipe | Object |
| tags | Array[String] |
  
### Examples  

* Collection: Menu   
* Attributes: 
  * ID: a62efc05-373e-4308-a834-1d8940803a6a
  * name: "ข้าวผัดหมู"
  * description: "ข้าวที่นำไปผัดกับหมูใส่ซอสปรุงรสและเครื่องเขียง"
  * recipe: {  
      "Steps": ["เตรียมวัสถุดิบ", "นำข้าวลงไปผัด", "ใส่น้ำตาล และ น้ำปลา 2 ช้อนโต๊ะ", "ใส่หมู", ...]  
      "Ingredient": Array [{
      "item": "หมู", 
      "value": 500g
      },{
      "item": "ข้าว"
      "value": 100g
      }]    
    }
* tags: ["ข้าว", "หมู", "ผัด", ...]