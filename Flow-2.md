## User Flow (feature getfood and Store discription)
ผู้ใช้งานหลัก: Customer 

* โดยลูกค้าจะมี 2 เส้นทางที่สามารถใช้งาน Feature นี้ได้ 
1. เข้าใช้งานโดยตรงผ่านทางหน้า Main Page โดยเลือกสั่งซื้อ เเล้วทำการค้นหาชื่อเมนูอาหารที่ user ต้องการ 
![UserFlow-Way1](https://github.com/trabnm1313/SDTP/blob/main/conception%20image/Assets/Flow2/Flow2-UserFlow-Way1.PNG?raw=true)
2. เข้าใช้งานได้ผ่านทางการใช้งานระบบสุ่ม หลังจากที่ลูกค้าพอใจกับเมนูที่ระบบสุ่มขึ้นมาให้ แล้วเลือกสั่งซื้อ ระบบจะทำการค้นหาร้านค้าที่มีเมนูนั้นขายให้โดยอัติโนมัติ 
![UserFlow-Way1](https://github.com/trabnm1313/SDTP/blob/main/conception%20image/Assets/Flow2/Flow2-UserFlow-Way2.PNG?raw=true)
## UI Flow
### Main Page 
>เป็นหน้าแรกที่ผู้ใช้งานจะได้เจอที่เมื่อเข้ามาในเว็บไซต์ ทำหน้าที่เป็นหน้าหลักในการเชื่อมไปยังหน้าอื่นๆต่อไป (อ่านเพิ่มเติมได้ที่ Flow 1 Main Page) 

### Random Menu Display Page 
>เป็นหน้าที่จะแสดงผลการสุ่มเมนูอาหารของระบบ โดยจะนำเสนอให้ผุ้ใช้งานเลือก 3 เมนู (อ่านเพิ่มเติมได้ที่ Flow 1 Random Menu Display Page) 

### Search  Food in Store  
>เป็นหน้าค้นหาร้านค้าที่มีเมนูอาหารต่างๆขาย โดยจะสามารถค้นหาได้โดยระบุชื่อเมนูอาหารที่ต้องการสั่งซื้อลงในช่องค้นหาที่ด้านบนของหน้าเว็บ 
จะประกอบไปด้วย 2 ส่วนด้วยกันก็คือ 
1. ส่วนช่องการค้นหาด้านบน เป็นส่วนที่เอาไว้ให้ผู้ใช้งานกรอกชื่อเมนูอาหารเพื่อค้นหาร้านอาหารที่มีเมนูนั้นๆขายอยู่ 
2. ส่วนของการแสดงผลการค้นหา เป็นจุดที่อยู่ตรงกลางหน้าจอโดยจะแสดงร้านค้าต่างๆ ที่มีเมนูอาหารที่ผู้ใช้ได้ค้นหาให้ผู้ใช้งานได้เลือกซื้ออาหารจากร้านค้านั้นๆ ในส่วนนี้จะมีการแสดงข้อมูลรายละเอียดร้านค้าดังนี้ ชื่อร้านค้า ชื่อเมนูอาหาร(แต่ละร้านค้าอาจจะเรียกไม่เหมือนกัน) รูปภาพเมนูนั้นๆ ที่อยู่ของร้านค้า ราคาของอาหาร และคะแนนของอาหารจานดังกล่าว หรือหากไม่มีร้านค้าที่มีอาหารที่ค้นหาอยู่เลย ก็จะแสดงผลการค้นหาว่าไม่มีร้านค้าที่ขายอาหารนั้นๆแทน 

ข้อมูลที่จำเป็นต้องใช้สำหรับหน้านี้ 
 * ข้อมูลของร้านอาหารที่มีอาหารที่ค้นหาอยู่ 

## Acceptance Test
<table>
<thead>
  <tr>
    <th>Case No</th>
    <th>Case Name</th>
    <th>Case Description</th>
    <th>Input</th>
    <th>Expected Result</th>
    <th>Test Result</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>1</td>
    <td>หาอาหารจากชื่อ</td>
    <td>หาอาหารจากชื่อที่ใส่ไปในช่อง Search แบบเจาะจง</td>
    <td>{name: "ข้าวผัดหมู"}</td>
    <td>{<br/>storeID: "75bce362-1439-430e-affb-33e9ee175c80", <br/>storeName: "รัศมีขายอาหาร", <br/>menu: [a62efc05-373e-4308-a834-1d8940803a6a] <br/>}</td>
    <td>แสดงเมนูอาหารทั้งหมดที่มีชื่อ "ข้าวผัดหมู"</td>
  </tr>
  <tr>
    <td>2</td>
    <td>หาอาหารหลายๆชนิดจากชื่อ</td>
    <td>หาอาหารจากชื่อที่ใส่ไปในช่อง Search โดยไม่เจาะจงชื่อเมนู</td>
    <td>{name: "ข้าวผัด"}</td>
    <td>{<br/>storeID: "75bce362-1439-430e-affb-33e9ee175c80", <br/>storeName: "รัศมีขายอาหาร", <br/>menu: [a62efc05-373e-4308-a834-1d8940803a6a, eb0f912c-ca6a-4144-af30-caf31b8dbfb6] <br/>}</td>
    <td>เมนูอาหารทั้งหมดที่มีชื่อว่า "ข้าวผัด"</td>
  </tr>
  <tr>
    <td>3</td>
    <td>หาอาหารจากชื่่อที่ไม่มีอยู่จริง</td>
    <td>หาอาหารจากชื่อที่ใส่ไปในช่อง Search</td>
    <td>{name: "บ๋วยโชยุราดวาซาบิ"}</td>
    <td>{error: {status: 404, err: "Not Found" }}</td>
    <td>Error ว่าไม่พบอาหารที่ Search</td>
  </tr>
</tbody>
</table>

**Data Sample for Acceptance Test**
> ตัวอย่าง Data ที่อยู่ในฐานข้อมูล
  
<table>
<thead>
  <tr>
    <th>Store ID</th>
    <th>Store Name</th>
    <th>Store Description</th>
    <th>Menu </th>
    <th>Location</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>"75bce362-1439-430e-affb-33e9ee175c80"</td>
    <td>"รัศมีขายอาหาร"</td>
    <td>“ร้านอาหารไทย รสเด็ด ราคาถูก วิวสวย”</td>
    <td>1. ข้าวผัดหมู<br/> 2. ข้าวผัดไก่<br/> 3. ก๋วยเตี๋ยว<br/> 4. ส้มตำ <br/></td>
    <td>“10-2/12 ถนนเทพารักษ์ อำเภอบางพลี ตำบลบางปลา จังหวัดเลย”</td>
  </tr>
  <tr>
    <td>"55404108-c90c-4922-960c-fe801ff7002c"</td>
    <td>“สมชายก๋วยเตี๋ยว”</td>
    <td>“ร้านอาหารตะวันออก สวยหรูถูกใจคุณผู้ชาย”</td>
    <td> 1. แฮมเบอร์เกอร์<br/> 2. สปาเก็ตตี้<br/> 3. ซุปเห็ดแชมปิยอง <br/> 4. หมูอบทรัฟเฟิล<br/></td>
    <td>“52/51 กรุงเทพมหานคร” ถนนศรีนครินทร์ Chin”</td>
  </tr>
</tbody>
</table>

## Technical
> ### Frontend
![Frontend flow2](https://github.com/trabnm1313/SDTP/blob/main/conception%20image/Assets/Flow2/Flow2-Tech-Frontend.png?raw=true)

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
![Backend Flow2](https://github.com/trabnm1313/SDTP/blob/main/conception%20image/Assets/Flow2/Flow2-Tech-Backend.png?raw=true)
* Node.js
* Express.js

![BackendLogo](https://github.com/trabnm1313/SDTP/blob/main/conception%20image/Assets/logo/backend-logo.png)

 ### Store API
> ใข้สำหรับค้นหาเมนูอาหารโดยใช้ ชื่อเมนูอาหาร ที่ User ใส่เข้ามา

<table>
<tbody>
<tr>
    <td>End Point</td>
    <td>"/search/menu"</td>
  </tr>
  <tr>
    <td>Port</td>
    <td>9494</td>
  </tr>
  <tr>
    <td>Request</td>
    <td>GET</td>
  </tr>
  <tr>
    <td>Parameters</td>
    <td>ชื่อเมนูอาหาร ที่รับเข้ามา</td>
  </tr>
  <tr>
    <td>Response</td>
    <td>JSON Array[Object]</td>
  </tr>
  <tr>
    <td rowspan="4">Status Message<br></td>
    <td>200 OK</td>
  </tr>
  <tr>
    <td>400 Bad Request: หากไม่ได้รับ Parameter ที่ถูกต้อง</td>
  </tr>
  <tr>
    <td>404 Not Found: หากไม่มีผลลัพธ์การค้นหา</td>
  </tr>
  <tr>
    <td>500 Internal Server Error: หาก Server backend เกิดข้อผิดพลาด</td>
  </tr>
</tbody>
</table>

> ### Flow
![GetStore Flow](https://github.com/trabnm1313/SDTP/blob/main/conception%20image/Assets/Flow2/Flow2-Getstore-Flow.png?raw=true)

***

> ### Database: Firebase Cloud-FireStore

### Store Data Structure  
| Attributes | Datatype |
| ------------- | ------------- |
| storeID | String (Auto generate) |
| storeName | String |
| menu| Array[Menu] |

### Examples  

* Collection: Store
* Attributes: 


        `Store: { 

		storeID: “dff1dba8-df57-4819-8c8e-a6859247aac1”, 

		storeName: “รัศมีขายอาหาร”, 

		menu: [{  ID: "a62efc05-373e-4308-a834-1d8940803a6a", 
                          name: "ข้าวผัดหมู", 
                          description: "ข้าวที่นำไปผัดกับหมูใส่ซอสปรุงรสและเครื่องเขียง", 
                          recipe: { "Steps": ["เตรียมวัสถุดิบ", "นำข้าวลงไปผัด", "ใส่น้ำตาล และ น้ำปลา 2 ช้อนโต๊ะ", "ใส่หมู"],  
                                    "Ingredient": Array [{ "item": "หมู", "value": 500g },{ "item": "ข้าว" "value": 100g }] }, 
                          tags: ["ข้าว", "หมู", "ผัด"] },
                       {  ID: "eb0f912c-ca6a-4144-af30-caf31b8dbfb6", 
                          name: "ข้าวผัดไก่", 
                          description: "ข้าวที่นำไปผัดกับไก่คลุกกับซอสปรุงรส", 
                          recipe: { "Steps": ["เตรียมวัสถุดิบที่ใช้ในการประกอบอาหาร", "นำข้าวลงไปผัด", "ใส่น้ำตาลและซอสปรุงรส 1 ช้อนโต๊ะ", "ใส่ไก่"], 
                                    "Ingredient": Array [{ "item": "ไก่", "value": 600g },{ "item": "ข้าว" "value": 100g }] }, 
                          tags: ["ข้าว", "ไก่", "ผัด"] }]
               }`