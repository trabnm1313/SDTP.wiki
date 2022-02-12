## Commit Message Format
>การใช้สัญลักษณ์(icon) ex.:sparkles: / :wrench: / :tada: 

ในการทำงานมีการใช้ สัญลักษณ์(Icon) ต่างๆ จริงที่ได้กำหนดกันภายในทีม เพื่อเพิ่มความง่ายในการสังเกตการเปลี่ยนแปลงต่างๆ ของไฟล์ใน Project 
>
![ตัวอย่าง Commit Message ใน  Branch Main](https://github.com/trabnm1313/SDTP/blob/main/conception%20image/Assets/Coding%20with%20Team/CM%20Branch%20main.PNG)
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;*&emsp;**Image : ตัวอย่าง Commit Message ใน  Branch Main***
![ตัวอย่าง Commit Message ใน  Branch Dev](https://github.com/trabnm1313/SDTP/blob/main/conception%20image/Assets/Coding%20with%20Team/CM%20Branch%20dev.PNG)
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;*&emsp;**Image : ตัวอย่าง Commit Message ใน  Branch Dev***

## Collaboration With Branch Strategy
![การแตก Branch](https://github.com/trabnm1313/SDTP/blob/main/conception%20image/Assets/Coding%20with%20Team/Branch%20Strategy.jpg)

&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;*&emsp;**Image : Branch Strategy***

เราได้ทำการแตก Branch เป็น 3 ส่วนหลักๆ คือ

> 1. Branch Main

เป็น Branch ที่ใช้สำหรับเก็บ Project ตอนเป็น Product เราก็ Setting ทุกอย่างให้พร้อมก่อนที่จะเอาเข้ามาใน Branch นี้เพราะ Branch นี้เราจะใช้สำหรับ Deploy ขึ้น Server เลย

> 2. Branch Dev

เป็น Branch ที่แตกมาจาก Branch Main โดยเราจะใช้ Branch นี้สำหรับพัฒนาโปรแกรม และเมื่อ Coding เสร็จแล้วมาเก็บในนี้เพื่อลอง Test กันก่อนว่ามี Error หรือ Bug ไหม ถ้ามีเราก็แก้ไขใน branch นี้ก่อน และถ้า test แล้วไม่พบ error หรือ bug จึงค่อย merge เข้า branch main

> 3. Branch สำหรับ Coding

เมื่อคนในทีมต้องการ Coding Feature ต่างๆจะต้องแตก Branch จาก Branch Dev ไป Coding Feature นั้นๆโดยเฉพาะ เมื่อ Coding Feature เสร็จแล้วค่อย Merge เข้า Branch Dev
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