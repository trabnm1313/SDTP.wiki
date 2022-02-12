## Commit Message Format
>การใช้สัญลักษณ์(icon) ex.:sparkles: / :wrench: / :tada: 

ในการทำงานมีการใช้ สัญลักษณ์(icon) ต่างๆ จริงที่ได้กำหนดกันภายในทีม เพื่อเพิ่มความง่ายในการสังเกตการเปลี่ยนแปลงต่างๆ ของไฟล์ใน Project 
>
![ตัวอย่าง commit message ใน  branch main](https://github.com/trabnm1313/SDTP/blob/main/conception%20image/Assets/Coding%20with%20Team/CM%20Branch%20main.PNG)
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;*&emsp;**Image : ตัวอย่าง commit message ใน  branch main***
![ตัวอย่าง commit message ใน  branch dev](https://github.com/trabnm1313/SDTP/blob/main/conception%20image/Assets/Coding%20with%20Team/CM%20Branch%20dev.PNG)
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;*&emsp;**Image : ตัวอย่าง commit message ใน  branch dev***

## Collaboration with Branch Strategy
![การแตก Branch](https://github.com/trabnm1313/SDTP/blob/main/conception%20image/Assets/Coding%20with%20Team/Branch%20Strategy.jpg)

&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;*&emsp;**Image : Branch Strategy***

เราได้ทำการแตก Branch เป็น 3 ส่วนหลักๆคือ

> 1. Branch Main

เป็น branch ที่ใช้สำหรับเก็บ project ตอนเป็น product เราก็ setting ทุกอย่างให้พร้อมก่อนที่จะเอาเข้ามาใน branch นี้เพราะ branch นี้เราจะใช้สำหรับ deploy ขึ้น server เลย

> 2. Branch Dev

เป็น branch ที่แตกมาจาก branch main โดยเราจะใช้ branch นี้สำหรับพัฒนาโปรแกรม และเมื่อ Coding เสร็จแล้วมาเก็บในนี้เพื่อลอง test กันก่อนว่ามี error หรือ bug ไหม ถ้ามีเราก็แก้ไขใน branch นี้ก่อน และถ้า test แล้วไม่พบ error หรือ bug จึงค่อย merge เข้า branch main

> 3. Branch สำหรับ Coding

เมื่อคนในทีมต้องการ Coding Feature ต่างๆจะต้องแตก Branch จาก Branch Dev ไป Coding Feature นั้นๆโดยเฉพาะ เมื่อ Coding Feature เสร็จแล้วค่อย merge เข้า Branch Dev
EX. Branch Feature-randomMenu , Feature-randomDisplay



## Pull Request
> ขอ Pull Request

ได้มีการทำ Pull Request(PR) กันจริงๆทุกครั้งก่อนที่จะ Merge Branch 
![Pull Request ทั้งหมด](https://github.com/trabnm1313/SDTP/blob/main/conception%20image/Assets/Coding%20with%20Team/All%20PR.PNG)
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;*&emsp;**Image : ตัวอย่างการขอ Merge Branch โดย Pull Request***

> การทำ Review

มีการ Review Pull Request ก่อนที่จะ Merge Branch โดย Reviewer ของทีม โดยในภาพตัวอย่างด้านล่างจะเห็นได้ว่า Reviewer ได้ทำการ Review แล้วพบจุดบกพร่อง 2 จุดจึงแจ้งกลับไปยัง Coder เพื่อให้แก้ไขก่อนที่จะ Merge Branch 
![การ Review](https://github.com/trabnm1313/SDTP/blob/main/conception%20image/Assets/Coding%20with%20Team/PR%20Reviwe.PNG)
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;*&emsp;**Image : การ Review Pull Request***