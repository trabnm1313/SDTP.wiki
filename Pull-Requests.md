> การทำ Pull Request  
  
ก่อนที่จะทำการ merge branch เราจะทำ Pull Requests ทุกครั้ง โดยที่จะเลือกสมาชิกในทีม 1 คนเป็น Reviewer(ซึ่งคนในทีมที่จะรับหน้าที่นี้ก็คือ trabnm1313) คอยทำหน้าที่ตรวจสอบความถูกต้องต่างๆของ Code ที่จะ Merge กลับเข้าไปที่ Branch หลักก่อนที่แยกออกมา  
  
## ขั้นตอนทำ Pull Request  
![README.md in branch main after merge branch](https://github.com/trabnm1313/SDTP/blob/main/conception%20image/Assets/Pull%20Requsets/main.PNG)  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;*&emsp;**Image : README.md ใน branch main***

![README.md in branch main after merge branch](https://github.com/trabnm1313/SDTP/blob/main/conception%20image/Assets/Pull%20Requsets/develop.PNG)  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;***Image : README.md ใน branch develop***


  
เมื่อต้องการจะ Merge Branch Develop กลับไป Branch Main จะไปสร้าง Pull Requests และใส่รายละเอียดและกำหนด Reviewer, Assignees, Labels  
  
> Reviewer  
  
* คือ ผู้ที่จะมาตรวจสอบไฟล์ต่างๆก่อนจะ Merge Branch   
  
> Assignee  
  
* คือ ผู้จะเป็นคนแก้ไขเมื่อ Pull requests นั้นมีปัญหาแล้วถูกตีกลับให้ไปแก้ไข
  
> Labels  
  
* คือ Tag ที่บอกว่า Pull Request นี้เกี่ยวกับอะไร เช่น เพิ่มfeatureใหม่,แก้bug
  
หลังจากที่ Reviewer ได้ตรวจสอบความถูกต้องของไฟล์ที่มีการเปลี่ยนแปลงแล้ว Reviewer จะเป็นคนกด Merge branch เอง  
  
![Open Pull requests](https://github.com/trabnm1313/SDTP/blob/main/conception%20image/Assets/Pull%20Requsets/PRmore.PNG)  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;
***Image : Open Pull requests***

หลังจากที่ Reviewer ได้ตรวจสอบความถูกต้องของไฟล์ที่มีการเปลี่ยนแปลงแล้ว Reviewer จะเป็นคนกด Merge branch เอง
![Pull requests](https://github.com/trabnm1313/SDTP/blob/main/conception%20image/Assets/Pull%20Requsets/PR.PNG)
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;
***Image : Pull requests***

![Pull requests pass](https://github.com/trabnm1313/SDTP/blob/main/conception%20image/Assets/Pull%20Requsets/success.PNG)
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;***Image : README.md ใน branch main หลังจาก merge branch***

แต่ถ้า Reviewer ตรวจสอบแล้วพบว่า Pull Requests นั้นไม่ผ่านจะมีการ Request Change ให้กลับไปแก้มาใหม่ก่อนจนกว่าจะผ่าน  
  
![Pull requests Change requested](https://github.com/trabnm1313/SDTP/blob/main/conception%20image/Assets/Pull%20Requsets/notpass.PNG)  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;
***Image : Pull requests ไม่ผ่าน***

***
