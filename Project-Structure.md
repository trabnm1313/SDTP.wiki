# Frontend
  
TBD

***
  
# Backend
  
## Random Menu API
  
![Random Menu API](https://github.com/trabnm1313/SDTP/blob/main/conception%20image/Assets/backend_structure/RandomMenuAPI_structure.png)
  
### Controller
* เป็น API ของหน้าสุ่มอาหาร มีการรับข้อมูลและส่งข้อมูลให้กับฝั่งของ User โดยข้อมูลที่รับมาคือ ประเภทอาหารและส่วนประกอบของอาหาร โดยจะนำข้อมูลไปค้นหาอาหารที่ตรงกับ User ต้องการใน Database และส่งข้อมูลของอาหารจำนวน 3 เมนูในรูปแบบของ JSON มาแสดงยังฝั่งของ Frontend 
### Menu Model
```
{ 

	"menus": [ 

		{ 

			"IDStore": <String>, 

			"name": <String>, 

			"description": <String>, 

			"recipe": <Object>, 

			"tags": Array<String>, 

			"calorie": <Double>, 

			"imageURL": <String>, 

                },
                { ... },
                { ... }
         ] 
} 
```
### Random Menu Service 
* เป็น API ของหน้าสุ่มอาหาร มีการรับข้อมูลและส่งข้อมูลให้กับฝั่งของ User โดยข้อมูลที่รับมาคือ ประเภทอาหารและส่วนประกอบของอาหาร โดยจะนำข้อมูลไปค้นหาอาหารที่ตรงกับ User ต้องการใน Database และส่งข้อมูลของอาหารจำนวน 3 เมนูในรูปแบบของ JSON มาแสดงยังฝั่งของ Frontend 
### Firestore 
* เป็นส่วนที่ใช้เก็บข้อมูล Database เมนูอาหาร (Menu) สำหรับให้ Random Menu Service เรียกใช้เพื่อทำการสุ่มเมนูอาหาร 

## StoreAPI 
## OrderAPI
